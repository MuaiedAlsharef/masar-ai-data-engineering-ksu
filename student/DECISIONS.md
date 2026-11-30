# Architecture decisions

1. Preserve each source delivery in append-only Bronze Delta. This keeps delivery provenance, supports investigation and allows replay. Retaining duplicate receipts increases storage, so restrict access and set a retention period before using real data.
2. Use `trip_id` as the Silver business key. A driver or date can occur more than once. Use source revision and deterministic ordering to choose a record, and reject conflicting values for the same source revision.
3. Use scheduled compute as the baseline for the low-utilization teaching scenario. Revisit the choice for continuous workloads or a requirement for low-latency processing.
