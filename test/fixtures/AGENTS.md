<!-- Parent: ../AGENTS.md -->

# fixtures

## Purpose

Builders that write real `.mbtiles` archives for tests. There are no
checked-in binary archives — a fixture is constructed in the test that
uses it, so the input to a failing test is readable.

## Key Files

| File | Description |
|------|-------------|
| `mbtiles_builder.dart` | `MbTilesArchiveBuilder` — metadata rows, tiles at TMS coordinates, and optionally the deduplicating `map`/`images` view schema. Also `dropTilesTable()`, for the invalid-archive case. Holds no `package:sqlite3` import itself |
| `mbtiles_builder_io.dart` | The actual writes, in plain DDL. **The only file under `test/` that may import `package:sqlite3`** |
| `mbtiles_builder_stub.dart` | Web half — throws `UnsupportedError`. Exists purely so the browser suite compiles |

## For AI Agents

### Working In This Directory

- **This builder cannot be an independent implementation of the container,
  and that is fine.** SQLite is the container, so only SQLite writes it. The
  independence that matters is kept a level up: fixtures are laid out with
  plain `CREATE TABLE` / `INSERT` against the spec's schema, so the table
  shape and the TMS row convention under test are expressed separately from
  the provider's read query. Never build a fixture by calling into
  `lib/src/` — that would make the tests prove only self-consistency.
- **Never import `package:sqlite3` from anywhere else under `test/`.**
  `@TestOn('vm')` gates when a test *runs*, not whether it compiles.
  `dart:io` survives a web compile (the web SDK has it and it throws at
  runtime), but `package:sqlite3` reaches `dart:ffi`, which does not exist
  there. One direct import fails the **entire** `flutter test --platform
  chrome` run, and the error names sqlite3's generated bindings rather than
  the file that caused it — so it reads as unrelated to whatever you just
  wrote.
- **Keep the two halves signature-identical.** The stub is never executed, but
  it is compiled, and a drifted signature only shows up in the browser run.

### Testing Requirements

These have no tests of their own — a bug here shows up as a failing provider
test. Exercised from `test/mbtiles_provider_test.dart`.

## Dependencies

- `sqlite3` — `mbtiles_builder_io.dart` only
