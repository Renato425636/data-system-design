# Idempotency

A pipeline step is idempotent when running it twice with the same input leaves the system in the same state as running it once. It is the property that makes retries, re-runs and backfills safe, and every at-least-once system needs it.

## Why it is unavoidable

- Pub/Sub, Kafka and SQS redeliver messages.
- Orchestrators (Airflow, Step Functions) retry failed tasks, sometimes after the task actually succeeded.
- People re-run jobs during incidents.

If a step is not idempotent, each of those creates duplicates or double-counted metrics.

## Patterns

| Pattern | How | Fits |
|---|---|---|
| **Overwrite a partition** | Write the whole partition for the run's logical date with `WRITE_TRUNCATE` on `table$20261130` | Daily batch loads |
| **MERGE on a natural key** | `MERGE target USING staged ON t.id = s.id WHEN MATCHED THEN UPDATE ... WHEN NOT MATCHED THEN INSERT` | Upserts, CDC |
| **Dedupe on read** | Keep the latest row per key with `QUALIFY ROW_NUMBER() OVER (PARTITION BY id ORDER BY updated_at DESC) = 1` | Append-only raw tables |
| **Idempotency key** | Client sends a unique key; server stores the first result per key and returns it on retries | APIs that create things (grants, payments) |
| **Deterministic output paths** | `gs://bucket/table/dt=2026-11-30/run.parquet` derived from the logical date, never from `now()` | File-based lakes |

## The logical date rule

Every run must be parameterised by the **logical date it processes**, not by the wall-clock time it runs. Airflow's `data_interval_start` exists for this. A job that computes "yesterday" from `now()` produces a different result when re-run tomorrow.

```python
# Bad: depends on when it runs
start = date.today() - timedelta(days=1)

# Good: depends only on the run's parameters
start = context["data_interval_start"].date()
```

## Exactly-once effect in streaming

Transport is at-least-once; the effect can still be exactly-once:

1. Give every event a stable id at the source (`event_id`).
2. Write with a sink that deduplicates on it (BigQuery Storage Write API with committed streams and offsets, or a `MERGE` from a staging table).
3. Downstream aggregates read from the deduplicated layer only.

## Interview check

Ask yourself of each step: *"If this runs twice, what changes?"* If the answer is anything other than "nothing", say which pattern above fixes it.
