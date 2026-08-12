<!-- Parent: ../AGENTS.md -->

# src

## Purpose

The provider and everything it needs to read an archive: metadata parsing,
the reader facade, and the two platform halves behind it.

## Key Files

| File | Description |
|------|-------------|
| `mbtiles_vector_tile_provider.dart` | `MbTilesVectorTileProvider` — the public provider. Zoom gate, XYZ→TMS row flip, `SingleFlight` coalescing, cache identity, `cacheBytesToDisk => false`, and the cancelled/absent/error mapping. Holds no `dart:io` or `dart:ffi` itself |
| `mbtiles_metadata.dart` | `MbTilesMetadata` (tolerant parsing of the `metadata` table) and `MbTilesException`. IO-free on purpose, so it unit-tests in the browser suite |
| `mbtiles_reader.dart` | The `MbTilesReader` interface plus `MbTilesReader.open`, which dispatches through the conditional import. The seam that keeps `dart:ffi` off web |
| `mbtiles_reader_io.dart` | Native half: spawns the reader isolate, holds the `package:sqlite3` handle there, and exchanges request/response records over a port. **The only file in the package that may import `package:sqlite3`** |
| `mbtiles_reader_stub.dart` | Web half: throws `UnsupportedError`. Must keep the same signature as the native half |

## For AI Agents

### Working In This Directory

- **`package:sqlite3` belongs in `mbtiles_reader_io.dart` and nowhere else.**
  Importing it anywhere else drags `dart:ffi` into a web compile and breaks
  both the browser test suite and the package's platform posture.
- **The handshake carries anything the provider needs synchronously.**
  `minimumZoom`/`maximumZoom` are synchronous getters on the host's
  `VectorTileProvider`, so they cannot be awaited later — the worker resolves
  them (metadata, else `MIN`/`MAX` over the tile table, else 0/14) and sends
  them back with its `SendPort`.
- **A dead worker must not hang the map.** The spawn wires `onExit` and
  `onError` to the response port; both fail every pending completer. Without
  that, one crash silently stops all tile loading.
- **Never inflate blobs here.** MBTiles stores `pbf` gzipped and the host's
  worker isolate inflates it. Doing it in `load()` spends UI-isolate time per
  tile.
- **Never widen a row's type silently.** `tile_data` is read as
  `Object?` and type-tested; a bare cast turns a schema quirk into a crash
  instead of a `NotFound`.
- **Cache identity includes file size and mtime.** The path alone would let a
  replaced archive inherit the previous one's cached tiles and GPU textures.

### Testing Requirements

`flutter test` covers all of this from `test/mbtiles_provider_test.dart`;
`flutter test --platform chrome` covers the stub. Both must pass.

## Dependencies

### External

- `flutter_map_vector_tiles` — `VectorTileProvider`, `TileResponse`,
  `TileKey`, `CancellationToken`, `SingleFlight`, `Logger` (public barrel only)
- `sqlite3` — `mbtiles_reader_io.dart` only
- `flutter_map`, `latlong2` — `LatLngBounds` / `LatLng` in the metadata
