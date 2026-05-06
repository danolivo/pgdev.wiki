# Pulled-up SEMI/ANTI relocation — solution summary

## The idea

When PostgreSQL converts a `WHERE`-level `EXISTS` or `IN` sublink into a
SEMI/ANTI join, the historical code inserts the new join at the *top* of
the available scope — wrapping the entire surrounding subtree.  Once
`join_collapse_limit` prevents `deconstruct_jointree` from flattening
that subtree, the SEMI is stranded above many siblings, and the
existence-test relation is forced to be joined last regardless of its
selectivity.

This patch splices the new SEMI/ANTI **at the deepest legal slot in the
join tree whose subtree already covers every relation the new join's
qualifications reference** — typically right next to the rel the
existence test correlates with.  The result: the SEMI survives
`join_collapse_limit` flattening as a tightly-coupled pair with the rel
it references, and the planner can consider join orders like
`(T1 SEMI Tx) JOIN T2 JOIN ... JOIN Tn` rather than always
`(T1 JOIN T2 JOIN ... JOIN Tn) SEMI Tx`.

## Key design decisions

### 1. Descent only into non-nullable sides

The recursive descent (`find_sublink_jtlink`) only enters subtrees that
are non-nullable in the surrounding qual's scope:
- INNER JOIN: both sides
- LEFT JOIN: only larg
- RIGHT JOIN: only rarg
- FULL JOIN: never
- already-inserted SEMI/ANTI: only larg

This mirrors the `available_rels` discipline `pull_up_sublinks` already
maintains.  Pre-filtering with the SEMI cannot drop outer rows that the
original `WHERE` clause would have preserved, so semantics are
unchanged.

### 2. LATERAL references in the rarg are part of the anchor

A pulled-up ANY/IN sublink can carry LATERAL refs to outer rels inside
its rarg subquery.  `collect_sublink_rarg_lateral_rels` extracts those
varnos so the chosen insertion slot covers them too.  EXISTS pull-up
hoists its `whereClause` into `j->quals` and rejects subselects with
level-1 vars elsewhere, so its rarg is always anchor-free; the helper
short-circuits in that case.

### 3. Narrow `available_rels` for the recursive qual scan

After a deeper splice, `j->larg` covers only a subset of the original
scope.  The recursion into `j->quals` is given `larg_rels` (the new,
narrower set) rather than the wider `available_rels`.  Without this,
nested sublinks could pass the conversion check but have nowhere safe
to attach — producing free vars.  Trading a few rare nested-pull-up
opportunities for correctness is the right call.

### 4. Operational kill switch, not a threshold

`enable_pulled_up_semi_relocation` (default `on`, `PGC_USERSET`,
`QUERY_TUNING_METHOD`) reverts to the historical "wrap at the top"
placement when off.  This addresses two concerns:
- **Recovery without redeploy** if a workload exposes a plan-quality
  regression in a specific query.
- **Defence against the O(N²) descent cost** without pre-optimising
  the algorithm — flip the GUC, measure, then decide whether to fix
  the cliff.

A magic numerical threshold (`if (jointree_size > 50) skip`) was
explicitly rejected — it creates a hidden planning cliff that nobody
can see, tune, or document.  GUCs are visible; constants aren't.

### 5. Defensive programming

- `check_stack_depth()` at the top of the recursive descent —
  user-input-driven recursion must never crash the backend on
  pathological input.
- Pre-condition `Assert(slot != NULL)`.
- Post-condition Assert under `USE_ASSERT_CHECKING`: the chosen
  subtree must cover `target_rels`.  A descent bug that returned the
  wrong slot would silently produce a join whose qual contains free
  vars; this catches it at the splice site.

### 6. Honest cost documentation

The descent is **O(N²) bitmapset ops in the worst case** (left-deep
join tree, N rels), driven by repeated `get_relids_in_jointree` calls.
For typical queries (N ≤ 30) this is sub-100µs and dominated by the
surrounding planner work; for very large generated queries it becomes
measurable.  The README documents this explicitly rather than hiding
it.  The improvement path (precomputed-relids cache, O(N²) → O(N)) is
deferred until measurement shows it's needed.

### 7. Extension impact disclosed

Extensions that walk `parse->jointree` between `pull_up_sublinks` and
`deconstruct_jointree` — `pg_hint_plan`, AQO, similar planner-shaping
extensions — see the deeper insertion topology rather than the
historical "always at the top" placement.  The README names them so
extension authors know to test against the new behaviour.

## What this is *not*

- Not a replacement for `join_collapse_limit` — that GUC still
  governs user-written joins.
- Not a join-order optimiser change — it only relocates the SEMI;
  the planner's join-order search runs unchanged on the resulting
  jointree.
- Not a parsing or rewriting change — `pull_up_sublinks` still
  decides *whether* to convert a sublink; this patch only changes
  *where* the conversion result is spliced.
