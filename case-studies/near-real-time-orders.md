# Case study: near-real-time order analytics on GCP

A worked answer to a common interview prompt, using every topic in this repo. Numbers are illustrative assumptions, stated up front.

## Prompt

> An e-commerce company wants order metrics (GMV, orders, cancellations by state and channel) available to operations within 5 minutes, and the finance team needs the same metrics to be exactly right at the daily close.

## 1. Requirements as numbers

| | Operations | Finance |
|---|---|---|
| Freshness | ≤ 5 min | complete by 07:00 next day |
| Correctness | approximately right, may revise | exact, reconciled with the source |
| Volume (assumed) | 2M orders/day, peaks of 300 events/s | same |
| Retention | 13 months online | 5 years |

Two consumers with different freshness and correctness needs: that already points to a hybrid design ([batch vs. streaming](../topics/01-batch-vs-streaming.md)).

## 2. Design

```mermaid
flowchart LR
  OMS[Order service] -- CDC / events --> PS[Pub/Sub topic: orders]
  PS --> DF[Dataflow streaming]
  DF -->|valid| RAW[(raw.order_events<br/>partition: event_date<br/>cluster: order_id)]
  DF -->|invalid / late beyond 1h| DLQ[(raw.order_events_dlq)]
  RAW --> RT[[view: ops_order_metrics_5min]]
  RAW --> DBT[dbt nightly + hourly incremental]
  DBT --> CUR[(curated.fct_orders<br/>partition: order_date<br/>cluster: customer_id, status)]
  CUR --> FIN[Finance marts]
  RT --> OPS[Ops dashboard]
```

- **Hot path (operations).** Dataflow reads Pub/Sub and writes each event to `raw.order_events` through the Storage Write API. A view aggregates the last 24 hours by 5-minute window. Freshness is the end-to-end lag, typically well under a minute.
- **Truth path (finance).** dbt builds `fct_orders` from the raw log: deduplicate by `event_id`, keep the latest state per `order_id`, apply business rules. An hourly incremental run keeps it close to current; the nightly run rebuilds the trailing 3 days to absorb late events.

## 3. Correctness

- **Duplicates.** Pub/Sub is at-least-once. Every event carries `event_id`; curated models dedupe with `QUALIFY ROW_NUMBER() ... = 1` ([idempotency](../topics/03-idempotency.md)). The ops view tolerates rare duplicates because operations accept approximate numbers.
- **Late events.** Windows use event time. Events later than 1 hour after the watermark go to the DLQ table; the nightly trailing-3-day rebuild picks them up from raw anyway, so finance is never affected.
- **Reconciliation.** A daily check compares `count(distinct order_id)` and `sum(total_brl)` against the order service's daily report; a mismatch above 0.1% blocks the finance mart and pages the owner.

## 4. Storage layout

- `raw.order_events`: partitioned by `event_date`, clustered by `order_id`, 13-month partition expiration, `require_partition_filter` on.
- `curated.fct_orders`: partitioned by `order_date`, clustered by `customer_id, status` because most queries filter by period and slice by customer or status ([partitioning](../topics/02-bigquery-partitioning-clustering.md)).

## 5. Contract and SLOs

- The order service publishes against a contract (`orders.v2`): breaking changes fail its CI ([data contracts](../topics/06-data-contracts.md)).
- SLOs: ops freshness ≤ 5 min for 99.5% of 5-minute intervals; finance completeness by 07:00 on 99% of days ([SLOs](../topics/05-slas-slos.md)).
- Monitored: Pub/Sub oldest unacked message age, Dataflow system lag, DLQ rows per hour, dbt test pass ratio.

## 6. Backfill

A pricing bug in March? Fix the dbt model, run it for `2026-03-01..2026-03-31` into a shadow table, diff against production, swap, notify finance ([backfill](../topics/04-backfill.md)). Possible only because the raw log is immutable and kept for 13 months.

## 7. Cost drivers (what grows with volume)

- Dataflow streaming workers: always on; autoscaling bounded by `maxNumWorkers`.
- BigQuery storage: raw events are the largest table; partition expiration caps it.
- BigQuery queries: the ops view scans only today's partition; finance marts read curated tables, not raw.

## 8. What I would cut first under a smaller budget

Replace the streaming path with a 5-minute micro-batch (Pub/Sub → BigQuery subscription, then a scheduled query). It meets the 5-minute requirement with no long-running service to operate.
