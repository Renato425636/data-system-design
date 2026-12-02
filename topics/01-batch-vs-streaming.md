# Batch vs. streaming

The question is never "which is better". It is: **what is the freshness the consumer needs, and what does it cost to deliver it?**

## Decide with four questions

1. **What decision does the data feed, and how fast does that decision happen?** A fraud block happens in seconds; a monthly finance close happens once a month. Freshness beyond the decision speed is waste.
2. **What is the cost of being late?** If a 1-hour-late dashboard loses nothing, batch wins. If a 1-minute-late fraud signal loses money, streaming wins.
3. **How correct must the first answer be?** Streaming gives early, revisable answers. If consumers cannot handle a number that changes, batch (or streaming with a reconciliation batch) is safer.
4. **Who will run it at 3 a.m.?** Streaming jobs are long-lived services: they need on-call, autoscaling, and state management. Batch jobs fail loudly and are re-run.

## Comparison

| Dimension | Batch | Micro-batch | Streaming |
|---|---|---|---|
| Typical latency | hours | minutes | seconds |
| Correctness model | complete window, then compute | small complete windows | event time + watermarks; late data revises results |
| Failure handling | re-run the job | re-run the interval | checkpoints, replay from the log, DLQ |
| Cost driver | compute per run | scheduler overhead + compute | always-on workers + state |
| Ops burden | low | low–medium | high |
| GCP building blocks | BigQuery scheduled queries, Composer, Dataflow batch | BigQuery + Composer every N min, Datastream to BigQuery | Pub/Sub, Dataflow streaming, BigQuery Storage Write API |
| AWS building blocks | Glue, EMR, Athena, Step Functions | Glue triggers, Lambda | Kinesis, MSK, Flink |

## Streaming concepts interviewers expect

- **Event time vs. processing time.** Aggregate on when the event happened, not when it arrived.
- **Watermark.** The system's estimate that "all events up to time T have probably arrived". Windows close at the watermark.
- **Allowed lateness.** How long after the watermark a late event can still update a window. Beyond it, route to a dead-letter table and reconcile in batch.
- **Delivery semantics.** At-least-once is the default almost everywhere (Pub/Sub, Kafka). Exactly-once *effect* is achieved with idempotent writes or transactional sinks, not by the transport alone (see [idempotency](03-idempotency.md)).
- **Backpressure.** When the sink is slower than the source, the pipeline must buffer, scale out, or shed load. Know which one your design does.

## The hybrid that usually wins

Most real systems end up as **streaming for the hot path, batch for the truth**:

```text
events ──> Pub/Sub ──> Dataflow (streaming) ──> BigQuery raw_events (append, partitioned by event_date)
                                         └──> late / malformed ──> dead_letter
nightly ──> dbt (batch) ──> dedupe + late-data reconciliation ──> curated marts
```

The streaming path makes data visible in seconds; the nightly batch rebuilds the last N days from the raw log, so late and duplicate events are fixed without a complex stateful streaming job.

## Sample answer shape (5 minutes)

1. Restate the latency requirement as a number and tie it to a decision.
2. Propose the simplest design that meets it (often micro-batch).
3. Name the failure you are most worried about (duplicates, late data, schema change) and how the design absorbs it.
4. Give the cost driver and how it scales with volume.
5. Say what you would monitor: freshness lag, backlog/oldest unacked message, DLQ rate.
