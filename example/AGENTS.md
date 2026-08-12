<!-- Parent: ../AGENTS.md -->

# example

## Purpose

A runnable demonstration, and pub.dev points for having one. It shows the
combination this package exists for: a hosted style's theme, sprites and
attribution, with the tiles coming from a local archive.

## Key Files

| File | Description |
|------|-------------|
| `lib/main.dart` | The whole example: opens an archive from `MBTILES_PATH`, reads a style, and substitutes the archive for `SOURCE_ID` via `StyleReader.resolveProvider`. Logs every source id the style declares, so a user who does not know theirs can read it off the console |
| `pubspec.yaml` | Depends on the parent by path — **and on `sqlite3_flutter_libs`**, which the package deliberately does not depend on |
| `pubspec_overrides.yaml` | Resolves `flutter_map_vector_tiles` from the sibling checkout while the required host version is unpublished. Delete with the parent's once the host release is live |

## For AI Agents

### Working In This Directory

- **The example consumes only the public API** of both packages. Needing an
  import from either package's `src/` is a signal that a barrel is missing an
  export.
- **`sqlite3_flutter_libs` lives here, not in the package.** That is the whole
  point of the split: the native library is a cost only MBTiles users should
  pay. If you ever move it up into `../pubspec.yaml`, the package stops being
  free for people who depend on it transitively.
- **Never commit a `.mbtiles` file.** Archives are large binaries and the
  example takes a path instead. There is no bundled sample.
- **Keep it small.** This demonstrates the provider, not a feature showcase —
  new options belong in the README's configuration section first.
- **No web target.** MBTiles cannot run in a browser, so unlike the host
  package's example there is no `web/` directory here.

### Testing Requirements

```
flutter run \
  --dart-define=MBTILES_PATH=/absolute/path/to/region.mbtiles \
  --dart-define=SOURCE_ID=openmaptiles \
  --dart-define=STYLE_URL=https://tiles.openfreemap.org/styles/liberty
```

Get an archive from [tilemaker](https://tilemaker.org) or a
[TileServer GL sample](https://github.com/maptiler/tileserver-gl). Verify
tiles render, labels place, and panning into a fresh region stays smooth —
jank there would mean the reader isolate has regressed to synchronous reads.

## Common Patterns

- `String.fromEnvironment` with a sensible default, so only `MBTILES_PATH` is
  strictly required.
- Attribution is composed from `style.attributions` *plus*
  `provider.metadata.attribution` — archives carry their own, and it is not
  displayed automatically.

## Dependencies

- The parent package by path, `flutter_map_vector_tiles`, `flutter_map`,
  `latlong2`, `sqlite3_flutter_libs`
