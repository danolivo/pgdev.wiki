# Key branches

- [JOIN clause extstat](https://github.com/danolivo/pgdev/tree/ext-stats-joins-series). Tomas Vondra's patchset rebased on current master
- [1C v.18](https://github.com/danolivo/pgdev/tree/1C_18_1). Includes parallel temp tables. [1C v.19 minimal](REL_19-1C-selfmade) - only necessary 1C-related patches.
- [1C v.17](https://github.com/danolivo/pgdev/tree/1C-17_5)
- [Parallel Temp Tables v.18](https://github.com/danolivo/pgdev/tree/ptt-rel-18), [master](https://github.com/danolivo/pgdev/tree/temp-bufers-stat-master-boolflag).
- [ICU speedup](https://github.com/danolivo/pgdev/tree/1C_18_1-mvarchar-speedup). An attempt to make it faster.
- [Batch Logical Replication](https://github.com/danolivo/pgdev/tree/lr-multi-insert)
- [Estimate By Index](https://github.com/danolivo/pgdev/tree/estimate-by-index). An attempt to employ indexes in the optimiser.
- [Smart sublink pullup](https://github.com/danolivo/pgdev/tree/relocate-subplan). Transforming SubLink to JOIN do it smarter: for the outer part of the SEMI JOIN, use only a minimal set of relations referenced in the SubLink [description](https://github.com/danolivo/pgdev/wiki/Smart-SubLink-pull%E2%80%90up). [version for PG18](https://github.com/danolivo/pgdev/tree/relocate-subplan-v18) is attached.
- [date_func transform](https://github.com/danolivo/pgdev/tree/date_trunc_transform), [v.18](https://github.com/danolivo/pgdev/tree/date_trunc_transform_v18). Transforms the equivalence between TIMESTAMP and DATE into a range inequality, [v18-full](https://github.com/danolivo/pgdev/tree/date_trunc_transform_v18_full).
- [Prioritise Plan Cache Options](https://github.com/danolivo/pgdev/tree/plan-cache-mode-cursor-opts)
- Vondra's bloom filter [v.18](https://github.com/danolivo/pgdev/tree/1C_18_1-bloom)
- Heaptrack [master](https://github.com/danolivo/pgdev/tree/heaptrack)
- Reduce planner's memory consumption [master](https://github.com/danolivo/pgdev/tree/preserve-mem), [v.18 1C](https://github.com/danolivo/pgdev/tree/1C_18_1-preserve-mem)
- Parallel Hash Aggregate [master](https://github.com/danolivo/pgdev/tree/pha-v14)
- numeric optimisation [master](https://github.com/danolivo/pgdev/tree/numeric-int128-agg-fastpath), [after tuning](https://github.com/danolivo/pgdev/tree/numeric-unpack-ext-v2), [fast EQ/NEQ](https://github.com/danolivo/pgdev/tree/numeric-equality)
- numeric aggregate optimisation [master](https://github.com/danolivo/pgdev/tree/further-agg-speedup).
- Sort (and GROUP-BY reorder) optimisation ([REL_18](https://github.com/danolivo/pgdev/tree/sortcost-on-REL_18_STABLE)).
- Fix GCC 12-15 non-optimal COPY: [master](https://github.com/danolivo/pgdev/tree/short-varlena-copy-v2).

## Polymorphic References Resolution
- Lazy Join [master](https://github.com/danolivo/pgdev/tree/lazy-join), [v.18](https://github.com/danolivo/pgdev/tree/lazy-join-v18), [old v18](https://github.com/danolivo/pgdev/tree/1C_18_1-lazy-join), [discussion](https://www.postgresql.org/message-id/flat/CAKE%3DrqQ-LHuh2eVsKC7ihkRJoCBZafSR72o3Xk4Xb%3DLcQMQfsA%40mail.gmail.com)
- [Force Bounded Sort](https://github.com/danolivo/pgdev/tree/bounded-left-join-outer), [v18](https://github.com/danolivo/pgdev/tree/bounded-left-join-outer-v18), [v18-1C](https://github.com/danolivo/pgdev/tree/bounded-left-join-outer-v18-1C), [discussion](https://www.postgresql.org/message-id/19a9265c-c441-4a43-bc0d-dac533438da0%40gmail.com),
[Fresh master revision](https://github.com/danolivo/pgdev/tree/temp-bufers-stat-master-boolflag).
- [Extend Collapse Limit](https://github.com/danolivo/pgdev/tree/resilient-collapse-limit), [v18](https://github.com/danolivo/pgdev/tree/resilient-collapse-limit-pg18)
