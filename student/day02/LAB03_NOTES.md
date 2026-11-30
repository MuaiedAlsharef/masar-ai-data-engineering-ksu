# Day 2 · Lab 03 · ELT, trusted Silver and dbt

Staging kept all 144 trip receipts while cleaning the fields and checking that each trip had a matching driver. Silver used `trip_id` to keep one row per trip.

The first dbt run produced 72 trips. Running it again gave 72. The late file added three new IDs, bringing the count to 75 and total fares to SAR 1,875.60. When the same file arrived again, both the count and the total stayed the same. That last check matters because a duplicate fare would inflate revenue even if the report looked plausible.

[dbt phase results](../results/day02/dbt_validation_m0oiu9nz/reports/dbt_attempt.json)

[Dataset, runtime and execution details](../PROJECT_README.md)
