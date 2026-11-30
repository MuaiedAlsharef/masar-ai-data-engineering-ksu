# Day 2 reflection

## Question

Silver contains 75 trips after three late arrivals. If you deliver the same late file again, should Silver contain 78 trips? Explain the key used by your pipeline.

## Answer

Silver stays at 75 trips. The first late delivery added three new trip IDs to the original 72. When the same file arrived again, all three IDs already existed, so the merge on `trip_id` matched the existing trips.

## Evidence

The dbt phase counts were 72, 72, 75 and 75. Total fares stayed at SAR 1,875.60 across the late delivery and its replay.
