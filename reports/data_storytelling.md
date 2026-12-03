# From Traffic to Conversion: A Digital Marketing Story

## The question

This project asks a practical marketing question: **where does the available data suggest the team should focus its next tests and budget?** Three datasets provide different views of the problem: 12,330 e-commerce website sessions, 588,101 users in an ad-versus-PSA comparison, and 1,143 Facebook-style ad records. They are analyzed separately because they do not contain a shared user or campaign key that would support joining individual records across datasets.

## Start with the data

The session dataset has 18 fields, including page-category counts, bounce and exit rates, page values, traffic type, visitor type, month, and purchase outcome (`Revenue`). The experiment file has 7 fields, including a user ID, group, conversion outcome, and the day/hour each user saw the most ads. The campaign file records impressions, clicks, spend, and both total and approved conversions.

There are no missing cells in these files. The session data has **125 exact duplicate rows** and no session identifier with which to determine whether they are repeated observations or accidental duplicates, so the main analysis keeps them and flags the issue. The experiment data has one row per user ID. Its ad group is much larger than its PSA comparison group (**564,577 vs 23,524 users**). Campaign spend is recorded without an identified currency or unit.

## The session story: intent and friction

Across all sessions, **1,908 of 12,330** resulted in a purchase, an overall conversion rate of **15.47%**. The highest conversion rate is not automatically the best place to invest; sample size and acquisition economics matter.

Among traffic types with at least 100 sessions, traffic type **8** performed best by conversion rate: **27.70%** (**95 purchases from 343 sessions**). Traffic type **13** was a concern: **5.83%** conversion (**43/738**) alongside a **7.03%** average exit rate. The numeric traffic IDs are not mapped to channel names in this file, so these results identify segments to investigate—not named channels to buy.

New visitors converted at **24.91%** (**422/1,694**), versus **13.93%** (**1,470/10,551**) for returning visitors. At the same time, purchasing sessions had substantially lower average bounce (**0.51% vs 2.53%**) and exit (**1.96% vs 4.74%**) rates, plus higher average page value (**27.26 vs 1.98**). These patterns are consistent with more purposeful shopping journeys among converters, but they do not prove that lowering bounce or changing page value will cause purchases.

There is a seasonal signal in the records: November had **760 purchases from 2,998 sessions (25.35%)**, the highest monthly rate. February's observed rate was **1.63% (3/184)**, based on a much smaller denominator. The file does not establish that month itself caused the difference; product mix, promotions, and other conditions may vary.

## The experiment story: a measurable ad lift

The `marketing_AB.csv` groups show a higher observed conversion rate for users in the ad group: **2.55% (14,423/564,577)** compared with **1.79% (420/23,524)** for PSA. This is an absolute difference of **0.77 percentage points**, or a relative lift of **43.09%** over the PSA rate.

A two-sided two-proportion z-test gives **z = 7.37** and **p = 1.7 × 10⁻¹³**. A 95% Newcombe confidence interval for the absolute difference is **0.59 to 0.94 percentage points**. Under the test's assumptions, the result is statistically significant. It does not by itself prove profitability or causality: assignment should be verified, the PSA group is far smaller, and the value/cost of each conversion is not in this file.

The recorded most-advertised day/hour also varies with observed conversion. Monday's rate was **3.28% (2,857/87,073)**, while Saturday's was **2.11% (1,719/81,660)**. Hour 16 had the highest observed hourly rate (**3.08%, 1,156/37,567**). These are exploratory timing associations; do not shift schedules on this evidence alone, especially because the time zone is unspecified and exposure timing is not randomized here.

## Campaign efficiency: volume and quality differ

Campaign 916 had the lowest spend per approved conversion (**6.24** spend units), but this estimate comes from just **24 approved conversions** across **54 ad records**. Campaign 936 had the highest CTR (**0.0244%**) and generated **183 approved conversions** at **15.81** spend units each. Campaign 1178 generated the most approved conversions (**872**) but had the highest cost per approved conversion (**63.83** spend units).

This is the portfolio trade-off: the campaign producing the most conversions is not the most efficient, and the cheapest observed campaign has the smallest evidence base. The data does not specify the currency, conversion value, or randomized campaign assignment. Treat these numbers as screening signals, not proof that budget should immediately move.

## Recommendations: turn signals into experiments

1. **Validate traffic type 8.** Confirm its real channel/source and acquisition cost, then test a controlled budget increase while monitoring conversion value—not just conversion rate.
2. **Investigate traffic type 13.** Check targeting, ad-to-landing-page message match, mobile usability, and page speed. Test one change at a time and measure conversion and exit rate.
3. **Improve the returning-visitor journey.** Test faster product discovery, relevant recommendations, or a clearer path back to cart. If retargeting is considered, use consented first-party audiences and a holdout; this session file has no user IDs and cannot identify eligible people.
4. **Build on the ad-test result carefully.** Verify random assignment and PSA as the intended counterfactual, then evaluate incremental conversions, cost, and business value before expanding. Follow with creative or audience tests.
5. **Validate campaign efficiency before reallocation.** Re-test campaign 916 at a larger but controlled spend. Diagnose campaign 1178's audience, creative, and post-click path; compare approved-conversion value against cost.
6. **Instrument the actual funnel.** Capture ordered product-view, add-to-cart, checkout, and purchase events. The current session dataset only supports a proxy based on page-category presence and segment-level exit metrics, not a literal sequence of drop-off steps.

## What this analysis cannot claim

These are e-commerce datasets, and results may not transfer directly to other businesses. The files are not joined at user level, traffic-type codes have no channel-name mapping, campaign spend units are unspecified, and the session duplicates cannot be resolved without a unique session key. Except for the ad-versus-PSA test (subject to valid randomization), reported group differences are descriptive, not causal. Next steps should prioritize clean event definitions, experiment validity, conversion value, and measured incremental return.
