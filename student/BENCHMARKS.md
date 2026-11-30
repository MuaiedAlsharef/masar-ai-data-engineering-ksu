# Benchmark evidence

The local Spark scan used 72 rows from the base CSV and the initial Delta snapshot (version 0). It checked source-column equivalence and ran the same collected row-count and fare-sum aggregate after warm-up, with four repetitions and no explicit DataFrame cache.

## Observed measurements

```json
{
  "csv": {
    "max_s": 0.07226937600000838,
    "median_s": 0.06794183799996745,
    "min_s": 0.0662643289999778,
    "samples_s": [
      0.07226937600000838,
      0.0663098989999753,
      0.06957377699995959,
      0.0662643289999778
    ]
  },
  "delta_v0": {
    "max_s": 0.4390692830000944,
    "median_s": 0.41384949000001825,
    "min_s": 0.4019974830000592,
    "samples_s": [
      0.40849432300001354,
      0.4019974830000592,
      0.41920465700002296,
      0.4390692830000944
    ]
  }
}
```

Equal aggregate: `{"fare_total": "1794.60", "nonnull_fares": 72, "rows": 72}`.

The scheduled and always-on cost figures in the separate cost-model report are hypothetical teaching units. The elapsed times measure this fixture on one local runtime.
