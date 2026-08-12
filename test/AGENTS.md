<!-- Parent: ../AGENTS.md -->

# test

## Purpose

Flat, no mocking framework, no golden files. Everything here is a unit
test — there is no widget or rendering surface in this package, since the
host owns all of that.

## Key Files

| File | Description |
|------|-------------|
| `mbtiles_provider_test.dart` | VM-only: the TMS↔XYZ row flip, the `map`/`images` view schema, zoom range from metadata vs. derived vs. overridden, blobs staying gzipped, cache identity across a replaced archive, coalescing, cancellation, and the open-failure paths |
| `mbtiles_metadata_test.dart` | `MbTilesMetadata` parsing and its tolerance of malformed rows. Runs in the browser suite too — the source file is deliberately IO-free |
| `mbtiles_web_test.dart` | Browser-only: `open` throws `UnsupportedError`. Its real job is *compiling* — if the conditional import ever resolved to the `dart:ffi` half on web, this file would fail to build |

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `fixtures/` | Archive builders (see `fixtures/AGENTS.md`) |

## For AI Agents

### Working In This Directory

- **Tests import the host's public barrel, never its `src/`.** That is
  deliberate: it keeps the package honest about consuming only what a
  third-party provider can. If a test needs something private from the host,
  the answer is an export upstream, not a reach-through.
- **Never import `package:sqlite3` directly** — only through
  `fixtures/mbtiles_builder.dart`. `@TestOn('vm')` gates when a test *runs*,
  not whether it compiles, so one direct import breaks the entire browser
  suite (see `fixtures/AGENTS.md` for the full trap).
- **Archives are written to `Directory.systemTemp.createTemp('fmvt_mbtiles')`
  and deleted in teardown.** Never write fixtures into the repo.
- **Every bug fix gets a regression test**, named after the behaviour rather
  than the bug.
- **Dispose every provider**, with `addTearDown(provider.dispose)` — a leaked
  one keeps a reader isolate alive for the rest of the run.

### Testing Requirements

```
flutter test                     # all green
flutter test --platform chrome   # the web stub compiles and throws
flutter test test/foo_test.dart  # one file
```

Both commands must pass before any release; there is no CI to catch either.

## Common Patterns

- Plain `test()` with `expect` — no mocks, no code generation.
- Fixtures are built in-test rather than checked in as binary archives, so the
  input to a failing test is readable in the test itself.
