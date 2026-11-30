# Day 1 · Lab 01 · Raw deliveries and Bronze

Bronze kept both copies of the trip file. That gives 144 receipts for 72 distinct trip IDs. A driver can make several trips on the same date, so `trip_id` is the right key for counting trips. The other feeds contained 6 drivers and 216 GPS events.

Keeping the original city labels and timestamps makes it possible to check a Silver row against its source. The Day 1 handoff also keeps the Delta transaction logs needed to restore the tables.

[Bronze report](../results/day01/day01_bronze_2doo1wce/reports/bronze.json)

[Dataset, runtime and execution details](../PROJECT_README.md)
