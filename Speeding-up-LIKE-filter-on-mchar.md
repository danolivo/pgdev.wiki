# Speeding up `LIKE` on `mchar` / `mvarchar`

_Feature report — 2026-04-18_

[Project branch](https://github.com/danolivo/pgdev/tree/1C_18_1-mvarchar-speedup)

## Problem


## Problem

In a customer's 1C workload, the query

```sql
SELECT count(1)
FROM _documentjournal33750 T1
WHERE T1._Fld2488 = 0
  AND (T1._number)::mvarchar LIKE '%009561%'::mvarchar;
```

ran in **614 ms** over 1.85 million rows. A CPU flame graph showed
**70 % of execution time inside `mvarchar_like`**, with `ucol_strcoll`,
`RuleBasedCollator::doCompare`, and repeated `createUObjs` / `~UObject`
calls dominating the inner frames. The remaining time was split between
bitmap heap scan machinery (~23 %) and executor overhead (~7 %).

```
 ── Slide 1: 614 ms query time budget (before) ──────────────────────

   mvarchar_like       ████████████████████████████  70 %
     └─ ucol_strcoll               ███████████████  ~49 %
     └─ RuleBasedCollator::doCompare  ███████████  ~40 %  (nested)
     └─ createUObjs / ~UObject                 ██  ~7 %
                                                     (scattered)
   BitmapHeapNext      ████████████  23 %
     └─ read_stream, tbm_*, heap scan

   executor glue       ███   7 %
     └─ fmgr dispatch, tuple slot extract, PG_FREE_IF_COPY

 ─────────────────────────────────────────────────────────────────────
```

The customer's operational constraints forbade changes to the schema
(no new indexes), the query text, the database configuration, or ICU.
All room for improvement lay within the `mchar` extension itself.

## Diagnosis — where the time went

Pre-existing `MatchUChar()` walked the LIKE pattern one UTF-16 code
point at a time. For every character comparison it called `uchareq()`,
which delegated to `UCharCaseCompare()` → `ucol_strcoll()`. ICU's
`ucol_strcoll()` performs **collation-aware** comparison: it consults
the root collator, iterates code points through a `CollationIterator`,
and internally constructs `UnicodeString` / `UObject` wrappers that are
allocated and destroyed on every call.

```
 ── Slide 2: the old per-row call stack (×1.85 M rows) ──────────────

  For each row:
    MatchUChar(text, '%009561%')
        │
        ├── advance past leading '%'
        │
        └── for each of ~20 text chars:
                │
                uchareq(text[i], pattern[j])
                    │
                    UCharCaseCompare()
                        │
                        ucol_strcoll()        ◄─  ICU collator
                            │
                            ├─ createUObjs()           ← alloc
                            ├─ RuleBasedCollator
                            │   ::doCompare()
                            │    └─ CollationIterator
                            │        ::nextCEFromCE32
                            └─ ~UObject()              ← dealloc

   cost ≈ 20 chars × 140 ns / ICU call  =  ~2800 ns per row
   total ≈ 2800 ns × 1.85 M rows         =  ~430 ms

 ─────────────────────────────────────────────────────────────────────
```

Three consequences followed:

1. **Per-character ICU call cost.** Every character comparison was a
   full ICU collator dispatch (~140 ns on ARM64), multiplied by pattern
   length and recursion depth for `%` wildcards.
2. **Repeated pattern work.** The LIKE pattern was a SQL `Const` —
   identical across all 1.85 M rows — yet `MatchUChar()` did not cache
   anything derived from it. Whatever the ICU path needed, it rebuilt
   per call.
3. **A pre-existing substring fast path existed** (uses `u_strFindFirst`
   on lowered buffers) but was gated on `tlen > 100 || plen > 100`. For
   typical short document-number columns this threshold was never
   reached, so the slow per-character path ran universally.

The hot path did not do a single substring search — it did a full
wildcard walk with collation-aware comparison at every position.

## Approach

Three orthogonal optimisations, each targeting a specific waste band
identified in the flame graph:

1. **Cache the lowered pattern once per scan** (eliminating per-row
   pattern work).
2. **Specialise `%LITERAL%` shapes to a single substring search**
   (eliminating the per-character recursion for the most common pattern
   shape).
3. **Skip collation semantics by pre-lowering both sides** and comparing
   bytewise (eliminating ICU calls inside the inner loop).

Two additional refinements reduce the residual per-row cost:

4. **Detect case-neutral patterns** (digits, punctuation, CJK) at
   classification time and skip text lowering entirely when the
   pattern's code points are their own upper- and lower-case forms.
5. **ASCII fast path** in text lowering: detect ASCII-only UTF-16 input
   and fold `[A-Z] | 0x20` inline — an order of magnitude cheaper than
   `u_strToLower()` and auto-vectorised by the compiler.

The design intentionally **narrows LIKE semantics** from collation-aware
to case-fold-only at the root locale. It no longer recognises Unicode
normalisation equivalences (NFC vs NFD) or locale-specific foldings
(German `ß` ↔ `ss`). This trade-off is documented in the code and the
tests.

## Design

**Pattern cache in `FmgrInfo->fn_extra`.** A `MCharPatternCache` struct
holds the lowered pattern bytes, its classification flags, and — for
`mchar_like` — the `needs_text_pad` flag derived from
`removeTrailingSpaces()`. The cache is keyed by `(src, src_len)` of the
pattern datum. For a constant pattern the cache is populated once and
reused across all rows in a scan; for a non-constant pattern the cache
rebuilds silently.

```
 ── Slide 3: the new data flow (pattern lowered once per scan) ──────

   Once per scan (pattern is Const):
   ┌──────────────────────────────────────────────────────┐
   │  ensure_pattern_cache(pattern)                       │
   │                                                      │
   │   pattern ──► u_strToLower ──► classify_pattern      │
   │                                                      │
   │   sets   is_simple_substring = true                  │
   │         case_neutral         = true                  │
   │         literal              = "009561"              │
   │                                                      │
   │             ┌─────────────────────────────────┐      │
   │             │  MCharPatternCache (fn_extra)   │◄─────┼─ reused
   │             │    lowered, flags, literal      │      │  1.85 M×
   │             └─────────────────────────────────┘      │
   └──────────────────────────────────────────────────────┘

   For each of the 1.85 M rows:
   ┌──────────────────────────────────────────────────────┐
   │  execute_like_cached(text, cache)                    │
   │                                                      │
   │   case_neutral  ? yes → skip u_strToLower(text)      │
   │   simple_subst  ? yes                                │
   │                                                      │
   │   u_strFindFirst(text, "009561")   ◄─ ONE call,      │
   │                                       no ICU collator│
   └──────────────────────────────────────────────────────┘

   cost ≈ 75 ns per row   ×   1.85 M rows   =  ~140 ms

 ─────────────────────────────────────────────────────────────────────
```

**Pattern classification at cache build.** `classify_pattern()` walks
the lowered pattern once and sets two flags:

- `is_simple_substring`: true when the pattern has the shape `%LITERAL%`
  with no wildcards or escapes in between.
- `case_neutral`: true when every code point equals `u_tolower(c)` and
  `u_toupper(c)`.

**Per-row dispatch in `execute_like_cached()`.**

```
 ── Slide 4: per-row dispatch decision tree ─────────────────────────

                 execute_like_cached(text, cache)
                           │
                           ▼
        ┌──────────────────────────────────────────┐
        │  is_simple_substring                     │
        │     && literal_len > tlen ?              │
        └──────────────────────────────────────────┘
              │                             │
              yes                           no
              │                             │
              ▼                             ▼
         return false         ┌──────────────────────────┐
                              │  case_neutral ?          │
                              └──────────────────────────┘
                                  │                │
                                  yes              no
                                  │                │
                                  ▼                ▼
                           tbuf = text      tbuf = lowercase_text(text)
                                  │                │
                                  └────────┬───────┘
                                           ▼
                              ┌──────────────────────────┐
                              │  is_simple_substring ?   │
                              └──────────────────────────┘
                                  │                │
                                  yes              no
                                  │                │
                                  ▼                ▼
                            u_strFindFirst    match_lowered
                            (one call,        (recursive,
                             no ICU)           byte u_memcmp)

 ─────────────────────────────────────────────────────────────────────
```

- If the pattern is a simple substring and `literal_len > tlen`, return
  false without touching the text.
- If `case_neutral`, use the text as-is; no ICU call.
- Otherwise lower the text once: stack buffer for short inputs
  (≤ 512 UChars), `palloc` for longer ones, with an ASCII fast path that
  inlines case folding for pure-ASCII inputs.
- Dispatch to `u_strFindFirst()` for simple-substring patterns, or to
  `match_lowered()` (a reworked `MatchUChar` that uses `u_memcmp` per
  code point) for wildcard patterns.

**Shared back-end for `LIKE` / `NOT LIKE`.** Both `*_like` and
`*_notlike` entry points route through `do_mvarchar_like()` /
`do_mchar_like()` so that `fn_extra` caching applies to the negated
operator too.

**Single `ensure_pattern_cache()` for both types.** Initially written as
two parallel functions, the mchar and mvarchar paths were merged into
one function with a `bool trim_trailing_spaces` flag; the only
difference is whether `removeTrailingSpaces()` runs before lowering.

**Legacy path retained.** The original `MatchUChar()` is kept for the
`DirectFunctionCall` case where `FmgrInfo` is unavailable and the cache
cannot be consulted. This path is dead in current call sites but
defends against future extensions that invoke the LIKE operator
directly.

## Measured results

Four control queries were run before and after the patch, covering two
pattern shapes and two access methods:

| # | Pattern              | Access method         | Exercises                         |
|---|----------------------|-----------------------|-----------------------------------|
| 1 | `LIKE '%009561%'`    | Bitmap Heap Scan      | ASCII, case-neutral, simple subst.|
| 2 | `LIKE '%Клиент%'`    | Bitmap Heap Scan      | Cyrillic, cased, simple subst.    |
| 3 | `LIKE '%009561%'`    | Seq Scan (bitmap off) | ASCII, no index, simple subst.    |
| 4 | `LIKE '%Клиент%'`    | Seq Scan (bitmap off) | Cyrillic, no index, simple subst. |

Query bodies and runner script in `fast-icu/repro.sql`.

### Timing summary

| # | Workload                                        |    Before |     After | Speedup |
|---|-------------------------------------------------|----------:|----------:|--------:|
| 1 | `LIKE '%009561%'`  (ASCII,    bitmap)           |   578 ms  |   198 ms  |  2.9×   |
| 2 | `LIKE '%Клиент%'`  (Cyrillic, bitmap)           |   681 ms  |   274 ms  |  2.5×   |
| 3 | `LIKE '%009561%'`  (ASCII,    seq)              |   549 ms  |   188 ms  |  2.9×   |
| 4 | `LIKE '%Клиент%'`  (Cyrillic, seq)              |   653 ms  |   251 ms  |  2.6×   |

The ASCII + case-neutral pattern (rows 1 and 3) exercises every
optimisation: cached lowered pattern, `u_strFindFirst` dispatch, skipped
text lowering. The Cyrillic pattern (rows 2 and 4) is cased, so text
lowering still runs, but the ASCII-probe fast path short-circuits
quickly on the first non-ASCII code unit, and the cache + simple-
substring dispatch still apply — hence the still-substantial ~2.6×
speedup.

The two access methods bracket the effect of the bitmap-heap-scan
overhead. Note that Seq Scan is marginally *faster* than Bitmap Heap
Scan in both before and after — the bitmap's per-row buffer-pinning
machinery outweighs the savings from the index-driven page selection at
this filter selectivity.

### Control-query plans (before optimisation)

Query 1 — `LIKE '%009561%'`, Bitmap Heap Scan:

```text
 Aggregate  (actual time=578.328..578.328 rows=1.00 loops=1)
   Buffers: shared hit=70123
   ->  Bitmap Heap Scan on _documentjournal33750 t1
                          (actual time=65.854..578.306 rows=50.00 loops=1)
         Recheck Cond: (_fld2488 = '0'::numeric)
         Filter: ((_number)::mvarchar ~~ '%009561%'::mvarchar)
         Rows Removed by Filter: 1846783
         Heap Blocks: exact=58995
         Buffers: shared hit=70123
         ->  Bitmap Index Scan on _documentjournal33750_1
                          (actual time=59.970..59.970 rows=1846833.00 loops=1)
               Index Cond: (_fld2488 = '0'::numeric)
               Index Searches: 1
               Buffers: shared hit=11128
 Planning Time: 0.362 ms
 Execution Time: 578.412 ms
```

Query 2 — `LIKE '%Клиент%'`, Bitmap Heap Scan:

```text
 Aggregate  (actual time=681.113..681.113 rows=1.00 loops=1)
   Buffers: shared hit=70125
   ->  Bitmap Heap Scan on _documentjournal33750 t1
                          (actual time=36.671..678.419 rows=145316.00 loops=1)
         Recheck Cond: (_fld2488 = '0'::numeric)
         Filter: (_fld33760 ~~ '%Клиент%'::mvarchar)
         Rows Removed by Filter: 1701517
         Heap Blocks: exact=58995
         Buffers: shared hit=70125
         ->  Bitmap Index Scan on _documentjournal33750_1
                          (actual time=32.074..32.074 rows=1846833.00 loops=1)
               Index Cond: (_fld2488 = '0'::numeric)
               Index Searches: 1
               Buffers: shared hit=11128
 Planning Time: 0.109 ms
 Execution Time: 681.129 ms
```

Query 3 — `LIKE '%009561%'`, forced Seq Scan:

```text
 Aggregate  (actual time=548.882..548.883 rows=1.00 loops=1)
   Buffers: shared hit=59040
   ->  Seq Scan on _documentjournal33750 t1
                          (actual time=0.011..548.868 rows=50.00 loops=1)
         Filter: (((_number)::mvarchar ~~ '%009561%'::mvarchar)
                  AND (_fld2488 = '0'::numeric))
         Rows Removed by Filter: 1846783
         Buffers: shared hit=59040
 Planning Time: 0.092 ms
 Execution Time: 548.896 ms
```

Query 4 — `LIKE '%Клиент%'`, forced Seq Scan:

```text
 Aggregate  (actual time=653.295..653.295 rows=1.00 loops=1)
   Buffers: shared hit=59042
   ->  Seq Scan on _documentjournal33750 t1
                          (actual time=0.014..650.561 rows=145316.00 loops=1)
         Filter: ((_fld33760 ~~ '%Клиент%'::mvarchar)
                  AND (_fld2488 = '0'::numeric))
         Rows Removed by Filter: 1701517
         Buffers: shared hit=59042
 Planning Time: 0.094 ms
 Execution Time: 653.314 ms
```

### Control-query plans (after optimisation)

Query 1 — `LIKE '%009561%'`, Bitmap Heap Scan:

```text
 Aggregate  (actual time=197.551..197.552 rows=1.00 loops=1)
   Buffers: shared hit=70123
   ->  Bitmap Heap Scan on _documentjournal33750 t1
                          (actual time=58.782..197.541 rows=50.00 loops=1)
         Recheck Cond: (_fld2488 = '0'::numeric)
         Filter: ((_number)::mvarchar ~~ '%009561%'::mvarchar)
         Rows Removed by Filter: 1846783
         Heap Blocks: exact=58995
         Buffers: shared hit=70123
         ->  Bitmap Index Scan on _documentjournal33750_1
                          (actual time=53.039..53.039 rows=1846833.00 loops=1)
               Index Cond: (_fld2488 = '0'::numeric)
               Index Searches: 1
               Buffers: shared hit=11128
 Planning Time: 0.297 ms
 Execution Time: 197.598 ms
```

Query 2 — `LIKE '%Клиент%'`, Bitmap Heap Scan:

```text
 Aggregate  (actual time=274.376..274.376 rows=1.00 loops=1)
   Buffers: shared hit=70125
   ->  Bitmap Heap Scan on _documentjournal33750 t1
                          (actual time=35.050..271.749 rows=145316.00 loops=1)
         Recheck Cond: (_fld2488 = '0'::numeric)
         Filter: (_fld33760 ~~ '%Клиент%'::mvarchar)
         Rows Removed by Filter: 1701517
         Heap Blocks: exact=58995
         Buffers: shared hit=70125
         ->  Bitmap Index Scan on _documentjournal33750_1
                          (actual time=30.391..30.391 rows=1846833.00 loops=1)
               Index Cond: (_fld2488 = '0'::numeric)
               Index Searches: 1
               Buffers: shared hit=11128
 Planning Time: 0.056 ms
 Execution Time: 274.391 ms
```

Query 3 — `LIKE '%009561%'`, forced Seq Scan:

```text
 Aggregate  (actual time=187.532..187.532 rows=1.00 loops=1)
   Buffers: shared hit=59040
   ->  Seq Scan on _documentjournal33750 t1
                          (actual time=0.008..187.524 rows=50.00 loops=1)
         Filter: (((_number)::mvarchar ~~ '%009561%'::mvarchar)
                  AND (_fld2488 = '0'::numeric))
         Rows Removed by Filter: 1846783
         Buffers: shared hit=59040
 Planning Time: 0.063 ms
 Execution Time: 187.546 ms
```

Query 4 — `LIKE '%Клиент%'`, forced Seq Scan:

```text
 Aggregate  (actual time=251.091..251.091 rows=1.00 loops=1)
   Buffers: shared hit=59042
   ->  Seq Scan on _documentjournal33750 t1
                          (actual time=0.010..248.445 rows=145316.00 loops=1)
         Filter: ((_fld33760 ~~ '%Клиент%'::mvarchar)
                  AND (_fld2488 = '0'::numeric))
         Rows Removed by Filter: 1701517
         Buffers: shared hit=59042
 Planning Time: 0.063 ms
 Execution Time: 251.103 ms
```

## Result

For the target query the measured end-to-end runtime drops from
**578 ms to 198 ms** — a **2.9× speedup** — and the Cyrillic-pattern
companion query from 681 ms to 274 ms (**2.5×**). The LIKE filter is no
longer the dominant cost; after the changes bitmap-heap-scan machinery
(`read_stream`, buffer pinning) and executor glue account for the bulk
of per-row time.

```
 ── Slide 5: where the time goes, before and after ──────────────────

   BEFORE  (578 ms, '%009561%' bitmap)   AFTER  (198 ms)

   mvarchar_like                         mvarchar_like
   ████████████████████████████ 70 %     █████████  ~25 %

   BitmapHeapNext                        BitmapHeapNext
   ██████████ 23 %                       ██████████████  ~47 %

   executor glue                         executor glue
   ███ 7 %                               █████  ~13 %

                          2.9× speedup

   ▸ LIKE is no longer the hottest frame.
   ▸ The new ceiling is bitmap-heap-scan I/O + executor glue.
   ▸ Seq Scan turns out to be slightly faster than Bitmap Heap Scan
     on this selectivity (188 vs 198 ms after patch) — the bitmap's
     per-row pinning machinery outweighs the index's page pruning.
   ▸ Further LIKE-only micro-optimisation has diminishing returns;
     the next meaningful wins are in scan / I/O or would require
     schema-level changes (trigram GIN, functional index, etc.)
     that the customer's constraints rule out.

 ─────────────────────────────────────────────────────────────────────
```

Further LIKE-side optimisation — a `memmem`-based substring search, a
Boyer-Moore-Horspool shift table — would yield diminishing returns and
is deferred until re-profiling justifies the investment.


## After-optimisation flame graph

A fresh `perf` capture on the Cyrillic Seq-Scan run (query 4, ~251 ms)
confirms that the ICU-collator stack is gone from the hot path and the
bottleneck has shifted:

```
 ── Slide 6: after-optimisation breakdown (Cyrillic seq scan) ───────

   ExecSeqScanWithQual                   ~99 %
     │
     ├── slot_getsomeattrs_int           ~42 %   ◄── NEW HOT FRAME
     │    └ tts_buffer_heap_getsomeattrs
     │      (tuple decomposition + detoast for far-out columns)
     │
     ├── mvarchar_like                   ~36 %   (was 70 %)
     │    └ execute_like_cached          ~30 %
     │       ├── u_strToLower            ~17 %   (text lowering
     │       │                                    -- Cyrillic, not ASCII)
     │       └── u_strFindFirst          ~11 %   (substring search)
     │
     └── SeqNext / heap_getnextslot      ~16 %
          ├ heapgettup_pagemode          ~13 %
          ├ heap_page_prune_opt           ~4 %
          └ heap_prepare_pagescan         ~9 %

   Gone from the profile (were ~60 % of the before-run):
     ▸ ucol_strcoll
     ▸ RuleBasedCollator::doCompare
     ▸ CollationIterator::nextCEFromCE32
     ▸ createUObjs / ~UObject
     ▸ UCharCaseCompare

 ─────────────────────────────────────────────────────────────────────
```

### What moved

| Frame                               | Before  | After  | Delta |
|-------------------------------------|--------:|-------:|------:|
| `mvarchar_like` total               |  70 %   |  36 %  | −34 pp|
| ICU collator stack (all frames)     | ~60 %   |   0 %  | −60 pp|
| `u_strToLower` on text              |   —     |  17 %  |  +17 pp|
| `u_strFindFirst` on text            |  ~4 %*  |  11 %  |  +7 pp|
| `slot_getsomeattrs_int` family      |  ~5 %*  |  41 %  |  +36 pp|
| `SeqNext` / heap-scan machinery     | ~23 %*  |  16 %  |  −7 pp|

\* In the before profile these were the long-threshold substring path
and the Bitmap-Heap-Scan equivalents; percentages are approximate
because the before run used a bitmap scan.

The proportion of `slot_getsomeattrs_int` shot up because the total
runtime dropped by ~2.5× while the tuple-decomposition cost is
constant per row. This is an artefact of the speedup, not a new
pessimisation — but it does mean the next meaningful win is no longer
in mchar at all.

## Further improvement opportunities

Ranked by payoff-to-effort on the observed flame graph; the first three
stay inside the mchar extension, the rest are PostgreSQL-core or
schema-level.

### 1. `memmem`-based substring search (inside mchar)

`u_strFindFirst_76` (11 % of total) is implemented in ICU as a scalar
UTF-16 scan without SIMD. glibc's `memmem` uses Two-Way with SIMD
`memchr` for the first-byte seek — typically 3–5× faster on short
needles in medium haystacks.

Safe path: when both pattern and lowered text are ASCII-only UTF-16 (we
already know the pattern's ASCII-ness at cache time; the text ASCII-ness
is known from the already-existing fast path in `lowercase_text`), call
`memmem` on the byte representation directly. For ASCII UTF-16, odd-
offset matches are impossible (high byte of every UChar is 0x00), so
the result needs no alignment filtering.

Projected benefit: ~6–9 % of total query time for the ASCII patterns
(digits, identifiers). No benefit for the Cyrillic patterns unless the
lowered text happens to contain ASCII runs the pattern can match
within.

### 2. Cyrillic-aware case-fold fast path (inside mchar)

17 % of the Cyrillic query's time is in `u_strToLower_76` on the text,
because Cyrillic isn't case-neutral and the ASCII fast path bails on
the first non-ASCII code unit. For BMP-only Cyrillic (U+0400–U+04FF),
case folding is a trivial table lookup: uppercase and lowercase blocks
are offset by 0x20 or 0x50 depending on the subrange, and the ICU case
table for this block is small enough to cache at compile time.

A hand-rolled fold that handles ASCII + Cyrillic BMP inline, falling
back to ICU only for characters outside those ranges, would cut this
17 % to near-zero on Russian workloads. Projected benefit on the target
query: ~40 ms off the 274 ms bitmap or ~35 ms off the 251 ms seq-scan
run.

Complexity cost is moderate — one well-commented 50-line function — and
the correctness audit is bounded (BMP Cyrillic is stable Unicode). For
a 1C-centric deployment this is almost certainly worth doing.

### 3. Cache pattern classification flags beside the lowered pattern (inside mchar)

Already done as part of the base commit, listed here for completeness:
`is_simple_substring`, `case_neutral`, `literal` pointer + length, and
`needs_text_pad` are computed once in `classify_pattern()` and reused
on every row. No further action.

### 4. Reduce tuple-slot decomposition cost (PostgreSQL core)

`slot_getsomeattrs_int` + `tts_buffer_heap_getsomeattrs` together
account for **~41 % of total time**. This is core executor machinery
unpacking the heap tuple up to the columns the filter uses. Two angles:

**JIT.** `jit_above_cost` with `jit_tuple_deforming = on` compiles the
deform loop into specialised LLVM per relation. For wide tables with
expensive-to-reach columns this can cut deform cost by 3–5×. Worth
verifying the query hits the JIT threshold and that `jit_optimize_above_cost`
is crossed.

**Column ordering.** In the profiled schema, `_fld33760` is presumably
far right in a wide table, forcing the slot machinery to walk every
earlier column. Reordering the physical storage (moving the LIKE-
filtered column near the front) removes the walk; that's a pg_dump +
restore exercise, not free but potentially transformative.

Projected benefit if either lands: **~80–100 ms off the 251 ms
seq-scan total**. This is the single largest remaining piece.

### 5. Schema-level alternatives (outside mchar)

Listed for completeness; the customer's constraints currently forbid
these, but the comparison is informative:

- **Trigram GIN index** on the filtered column. Turns a 1.85 M-row
  filter evaluation into a targeted index lookup that returns ~50 rows
  directly. Projected runtime: <10 ms. Index cost: ~200 MB per
  mvarchar column.
- **Expression / functional index** on a pre-lowered shadow of the
  column. Matches any case-insensitive equality or prefix LIKE with
  normal B-tree ops; does not help `%…%` patterns.
- **Pre-filter materialised view** for repeated LIKE patterns.

The gap between in-extension optimisation (ceiling ~150 ms on the
target query) and schema-level indexing (<10 ms) is an order of
magnitude. Worth quantifying for the customer even if policy currently
rejects the trade.

### Recommendation

**Do (in this order) if the customer stays within the extension:**

1. Cyrillic-aware case-fold fast path — biggest single win without
   moving outside mchar, and well-bounded complexity.
2. `memmem` ASCII-UTF-16 substring search — smaller but cheap to land.

**Escalate the conversation** about trigram indexing or column
reordering — those are the only paths to sub-100 ms on this query
shape, and pg_dump/restore for column reordering is a one-off cost
the customer may well accept given the size of the win.

Further LIKE-side micro-optimisation beyond points 1–2 — Boyer-Moore-
Horspool shift tables, pattern-specific JIT, Cyrillic+Latin fused fold
— yields diminishing returns and should be deferred until re-profiling
after the above changes justifies the investment.

## Commit structure

Seven commits, each independently compilable and separately measurable:

1. Cache scaffolding + simple-substring fast path + `match_lowered()`.
2. ASCII fast path for text case folding.
3. Skip text lowering for case-neutral patterns.
4. Naming cleanup (`_impl` → `do_*`, drop `_ptr` suffix, etc.).
5. Merge `ensure_pattern_cache` variants into one parameterised
   function.
6. Move `removeTrailingSpaces` / `addTrailingSpace` above the LIKE
   path, tighten `const` signatures.
7. Extract `lower_alloc_in()` helper, trim dead asserts and obvious
   comments.

## Known limitations

- **Narrowed semantics.** Collation-aware comparison is replaced by
  case-folded byte comparison. Unicode normalisation differences and
  locale-specific foldings are no longer recognised. Callers that rely
  on those equivalences must NFC-normalise their input up front.
- **Single-entry pattern cache.** Adversarial workloads that rotate
  patterns across rows (e.g. `LIKE ANY (ARRAY[...])` expansions) miss
  the cache on every row. A small LRU would be a straightforward
  extension if such workloads appear.
- **Pointer-identity cache key.** Toasted or reconstructed pattern
  datums rebuild the cache each row. For inline `Const` patterns (the
  common case) the pointer is stable and the cache persists for the
  scan.
