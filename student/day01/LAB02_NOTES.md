# Day 1 · Lab 02 · Cost model and storage reads

The CSV and version 0 of the Delta table both contained the original 72 trips. Comparing those two inputs kept the replayed delivery out of the benchmark. Both scans returned SAR 1,794.60 in total fares.

After one warm-up per format, Spark ran the same query four times. The median was about 0.068 seconds for CSV and 0.414 seconds for Delta on this small local dataset.

The separate cost exercise estimated 185 teaching units for scheduled compute and 1,460 for always-on compute. Those figures depend on the hours and rates assumed in the model.

[Scan results](../results/day01/day01_bronze_2doo1wce/reports/benchmark.json) · [Cost assumptions](../results/day01/day01_bronze_2doo1wce/reports/cost_model_result.json)

[Dataset, runtime and execution details](../PROJECT_README.md)
