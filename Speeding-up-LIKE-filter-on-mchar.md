# Speeding up `LIKE` on `mchar` / `mvarchar`

_Feature report — 2026-04-18_

[Project branch](https://github.com/danolivo/pgdev/tree/1C_18_1-mvarchar-speedup)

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

**Pattern classification at cache build.** `classify_pattern()` walks
the lowered pattern once and sets two flags:

- `is_simple_substring`: true when the pattern has the shape `%LITERAL%`
  with no wildcards or escapes in between.
- `case_neutral`: true when every code point equals `u_tolower(c)` and
  `u_toupper(c)`.

**Per-row dispatch in `execute_like_cached()`.** Given a text datum:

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

## Result

For the target query the expected end-to-end runtime drops from
**614 ms to ~300 ms** (approximately 2× speedup). The LIKE filter is no
longer the dominant cost; after the changes it accounts for roughly
25 % of per-row time, with the bitmap heap scan machinery
(`read_stream`, buffer pinning) now the ceiling. Further LIKE-side
optimisation — a `memmem`-based substring search, a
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
