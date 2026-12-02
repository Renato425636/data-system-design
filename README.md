# data-system-design

Notes on designing data systems, written the way I reason about them at work and in design reviews: start from the requirement as a number, pick the simplest design that meets it, then say how it fails and how you would know.

## Topics

| # | Topic | Core question |
|---|---|---|
| 01 | [Batch vs. streaming](topics/01-batch-vs-streaming.md) | What freshness does the decision need, and what does it cost? |
| 02 | [Partitioning and clustering in BigQuery](topics/02-bigquery-partitioning-clustering.md) | How do you make queries scan less? |
| 03 | [Idempotency](topics/03-idempotency.md) | What happens if this step runs twice? |
| 04 | [Backfill](topics/04-backfill.md) | How do you recompute history without breaking today? |
| 05 | [SLAs, SLOs and SLIs](topics/05-slas-slos.md) | How do you define "the data is reliable" as a number? |
| 06 | [Data contracts](topics/06-data-contracts.md) | How do breaking changes get caught before consumers see them? |

## Case study

- [Near-real-time order analytics on GCP](case-studies/near-real-time-orders.md): a full design that uses all six topics, from requirements to cost drivers.

## Architecture decision records

- [ADR template](adr/0000-template.md): context, decision, alternatives considered, consequences, and impact measured after rollout.

## Related repositories

- [gcp-data-governance-terraform](https://github.com/Renato425636/gcp-data-governance-terraform): column-level security, per-domain encryption and DLP scanning as Terraform modules.

## About

I am a data engineer working on data platforms on GCP and AWS: ingestion, governance and security, and data infrastructure for AI agents. These notes are general and contain no employer information.
