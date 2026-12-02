# Partitioning and clustering in BigQuery

BigQuery charges (on-demand) for bytes scanned and runs faster when it scans less. Partitioning and clustering are the two levers that decide how much a query scans.

## Partitioning

Splits a table into segments that queries can skip entirely.

| Type | Use when | Example |
|---|---|---|
| Time-unit column (DAY / HOUR / MONTH / YEAR) | Queries filter on a business date | `PARTITION BY DATE(event_ts)` |
| Ingestion time (`_PARTITIONTIME`) | No reliable business timestamp; append-only logs | raw landing tables |
| Integer range | Filters on a bounded integer key | `customer_bucket` 0–999 |

Rules of thumb:

- **Pick the column most queries filter on**, not the one that looks natural. If every dashboard filters on `order_date`, partition on `order_date`, not `created_at`.
- **Aim for partitions of at least ~1 GB.** Thousands of tiny daily partitions add metadata overhead; use `MONTH` for low-volume tables.
- **Respect the partition limit** (currently 10,000 partitions per table). Hourly partitioning over years will hit it.
- **Turn on `require_partition_filter`** for large fact tables so nobody scans the whole history by accident.
- **Set `partition_expiration_days`** on raw and staging tables to enforce retention without jobs.

## Clustering

Sorts data inside each partition by up to four columns, so BigQuery can prune blocks.

- Order matters: put the column used in the most selective filters first.
- Works best on high-cardinality columns used in `WHERE`, `JOIN` and `GROUP BY`: `customer_id`, `account_id`, `country`.
- Clustering is maintained automatically and for free as data is written.
- Dry-run cost estimates **do not include** clustering pruning, so the real cost is often lower than the estimate. Measure with `INFORMATION_SCHEMA.JOBS` (`total_bytes_billed`).

## Combining them

```sql
CREATE TABLE analytics.fct_orders
PARTITION BY order_date
CLUSTER BY customer_id, status
OPTIONS (require_partition_filter = TRUE)
AS SELECT ...;
```

A query `WHERE order_date BETWEEN '2026-11-01' AND '2026-11-30' AND customer_id = 'c-123'` reads one month of partitions and only the blocks holding that customer.

## Anti-patterns

- Wrapping the partition column in a function in the filter (`WHERE FORMAT_DATE('%Y-%m', order_date) = '2026-11'`) can defeat pruning. Filter on the column directly.
- Partitioning on a column that is mostly `NULL` (everything lands in the `__NULL__` partition).
- Clustering a 50 MB table. Below roughly 1 GB the benefit is noise.
- Sharded tables (`events_20261101`, `events_20261102`, ...) instead of one partitioned table. They multiply metadata and permissions.

## Cost check you can run

```sql
SELECT
  user_email,
  job_id,
  total_bytes_billed / POW(1024, 4) AS tib_billed,
  query
FROM `region-southamerica-east1`.INFORMATION_SCHEMA.JOBS
WHERE creation_time > TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
  AND job_type = 'QUERY'
ORDER BY total_bytes_billed DESC
LIMIT 20;
```

The top of this list is where partition filters and clustering pay for themselves.
