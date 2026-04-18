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
