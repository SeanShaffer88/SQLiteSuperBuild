# SuperBuild feature set — what's enabled, why, and how it's proven

Base: **SQLite (version pinned in `pins.txt`)** official amalgamation
(SHA-256 verified at fetch time). The build adds the compile-time options
below — the ones most applications want and stock binary distributions
most often leave out. Every row is verified by `test/test_superbuild.c`,
which runs in CI on the built artifacts; a feature that fails its check
fails the build. The expected version and compile-option list are read
from `pins.txt` and `flags.txt`, so a version bump or flag change does
not require editing the harness.

| Flag | What it gives you | Proven by |
|---|---|---|
| `SQLITE_ENABLE_FTS5` | FTS5 full-text search (porter/ranker, prefix queries) | MATCH query returns the right document |
| `SQLITE_ENABLE_FTS4` + `FTS3_PARENTHESIS` | FTS4 tables + parenthesized FTS3/4 queries | both compile options checked |
| `SQLITE_ENABLE_RTREE` | R*Tree spatial index | range query over inserted rectangles |
| `SQLITE_ENABLE_GEOPOLY` | polygon functions on top of RTREE | geopoly_area of a 10×10 square = 100 |
| `SQLITE_ENABLE_MATH_FUNCTIONS` | sqrt, pow, sin/cos, log, pi(), degrees()… | sqrt(144)+pow(2,3) = 20; degrees(pi()) = 180 |
| `SQLITE_ENABLE_DBSTAT_VTAB` | dbstat virtual table: per-table page usage (register with `CREATE VIRTUAL TABLE temp.st USING dbstat`) | row exists for a populated table |
| `SQLITE_ENABLE_COLUMN_METADATA` | sqlite3_column_database/table/origin_name APIs | compile-option check |
| `SQLITE_ENABLE_SESSION` + `PREUPDATE_HOOK` | sessions/changesets (sync, replication, undo capture) | both compile options checked + a changeset is captured for an INSERT |
| Loadable extensions (runtime opt-in) | vec0 and other extensions via `sqlite3_load_extension()` | extension loading is off by default; the harness enables it explicitly and vec0 answers a KNN query |
| `SQLITE_THREADSAFE=1` | serialized mode; safe multi-threaded use | compile-option check |

Built-in and always present (no flag needed): JSON functions and the
`->` / `->>` operators (in core since 3.38) — verified by json_extract
and operator checks.

**vec0 (sqlite-vec 0.1.9)** ships as a separate loadable extension
(`vec0.dll` / `vec0.so`), because vector search is opt-in by nature:
load it with the explicit entry point —

```sql
SELECT load_extension('./vec0', 'sqlite3_vec_init');
CREATE VIRTUAL TABLE items USING vec0(embedding float[4]);
```

## Deliberate non-changes

A SuperBuild is a **drop-in**: behavior-affecting defaults stay stock.

- No `SQLITE_DQS=0`: disabling double-quoted string literals is good
  hygiene for new SQL, but silently breaking existing queries is not
  what a drop-in does. (One-line change in flags.txt if you want it.)
- No page-size / cache-size overrides, no WAL-by-default: those are
  per-database runtime choices (`PRAGMA`), not build choices.
- No ICU: it adds a large external dependency for locale collation;
  add it downstream if you need it.

## Packaging: export lists

`sqlite3.def` and `vec0.def` list the public exports of the built DLLs.
They let non-MSVC toolchains generate import libraries without running
`dumpbin` themselves:

```sh
dlltool -d sqlite3.def -l libsqlite3.a        # MinGW-w64
llvm-dlltool -d sqlite3.def -l libsqlite3.a   # LLVM
```

The defs are generated from the built artifacts by
`tools/gen_def.ps1` (Windows) or `tools/gen_def.sh` (Linux) and are
verified in CI: the Windows job regenerates them from the DLLs and
fails on any difference, and the Linux job checks that every exported
symbol is covered. A flag change that alters the ABI therefore fails
the build instead of silently breaking consumers.

Export names are architecture-neutral: the x64 and ARM64 DLLs export
the same symbols, so the same defs serve both. The ARM64 build runs the
same def comparison in CI.

## Licenses

SQLite is public domain (see SQLITE_LICENSE.txt). sqlite-vec is
MIT/Apache-2.0 dual-licensed by its author; its amalgamation is fetched
from the project's official release. This repo's own scripts and docs
are MIT.
