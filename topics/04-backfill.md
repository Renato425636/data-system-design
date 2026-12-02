# Backfill

A backfill re-computes history: a new column for the last two years, a bug fix that changes past numbers, a source that re-sent a month of data. It is where pipelines that look fine day to day break.

## Preconditions

A pipeline can be backfilled safely only if it is:

1. **Idempotent per logical date** ([idempotency](03-idempotency.md)): re-running 2026-03-14 replaces 2026-03-14, nothing else.
2. **Parameterised by date range**, not by "today".
3. **Reading from an immutable source of truth**: a raw, append-only layer that still has the history. If raw data expires before you need to backfill it, you cannot backfill.

## Plan

1. **Scope.** Which tables, which date range, which downstream consumers. Draw the lineage; a backfill of a staging model must cascade to every model that reads it.
2. **Estimate cost.** Dry-run one day, multiply by days. For BigQuery on-demand, bytes scanned × days × price per TiB. Flag it if it is large.
3. **Isolate.** Write to a shadow table or a separate dataset first (`fct_orders__backfill`), compare against production, then swap.
4. **Batch the range.** Process in chunks (one month at a time) with a concurrency limit, so one failure does not waste the whole run and quotas are not exhausted.
5. **Validate.** Row counts per partition, sums of key measures, and a diff against the old values with an expected explanation for each difference.
6. **Swap atomically.** `CREATE OR REPLACE TABLE ... CLONE` or a view switch, not a long series of partition writes consumers can see half-done.
7. **Communicate.** Tell consumers which numbers changed and why, before they notice.

## Tools

- **Airflow:** `airflow dags backfill -s 2026-01-01 -e 2026-03-31 my_dag` with `max_active_runs` limiting concurrency.
- **dbt:** `dbt run --select fct_orders+ --vars '{start_date: 2026-01-01, end_date: 2026-03-31}'` for incremental models that accept a range, or `--full-refresh` for small models.
- **BigQuery:** partition decorators (`table$20260314`) with `WRITE_TRUNCATE` to replace exactly one day.

## Late-arriving data is a continuous backfill

If sources deliver late, schedule a rolling re-process of the last N days (for example, the incremental model always rebuilds the trailing 3 days). Pick N from the observed lateness distribution, not by guess: the 99th percentile of `ingested_at - event_ts`.
