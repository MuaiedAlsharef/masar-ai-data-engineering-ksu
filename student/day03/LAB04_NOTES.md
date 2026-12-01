# Lab 04 · Delta fare corrections

Revision 2 changed the fare for `SYN_T0001` from SAR 18 to SAR 23. The total rose by SAR 5 to SAR 1,880.60 across 75 trips. Replaying the correction or sending an older revision left the result unchanged. Reading the earlier Delta version returned the original fare.

The transaction checks also rejected a conflicting revision and an invalid batch. The maintenance exercise used isolated table copies to test schema changes, compaction and recovery. VACUUM ran in dry-run mode.

[Transaction checks](../results/day03/day01_bronze_2doo1wce/reports/day03_transactions.json) · [Maintenance checks](../results/day03/day01_bronze_2doo1wce/reports/day03_maintenance_latest.json)
