## References

- [hackers' Thread](https://www.postgresql.org/message-id/flat/ZWlohtKAs0uVVpZ3%40paquier.xyz)
- [Code](https://github.com/danolivo/pgdev/tree/seqam)

## What it implements

A pluggable access-method API for sequences, mirroring the existing table-AM
and index-AM machinery. Sequences are no longer hardwired to the built-in
heap-page representation; the in-core behaviour is repackaged as one AM
(`seqlocal`) among many, and extensions can register alternatives via
`CREATE ACCESS METHOD ... TYPE SEQUENCE`. A reference extension,
`contrib/snowflake`, ships alongside as a non-trivial example.

The series is seven commits, ~2,650 added / ~750 removed lines across 87 files.

## Commit-by-commit breakdown

**0001 — `1cb1faceed6` Attribute addition via ALTER TABLE.** Decouples the
creation of a sequence's pg_class row from the addition of its `last_value` /
`log_cnt` / `is_called` attributes. `DefineSequence()` first calls
`DefineRelation()` with an empty `tableElts`, then drives a new
`AT_AddColumnToSequence` ALTER TABLE subcommand. This is the same pattern as
`AT_AddColumnToView` for `CREATE OR REPLACE VIEW`, and it's the hook that lets
a sequence AM later override which columns the sequence is composed of.

**0002 — `86e3f8885a5` (already merged on master) Refactor in-core sequence
code.** Splits `commands/sequence.c` into:

- `access/sequence/sequence.c` — generic SQL-level sequence logic
- `access/sequence/seqlocalam.c` — the existing heap-page implementation,
  isolated behind a callback shape
- `access/sequence/seqlocal_xlog.c` — WAL replay
- `access/rmgrdesc/seqlocaldesc.c` — RMGR description
- WAL records renamed to `SequenceLocal`-prefixed types

This is the prep work that makes the legacy code look like one AM among many
before the API exists.

**0003 — `e28fd8a6180` Backend support.** This is the heart of the feature.

- New file `src/include/access/sequenceam.h` defines the AM API: a
  `SequenceAmRoutine` struct with seven callbacks — `get_table_am`, `init`,
  `nextval`, `setval`, `reset`, `get_state`, `change_persistence` — and a set
  of `sequence_*` inline wrappers that dispatch through `rel->rd_sequenceam`.
- New file `src/backend/access/sequence/sequenceamapi.c` plus
  `GetSequenceAmRoutine()` / `GetSequenceAmRoutineId()` resolve handler
  functions to vtables.
- New `amtype = 's'` (`AMTYPE_SEQUENCE`) in `pg_am`, new pseudo-type
  `sequence_am_handler`, new macro `RELKIND_HAS_SEQUENCE_AM(relkind)` in
  `pg_class.h`, new column `rd_sequenceam` in `RelationData`.
- `seqlocal` is registered as a built-in AM in `pg_am.dat`. The legacy
  `seq_local_*` functions in `seqlocalam.c` are exposed as the seqlocal
  handler.
- Grammar: `CREATE SEQUENCE ... USING <am>` is now accepted (the existing
  `accessMethod` slot in `CreateStmt` is reused; `DefineRelation` was taught
  to resolve it via `get_sequence_am_oid` for `RELKIND_SEQUENCE`).
- A new GUC, `default_sequence_access_method` (default `'seqlocal'`),
  parallels `default_table_access_method`.

**0004 — `bd90c8fb8df` Dump/restore support.** Adds round-trip preservation
of a sequence's AM:

- New `--no-sequence-access-method` option in `pg_dump`, `pg_dumpall`, and
  `pg_restore`.
- New `_selectSequenceAccessMethod()` in `pg_backup_archiver.c`, parallel to
  `_selectTableAccessMethod()`, emits `SET default_sequence_access_method =
  ...` only when the AM changes between TOC entries.
- Archive format version bumped to **K_VERS_1_17** to carry the new
  `sequenceam` TOC field.
- `pg_dump`'s sequence query joins `pg_class` / `pg_am` to obtain `amname`
  for each sequence (back-compatible for pre-18 servers, which return NULL).
- TAP coverage in `t/002_pg_dump.pl` exercises the SET-juggling logic.

**0005 — `545ba728433` Core documentation.** A new chapter
`doc/src/sgml/sequenceam.sgml` documenting the AM interface (handler
function, `SequenceAmRoutine`, storage and WAL options). `config.sgml`
documents the GUC; `create_access_method.sgml` and `create_sequence.sgml`
are updated for `TYPE SEQUENCE` and `USING <am>`.

**0006 — `df301db593d` Page-manipulation helpers.** A new header
`access/sequence/sequence_page.h` factors out the macros and inline helpers
for AMs that, like `seqlocal`, store their state on a single buffer page
(page-init, the magic-number trailer, tuple insertion). This is a refactor
that simplifies `seqlocalam.c` and shortens the snowflake implementation in
the next commit.

**0007 — `bcceceee753` `contrib/snowflake`.** A working reference extension
(~520 lines of C plus docs and tests). It provides a sequence AM that
generates 64-bit Snowflake IDs (41-bit ms timestamp, 10-bit machine ID,
12-bit counter), with a GUC `snowflake.machine_id` and an SQL function
`snowflake_get(int8) returns record` for decoding. It reuses
`sequence_page.h` for its single-page layout and demonstrates the full
plug-in path end-to-end.

## What the API contract looks like for an AM author

```sql
CREATE ACCESS METHOD myam TYPE SEQUENCE HANDLER my_handler;
CREATE SEQUENCE my_seq USING myam;
```

The handler function returns a `static const SequenceAmRoutine` whose seven
callbacks cover the lifecycle: column-set selection (via `get_table_am` —
the underlying table AM that backs the on-disk representation),
initialisation, `nextval` / `setval` / `reset`, state introspection for
`pg_sequence_last_value()` / ALTER SEQUENCE, and persistence transitions
(`UNLOGGED` ↔ `LOGGED`). Crash safety is the AM author's responsibility —
they can use generic WAL or a custom rmgr.

## What this unlocks

- **Distributed-friendly identifiers** out of the box (snowflake), without
  forking core.
- **Custom storage strategies** — e.g. cluster-wide, externally-allocated,
  time-based, or off-page sequences — as extensions.
- **No regression for existing users**: `seqlocal` is the default, behaviour
  is bit-identical, and pg_dump / pg_restore round-trip the AM only when
  it's non-default.

## Footprint summary

| Layer     | Surface added                                                                                       |
| --------- | --------------------------------------------------------------------------------------------------- |
| Catalog   | new `amtype = 's'`, new `RELKIND_HAS_SEQUENCE_AM`, new pseudo-type, new `rd_sequenceam`             |
| Grammar   | `CREATE SEQUENCE ... USING <am>`                                                                    |
| GUC       | `default_sequence_access_method`                                                                    |
| API       | `sequenceam.h` (7 callbacks), `sequence_page.h` (single-page helpers)                               |
| Tools     | `pg_dump` / `pg_dumpall` / `pg_restore` `--no-sequence-access-method`, archive format `1.17`        |
| Built-ins | `seqlocal` (existing behaviour, repackaged)                                                         |
| Contrib   | `snowflake` reference extension                                                                     |
| Docs      | new `sequenceam` chapter, updated `CREATE ACCESS METHOD` / `CREATE SEQUENCE`                        |