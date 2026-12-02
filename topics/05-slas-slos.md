# SLAs, SLOs and SLIs for data

Data consumers do not care about DAG success rates. They care whether the numbers are **there, on time, and right**. Define reliability in those terms.

## Vocabulary

- **SLI (indicator):** a measurement. *"Minutes between the end of the business day and the moment `fct_orders` has that day's data."*
- **SLO (objective):** the target for the SLI. *"99% of days, `fct_orders` is complete by 07:00 BRT."*
- **SLA (agreement):** the promise to a consumer, usually looser than the SLO, with a consequence if missed.

Set the SLO tighter than the SLA so you are alerted before the promise breaks.

## The four data SLIs

| SLI | Question it answers | How to measure |
|---|---|---|
| **Freshness** | Is the latest data recent enough? | `now() - max(event_ts)` per table, or arrival time of the partition |
| **Completeness** | Did all the expected data arrive? | row count vs. source count or vs. a trailing average band |
| **Validity** | Does the data respect its rules? | % of rows passing tests: not null, accepted values, referential integrity |
| **Availability** | Can consumers query it? | successful reads / attempted reads on the serving layer |

## Error budget

An SLO of 99% on-time days allows about 3.6 late days a year. If the budget is spent by March, stop shipping new models and fix reliability. That turns "data is unreliable" into a number the team can manage.

## Make it actionable

- **Alert on the SLI, not on every task failure.** A failed task that is retried and still meets freshness is not a page.
- **Route alerts to the owner.** Every table has an owning team label; the alert goes there.
- **Publish the status.** A small table `data_slo_status(table, sli, target, actual, as_of)` that dashboards read, so consumers see "data delayed, ETA 08:30" instead of a wrong number.

## Example SLO definition

```yaml
table: analytics.fct_orders
owner: commerce-data
slos:
  freshness:
    sli: minutes_after_business_day_close
    objective: "<= 420"        # complete by 07:00 BRT
    target: 99%
    window: 30d
  completeness:
    sli: row_count_vs_source
    objective: ">= 0.995"
    target: 99.5%
  validity:
    sli: dbt_tests_passed_ratio
    objective: "== 1.0"
    target: 99%
```
