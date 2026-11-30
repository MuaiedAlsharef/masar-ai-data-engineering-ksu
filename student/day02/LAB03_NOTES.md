# Day 2 · Lab 03 · ELT, trusted Silver and dbt

Execution notes prepared from an assistant-run validation of the course notebook. Review these against your own observations for submission.

## Identity

- Course revision: `e5d3d6977e9ae159b2df23e6d41625fd1029131f`
- Runtime: local Linux, Python 3.12, Java 17, Spark 3.5.8, Delta 3.3.3.
- Fixture: `MASAR_SMALL_V1`. The notebook setup validated the fixed dataset.

## What ran

Ran staging, the incremental Silver merges and the native dbt models/tests in base, rerun, late and late-replay phases.

## Evidence and interpretation

Staging retained the 144 Bronze trip receipts while parsing and standardizing source fields and checking driver relationships. The final fare total is SAR 1,875.60 for 75 trips. The dbt report [`dbt_attempt.json`](../results/day02/dbt_validation_m0oiu9nz/reports/dbt_attempt.json) records counts of [72, 72, 75, 75] across the four phases.

## Rerun and recovery

The late batch added three business trips. Replaying the same late input increased receipt history, while the Silver business count and fare total stayed unchanged.

## Decision and next step

Use one trusted row per trip_id. Validate driver relationships and reject conflicting revisions before choosing a row. Report Silver measures at trip grain.
