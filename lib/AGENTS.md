<!-- Parent: ../AGENTS.md -->

# lib

## Purpose

The whole library: a public barrel and one provider implementation behind
it.

## Key Files

| File | Description |
|------|-------------|
| `flutter_map_vector_tiles_mbtiles.dart` | The public API barrel. Exports `MbTilesVectorTileProvider`, `MbTilesMetadata` and `MbTilesException` — and nothing else |

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `src/` | Implementation; private by convention (see `src/AGENTS.md`) |

## For AI Agents

### Working In This Directory

- **The barrel is the API contract.** Adding an `export` here widens the
  public surface and is semver-relevant. Everything under `src/` can be
  restructured freely as long as the barrel's exported names and signatures
  hold.
- **Do not re-export the host package.** Consumers depend on
  `flutter_map_vector_tiles` directly; mirroring its names here would create
  two import paths for one type and ambiguity when both are imported.

### Testing Requirements

Covered by `test/`; see `../test/AGENTS.md`. `flutter test --platform chrome`
is the gate that proves the barrel stays web-compilable.

## Dependencies

- `lib/src/` — everything re-exported here
