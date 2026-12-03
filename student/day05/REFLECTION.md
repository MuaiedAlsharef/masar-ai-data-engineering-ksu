# Day 5 reflection

## Question

Your BI fact table has 75 rows, while the AI feature table has three. Does this show that 72 trips were lost? Explain what a row represents in each table.

## My first answer

All 75 trips are present in the BI fact table. Each feature row summarizes eligible history for one city at a decision cutoff and prediction horizon. The three feature rows therefore answer a different question from the trip count.

## Evidence from my run

The serving run counted 75 trip rows and three feature rows. All three future labels were NULL with status UNOBSERVED.

## What I corrected after discussion

[Add a correction if needed, keeping your first answer.]
