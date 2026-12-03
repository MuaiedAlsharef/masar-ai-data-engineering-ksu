# Governance for the training dataset

The course dataset steward maintains the synthetic transport fixture in `data/masar-small-v1`. Its purpose is classroom testing. Raw deliveries preserve source identifiers, timestamps and coordinates. Spark keeps the Kafka receipts, deduplicates events by event ID and validates trip candidates before promotion.

Restrict raw GPS and rejected records to the engineering and quality reviewers. BI consumers should receive approved aggregates. These are proposed access boundaries for the exercise.

Keep the recovery archive during the course and assessment period. At the end, remove temporary broker storage, checkpoints, local tables and recovery copies under the course retention policy. Published copies require separate review. The lab tests rejection and revalidation, not automated retention or access enforcement.

[Quality evidence](day04/LAB06_NOTES.md)
