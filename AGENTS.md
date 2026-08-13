# flutter_map_vector_tiles_mbtiles

## Purpose

A published Flutter package (pub.dev) that renders local `.mbtiles`
archives through
[`flutter_map_vector_tiles`](https://pub.dev/packages/flutter_map_vector_tiles).
It is one `VectorTileProvider` implementation and nothing else: no
rendering, no tile pipeline, no caching — the host package owns all of
that.

It exists as a separate package for one reason: MBTiles needs SQLite
through `dart:ffi`, and the host package should stay dependency-light and
web-clean for the majority who never open an archive.

The design commitments that shape almost every file: the SQLite handle
never touches the UI isolate; `dart:ffi` never reaches a web compile, in
`lib/` *or* `test/`; cancellation is a **state**, never an exception; and
the host package is consumed strictly through its public barrel.

## Key Files

| File | Description |
|------|-------------|
| `pubspec.yaml` | Package manifest — name, `version:` (source of truth for the README install snippet), the `flutter_map_vector_tiles` and `sqlite3` constraints, `platforms:` (no `web`) |
| `pubspec_overrides.yaml` | Resolves the host package from the sibling checkout while the required host version is unpublished. Excluded by `.pubignore`; delete once the host release is live |
| `README.md` | User-facing documentation: quick start, `open` options, raster archives, metadata, platform matrix, troubleshooting |
| `CHANGELOG.md` | One section per released version. Fixed shape — heading, one-sentence summary line, emoji-prefixed bullets grouped by kind (see `CLAUDE.md`) |
| `CLAUDE.md` | Agent working agreements — doc-sync rules, README/version rules, the host-is-a-dependency rule, release gate. Imports this file via `@AGENTS.md` |
| `analysis_options.yaml` | `flutter_lints` + strict casts/inference/raw-types, plus `prefer_final_locals`, `unawaited_futures`, `avoid_print`, `directives_ordering` |
| `.gitignore` / `.pubignore` | Pub reads `.pubignore` **instead of** `.gitignore`, so it repeats every entry and adds the agent docs and `pubspec_overrides.yaml` |
| `LICENSE` | BSD-3-Clause |

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `lib/` | Package source — the barrel and `src/` (see `lib/AGENTS.md`) |
| `test/` | Unit tests, no mocking framework (see `test/AGENTS.md`) |
| `example/` | Runnable example app driven by `--dart-define` (see `example/AGENTS.md`) |
| `doc/` | `ARCHITECTURE.md` — the reader-isolate protocol, the web seam, cache identity, and why `sqlite3` is capped |

## For AI Agents

### Working In This Directory

- **Docs are part of the change.** Any behaviour, structure or public-API
  change updates `README.md`, `doc/ARCHITECTURE.md`, `CHANGELOG.md` and the
  affected `AGENTS.md` in the *same* change. See `CLAUDE.md`.
- **The host package is a dependency, not a fork.** Import only
  `package:flutter_map_vector_tiles/flutter_map_vector_tiles.dart` — never
  `…/src/…`. A missing piece is an export to add upstream, not a reach-through.
- **`dart:ffi` must never reach a web compile.** All `package:sqlite3` use
  lives behind the conditional imports in `lib/src/mbtiles_reader.dart` and
  `test/fixtures/mbtiles_builder.dart`. `@TestOn('vm')` does **not** protect
  you here — it gates when a test runs, not whether it compiles.
- **There is no CI.** Every gate is local and must be run by hand.
- **The public API is what `lib/flutter_map_vector_tiles_mbtiles.dart`
  exports.** Anything else under `lib/src/` is private; adding an export is a
  semver-relevant decision.
- **Ignore files come in pairs.** Any entry added to `.gitignore` must be
  added to `.pubignore` too, or the thing you just excluded still ships.
  Verify with `dart pub publish --dry-run`, which prints the exact file list.

### Testing Requirements

```
dart format .                    # no CI — format drift silently costs pub points
flutter analyze                  # must be clean
flutter test                     # all green
flutter test --platform chrome   # proves the web stub still compiles
```

Before publishing, additionally run `dart pub publish --dry-run` and `pana`.
**Expect 160/160.** Any deduction is a regression — including a dependency
constraint that falls behind a new major, which is what the `sqlite3 ^3.0.0`
choice exists to avoid.

### Common Patterns

- **Cancellation is a state.** Cancelled work resolves to
  `TileResponseCancelled`, never a thrown exception, so cancellations never
  appear in crash reporting.
- **Absence is a state too.** A missing tile is `TileResponseNotFound`, and an
  empty blob counts as absence — the host relies on providers never emitting
  empty `TileResponseData`, since a zero-byte disk entry is its known-absent
  sentinel.
- **Request coalescing goes through the host's `SingleFlight`** — never
  hand-roll an in-flight map; the obvious arrow-body `whenComplete` version
  deadlocks.
- **Isolate-transferable data only.** Anything crossing to the reader isolate
  stays to ints, strings and `Uint8List`.

## Dependencies

### External

- `flutter_map_vector_tiles` ^2.6.0 — the host: `VectorTileProvider`,
  `TileResponse`, `TileKey`, `CancellationToken`, `SingleFlight`, `Logger`.
  2.6.0 is the floor because `cacheBytesToDisk`, `resolveProvider` and the
  `SingleFlight` export all landed there
- `sqlite3` ^3.0.0 — archive reads, behind the `mbtiles_reader` conditional
  import only. 3.x bundles a prebuilt SQLite through build hooks, which is
  what makes consuming apps setup-free and what forces the Flutter 3.38 floor
  (see `doc/ARCHITECTURE.md`). It cannot span both majors: `close()` does not
  exist in 2.x
- `flutter_map` ^8.2.0 — `LatLngBounds` in `MbTilesMetadata`
- `latlong2` — `LatLng` in `MbTilesMetadata`
- `flutter_lints` ^6.0.0 (dev)

`sqlite3_flutter_libs` is **not** needed anywhere — not here, not in the
example, not in consuming apps. It exists to ship a native SQLite for
`package:sqlite3` 2.x; 3.x bundles its own. If you see it referenced in an
issue or an older README, that is the 2.x world.
