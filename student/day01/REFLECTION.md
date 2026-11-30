# Day 1 reflection

## Question

Bronze contains 144 trip receipt rows, but only 72 unique trip IDs. How many business trips do you have, and why should the raw receipt history be retained?

## My first answer

Draft for review: There are 72 business trips. Each trip_id identifies one trip. Bronze preserves both deliveries so we can trace where a row came from, investigate repeats, and replay transformations if needed.

## Evidence from my run

Lab 01 observed 144 trip receipts and 72 distinct trip IDs in the Bronze report.

## What I corrected after discussion

[Add a correction if needed, keeping your first answer.]
