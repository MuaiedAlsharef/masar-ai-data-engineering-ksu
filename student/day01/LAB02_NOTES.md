# Day 1 · Lab 02 · Cost model and storage reads

Execution notes prepared from an assistant-run validation of the course notebook. Review these against your own observations for submission.

## Identity

- Course revision: `e5d3d6977e9ae159b2df23e6d41625fd1029131f`
- Runtime: local Linux, Python 3.12, Java 17, Spark 3.5.8, Delta 3.3.3.
- Fixture: `MASAR_SMALL_V1`. The notebook setup validated the fixed dataset.

## What ran

Ran the assumption-based cost model and the Spark CSV versus Delta version 0 scan over the same 72 logical rows.

## Evidence and interpretation

The scan validated every original column value and reconciled the aggregate: `{"fare_total": "1794.60", "nonnull_fares": 72, "rows": 72}`. The separate cost model records `{"always_on_compute": "1440.00", "always_on_hours": "720", "always_on_total": "1460.00", "break_even_work_hours_per_day": "23.25", "difference": "1275.0000", "reduction_fraction": "0.8732876712328767123287671233", "scheduled_compute": "135.0000", "scheduled_hours": "67.50", "scheduled_total": "185.0000", "storage_each": "20.00", "unit": "TU (hypothetical teaching units; not currency)"}`.

## Rerun and recovery

The measured query ran four times per format after warm-up. Business aggregates matched across formats. Timings can differ by run.

## Decision and next step

Use the cost model for scenario comparison and the scan for equivalent-input measurement. A small local scan cannot establish production throughput or a cloud bill.
