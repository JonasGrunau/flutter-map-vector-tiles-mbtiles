# Architecture

One provider, behind `flutter_map_vector_tiles`' public
`VectorTileProvider` interface. Nothing here touches rendering, the tile
pipeline or the caches — the host package owns all of that, and this
package only answers "bytes for this tile coordinate".

## Data flow

```
VectorTileLayer ─► TileStore ─► TileByteLoader
                                    │  (disk cache skipped:
                                    │   cacheBytesToDisk == false)
                                    ▼
                    MbTilesVectorTileProvider.load(TileKey)
                                    │  zoom gate, XYZ→TMS row flip,
                                    │  SingleFlight coalescing
                                    ▼
                        MbTilesReader (facade)
                                    │  conditional import
                     ┌──────────────┴──────────────┐
                 _io.dart                      _stub.dart
                     │                              │
          reader isolate + package:sqlite3     UnsupportedError
                     │
          SELECT tile_data FROM tiles …  ─► Uint8List (still gzipped)
```

The blob goes back to the host untouched. MBTiles stores `pbf` tiles
gzipped per the spec, and the host's `prepareTileSync` sniffs the gzip
magic and inflates on its worker isolate — doing it here would spend UI
isolate time on every tile and hold the inflated form in memory.

## The reader isolate

`package:sqlite3` is synchronous, and `VectorTileProvider.load` runs on
the UI isolate. A cold indexed lookup on a large archive is milliseconds:
enough to drop a frame while panning into a fresh region. So the database
handle never touches the UI isolate.

`_IsolateReader.open` spawns one long-lived isolate and keeps it for the
provider's lifetime:

- **Handshake.** The worker opens the database `readOnly`, probes
  `SELECT 1 FROM tiles LIMIT 1` — which is what actually validates the
  archive, since SQLite does not read the file until the first statement
  — then replies with its `SendPort`, the `metadata` rows and the
  resolved zoom range. That reply has to carry the zoom range because
  `minimumZoom`/`maximumZoom` are *synchronous* getters on the provider
  interface, so they must be known before `open()` returns.
- **Requests.** `_Request(id, z, x, tmsY)` out, `_Response(id, bytes?,
  error?)` back, demultiplexed through a `Map<int, Completer>`. Only
  transferable types cross: ints, strings, `Uint8List`.
- **Death.** The spawn passes `onExit` and `onError` to the same port. A
  worker that dies would otherwise leave every pending completer hanging
  forever, and the map would simply stop loading tiles; instead they all
  complete with an error, and the provider maps that to
  `TileResponseError`.
- **Close.** `close()` sends `_Close`, fails anything still pending,
  closes the port and kills the isolate as a backstop. Read-only SQLite
  has no journal to clean up, so killing it is safe.

The provider polls its own `_disposed` flag before and after the await
and answers `TileResponseCancelled`, so a disposed layer never surfaces
an exception — cancellation is a state, matching the host's contract.

## Keeping `dart:ffi` off the web

`platforms:` in `pubspec.yaml` deliberately omits `web`, but that alone
does not stop a web *compile* from reaching `package:sqlite3`, and a
`dart:ffi` import is a hard compile error there. So the sqlite3 use sits
behind a conditional import — `mbtiles_reader.dart` selects
`mbtiles_reader_stub.dart` unless `dart.library.io`, mirroring
`cache/cache_resolver.dart` in the host package.

This matters for the *tests* as much as the library. `@TestOn('vm')`
gates when a test runs, not whether it compiles. `dart:io` survives a web
compile (the web SDK has it; it throws at runtime), but `package:sqlite3`
does not — so `test/fixtures/mbtiles_builder.dart` carries the same
`_io`/`_stub` split. A single direct `package:sqlite3` import anywhere
under `test/` fails the entire browser suite, with an error naming
sqlite3's generated bindings rather than the offending file.
`test/mbtiles_web_test.dart` exists mostly to compile: if the seam ever
regressed, it would fail to build.

## Cache identity

`cacheKey` is `mbtiles:<path>:<size>:<mtimeMs>`. The path alone is not
enough — the key feeds the host's disk cache, its decoded-tile memory
cache *and* its render signature, so an archive swapped for a different
one at the same path would otherwise inherit the previous one's tiles,
including GPU textures. Size and mtime make a replacement a different
key. An explicit `cacheKey` overrides this, for deliberately sharing
entries between providers.

The disk cache itself is skipped entirely (`cacheBytesToDisk => false`):
mirroring an archive would store every tile twice and leave a zero-byte
"known absent" marker for every coordinate outside its extent. The
opt-out covers reads too, so an entry written before a source became
local cannot shadow the archive.

## Why `sqlite3` is capped below 3.0.0

`sqlite3: ^2.4.0` costs 10 pana points ("supports latest stable
versions"). That is a deliberate trade, not an oversight:

- **3.x requires Dart SDK ≥ 3.9.999.** This package targets 3.6 /
  Flutter 3.27, matching the host.
- **3.x bundles SQLite into every consumer.** It replaced `DynamicLibrary`
  loading with build hooks: the bindings are `@ffi.DefaultAsset` and
  `hook/build.dart` emits a compiled SQLite as a `CodeAsset`. There is no
  `hook/link.dart`, so nothing prunes that asset when it is unused — and
  iOS/macOS, which currently resolve the system library for free, would
  start bundling ~1 MB too.

In 2.x nothing is loaded until `open()` is called, which is what makes
this package free for anyone who depends on it transitively. What 3.x
would buy is dropping `sqlite3_flutter_libs` from consuming apps —
convenience, not size. Revisit at the next major, or whenever the SDK
floor moves for other reasons.
