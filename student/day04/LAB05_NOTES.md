# Lab 05 · Kafka and checkpoints

The initial 216 messages produced 216 distinct events. Restarting the query with the same checkpoint kept both counts at 216. Two replayed messages raised the receipt count to 218, while the distinct event count stayed at 216. The late message carried a new event ID, bringing the final counts to 219 receipts and 217 events.

Kafka topic, partition and offset identify each receipt. The event ID identifies the underlying event when a producer sends it more than once.

[Streaming report](../results/day04/day01_bronze_2doo1wce/reports/day04_stream_latest.json)
