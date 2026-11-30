# Day 1 · Lab 01 · Raw deliveries and Bronze

Execution notes prepared from an assistant-run validation of the course notebook. Review these against your own observations for submission.

## Identity

- Course revision: `e5d3d6977e9ae159b2df23e6d41625fd1029131f`
- Runtime: local Linux, Python 3.12, Java 17, Spark 3.5.8, Delta 3.3.3.
- Fixture: `MASAR_SMALL_V1`. The notebook setup validated the fixed dataset.

## What ran

The setup, source inspection, business-key check, and Delta delivery/replay cells ran. The trips, drivers, and GPS feeds were written to Bronze.

## Evidence and interpretation

[`bronze.json`](../results/day01/day01_bronze_2doo1wce/reports/bronze.json) reports counts of `{"drivers": 6, "gps_events": 216, "trips": 144}`. Each trips row is a delivery receipt. `trip_id` identifies the business trip. A driver or date can occur on many trips. Original city spelling and source timestamps are retained.

## Rerun and recovery

Both deliveries are retained. The duplicate payload increases the receipt count while leaving the unique trip count at 72. The handoff preserves Delta files and transaction logs.

## Decision and next step

Append raw deliveries and retain provenance for replay and investigation. Apply typing and business-key deduplication in Silver.
