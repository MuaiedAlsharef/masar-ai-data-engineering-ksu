# Day 1 reflection

## Question

Bronze contains 144 trip receipt rows, but only 72 unique trip IDs. How many business trips do you have, and why should the raw receipt history be retained?

## Answer

The 144 Bronze rows represent 72 business trips. The source file was delivered twice, so each trip ID appears twice. Keeping both deliveries lets us trace when the same records arrived and rebuild Silver from the original data.

## Evidence

The Bronze report counted 144 receipts and 72 distinct trip IDs.