- Not bounded by query size in any hard sense — large queries pay
  more planning time but always produce valid plans.  The kill
  switch is the safety valve, not a threshold.

## Summary in one sentence

Splice pulled-up SEMI/ANTI joins at the deepest legal point in the
jointree that covers their referenced rels — controlled by
`enable_pulled_up_semi_relocation`, defended by `check_stack_depth`
and post-condition Asserts, and bounded operationally rather than
algorithmically.

# If we hit 300+-join queries: improvement plan

The current code adds **O(N²) bitmapset operations per pulled-up sublink** to
`find_sublink_jtlink`. At N=300, that's ~45,000 ops per sublink — multi-
millisecond planning overhead per EXISTS/IN clause. Here's the work plan,
in order of cost-vs-payoff.

## 1. Operational mitigation (already shipped)

`enable_pulled_up_semi_relocation = off` falls back to the historical
"wrap at the top" placement and bypasses the descent entirely. Zero
planning-time overhead, zero measurement needed. **Use this first** if a
customer reports a regression — it buys time to fix the algorithm without
redeploying.

## 2. Measure first, fix second

Before any algorithmic work, get numbers:
- Add a `perf record` or `pg_stat_statements`-with-`track_planning=on`
  capture on a representative 300-join workload.
- Compare planning time with the GUC on vs off. If the gap is < 5%,
  leave it alone.
- If the gap is significant, profile to confirm `find_sublink_jtlink`
  and `get_relids_in_jointree` are the dominant cost (they should be,
  but verify).

Don't fix asymptotic complexity on speculation.

## 3. Algorithmic fix — precomputed relids cache

Replace the per-level `get_relids_in_jointree` walk with a single
bottom-up pass that caches every subtree's relids in a
`Node *` → `Relids` HTAB, built once per `pull_up_sublinks` invocation.

    typedef struct JointreeRelidsCache {
        HTAB *map;  /* Node * → Relids, planner-context */
    } JointreeRelidsCache;

Total cost per sublink: O(N) cache build + O(depth) lookups =
**O(N) instead of O(N²)**. For N=300 this collapses 45,000 bitmap ops
to ~600. The cache is rebuilt per sublink because each insertion mutates
the tree, but the rebuild is cheap.

Implementation sketch:
- Build cache at entry to `insert_pulled_up_sublink_join`.
- `find_sublink_jtlink` does
  `hash_search(cache->map, &child, HASH_FIND, ...)` instead of
  recomputing.
- Cache lives in planner CurrentMemoryContext; no explicit cleanup
  needed.

Estimated diff: ~40 lines.

## 4. Smarter alternative — thread relids through existing recursion

`pull_up_sublinks_jointree_recurse` already returns subtree relids via
its `Relids *relids` out-parameter. Extend
`pull_up_sublinks_qual_recurse` and `insert_pulled_up_sublink_join` to
receive that information from the caller and pass it down, so no
separate walk is needed.

More invasive (touches three function signatures) but eliminates the
redundancy at the source rather than caching around it. Heikki-school:
"single source of truth for subtree relids."

Defer this unless option 3 proves insufficient.

## 5. Don't add a magic threshold

The earlier review argued this and it stands: a
`if (jointree_size > 50) skip_relocation` constant would create a
planning cliff users can't see or tune. The kill-switch GUC is the
right shape — explicit, observable, recoverable. A hidden threshold
is the wrong shape.

## 6. Nice-to-have: depth-aware short-circuiting

Even without the cache, one cheap improvement: track descent depth and
bail to "insert at slot" once we've descended past, say, 20 levels. The
deepest legal placement at depth ≥ 20 is rarely meaningfully better
than at depth 20 — the SEMI is already adjacent enough. Bounds the
descent at O(20·N) regardless of tree shape.

This is a cap, not a threshold — the optimisation still fires, just
stops descending at some point. Less invasive than the cache, but
degrades plan quality on pathologically deep trees. Only worth it if
measurements show #3 is too disruptive.

---

## Summary

| Step                       | When                          | Cost          | Payoff                          |
|----------------------------|-------------------------------|---------------|---------------------------------|
| 1. GUC kill switch         | Already shipped               | 0             | Recover from regression today   |
| 2. Measure                 | First response to a report    | hours         | Confirms whether to fix         |
| 3. Precomputed cache       | If measurements warrant       | ~40 lines     | O(N²) → O(N)                    |
| 4. Thread relids through   | If #3 isn't enough            | ~3 signatures | Eliminates redundancy           |
| 5. Magic threshold         | **Never**                     | —             | Wrong shape                     |
| 6. Depth cap               | Fallback if cache too invasive| ~10 lines     | Bounded descent                 |

**Default plan:** ship the GUC, wait for a real report, measure, then
implement option 3. Don't pre-optimise.