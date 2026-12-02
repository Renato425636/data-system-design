# Data contracts

A data contract is an explicit, versioned agreement between the team that produces a dataset and the teams that consume it. It moves breaking changes from "discovered in a broken dashboard" to "caught in the producer's pull request".

## What a contract contains

| Section | Content |
|---|---|
| Identity | dataset name, owner team, contact, version |
| Schema | columns, types, nullability, primary key, allowed values |
| Semantics | what a row means, units, time zone, business definitions |
| Quality | expectations tied to the schema (unique key, not-null, ranges) |
| SLOs | freshness and completeness targets ([SLAs](05-slas-slos.md)) |
| Sensitivity | classification per column (feeds policy tags and masking) |
| Change policy | what counts as breaking, deprecation period, how consumers are notified |

## Example

```yaml
# contracts/orders.v2.yaml
dataset: commerce.orders
version: 2.1.0
owner: commerce-data@example.com
description: One row per order, latest state.
primary_key: [order_id]
schema:
  - name: order_id
    type: STRING
    required: true
  - name: customer_id
    type: STRING
    required: true
    sensitivity: pseudonymous
  - name: total_brl
    type: NUMERIC
    required: true
    checks: [{ min: 0 }]
  - name: status
    type: STRING
    checks: [{ accepted_values: [created, paid, shipped, cancelled] }]
  - name: updated_at
    type: TIMESTAMP
    required: true
slo:
  freshness_minutes: 60
change_policy:
  breaking: [remove_column, rename_column, narrow_type, change_primary_key]
  deprecation_days: 30
```

## Breaking vs. non-breaking

| Change | Breaking? |
|---|---|
| Add an optional column | No (minor version) |
| Add a value to an enum | Usually no, but consumers with strict `CASE` logic may break; announce it |
| Rename or remove a column | Yes (major version) |
| Change `INT64` to `STRING` | Yes |
| Change the meaning of a column without changing its name | Yes, and the most dangerous, because nothing fails |

## Enforcement

1. **In the producer's CI:** diff the contract against the previous version; fail the build on a breaking change without a major version bump.
2. **At write time:** validate each batch or event against the schema; route violations to a quarantine table instead of the consumer table.
3. **At read time:** dbt tests on the consumer side assert the expectations they rely on.

A contract that is not enforced in CI is documentation, and documentation drifts.

## Where it connects

- Sensitivity in the contract drives column policy tags (see [gcp-data-governance-terraform](https://github.com/Renato425636/gcp-data-governance-terraform)).
- Freshness in the contract becomes the SLO the platform monitors.
- The contract is the metadata an AI agent reads to find the right table and respect its permissions (see [agentic-data-catalog](https://github.com/Renato425636/agentic-data-catalog)).
