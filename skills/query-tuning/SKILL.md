---
name: query-tuning
description: Diagnose slow SQL queries using EXPLAIN ANALYZE, eliminate sequential scans and N+1 queries, and design composite indexes.
---

# SQL Query Tuning

1. Capture execution plan: `EXPLAIN (ANALYZE, BUFFERS)`.
2. Look for:
   - High-cost `Seq Scan` on large tables -> add targeted B-Tree / partial / covering index.
   - Row-estimate mismatches -> check stale statistics (`ANALYZE`) or non-sargable predicates (functions wrapping indexed columns).
   - Loop-issued N+1 queries -> replace with `JOIN` or batched `WHERE id = ANY($1)`.
3. Order composite index columns by equality predicates first, range/sort predicates second.
4. Re-run `EXPLAIN (ANALYZE, BUFFERS)` and compare buffers read and execution time.
