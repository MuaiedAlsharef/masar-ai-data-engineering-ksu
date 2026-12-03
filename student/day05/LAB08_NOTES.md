# Lab 08 · BI and historical features

The fact table contains one row per trip. Aggregating GPS events by trip before the join kept each fare in the total once. Across 75 trips the fact table reconciled to SAR 1,880.60 and 217 recorded GPS events.

Each of the three feature rows summarizes a city's eligible history at a cutoff. The completed_trips_24h feature uses prior completions. The following hour's outcome was unavailable at prediction time. Using it as an input would leak future information. Its target remains NULL with status UNOBSERVED. Setting it to zero would incorrectly assert that no trips occurred.

[Serving checks](../results/day05/day01_bronze_2doo1wce/reports/day05_serving_latest.json)
