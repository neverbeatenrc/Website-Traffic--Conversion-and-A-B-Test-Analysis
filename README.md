# Digital Marketing Performance Analysis

## Problem
Find practical opportunities to improve e-commerce traffic quality, conversion, and ad efficiency.

## Data
Three CSVs are in `data/`: `online_shoppers_intention.csv` (12,330 website sessions), `marketing_AB.csv` (588,101 users in ad or PSA groups), and `KAG_conversion_data.csv` (1,143 Facebook-style ad records).

## Method
Audit data quality; compare session conversion and engagement by segment; estimate experiment lift with a two-proportion z-test and confidence interval; and calculate campaign CTR and spend per approved conversion. The funnel view is a proxy because ordered session events are unavailable.

## Findings
- New visitors converted at **24.91%**, compared with **13.93%** for returning visitors.
- Traffic type **8** had the highest conversion rate among types with at least 100 sessions: **27.70%** across **343** sessions.
- The ad group converted at **2.55%** vs **1.79%** for PSA: **+0.77 percentage points** (95% CI **0.59 to 0.94**, p < **0.001**).
- Campaign **916** had the lowest cost per approved conversion (**6.24** spend units), based on **24** approved conversions from **54** ad records.

## Recommendations
Test quality-focused investment in traffic type 8 and campaign 916 before scaling; review traffic type 13's landing experience; and verify the ad-test assignment and economics before expanding the ad treatment. See [recommendations](reports/recommendations.md) and the project narrative in [data_storytelling.md](reports/data_storytelling.md). Results use e-commerce data and may not transfer directly to other businesses.

## How to run
Install `requirements.txt`, open `notebooks/analysis.ipynb`, and run all cells from the project root or `notebooks/`. The notebook reads the three CSVs from `data/`.
