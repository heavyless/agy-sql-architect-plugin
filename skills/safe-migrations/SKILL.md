---
name: safe-migrations
description: Author zero-downtime database migrations using the expand-and-contract pattern with safe rollback steps.
---

# Zero-Downtime Migrations

1. **Expand**: Add nullable columns or new tables without breaking currently deployed application replicas.
2. **Backfill**: Populate data in small batches with throttling to avoid replication lag and lock contention.
3. **Switch**: Deploy code reading/writing the new structure.
4. **Contract**: Drop old columns/constraints only after all running instances stop referencing them.
5. Always document or provide a reversible down-migration strategy.
