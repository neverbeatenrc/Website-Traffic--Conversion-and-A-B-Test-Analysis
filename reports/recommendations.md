# Digital Marketing Recommendations

## What the data suggests

The website file contains **12,330** sessions. Overall, **1,908** converted (**15.47%**). Session records have no missing values but include **125 exact duplicate rows**; without a session ID, it is not possible to determine whether these are accidental duplicates. The experiment file contains **588,101** unique users; its groups are highly imbalanced (**564,577 ad**, **23,524 PSA**). The campaign file contains **1,143** ad records. Campaign spend units/currency are unspecified.

| Finding | Action |
|---|---|
| Traffic type **8** converted at **27.70%** (**95/343 sessions**), the highest rate among traffic types with at least 100 sessions. Traffic type **13** converted at **5.83%** (**43/738**) and had a **7.03%** average exit rate. | Validate that traffic type 8 remains efficient when measured against acquisition cost and conversion value, then run a controlled budget test. Audit traffic type 13's targeting, message match, and landing page; do not assume the traffic-code IDs name specific channels. |
| New visitors converted at **24.91%** (**422/1,694**) versus **13.93%** (**1,470/10,551**) for returning visitors. Purchasing sessions had lower average bounce (**0.51% vs 2.53%**) and exit (**1.96% vs 4.74%**) rates, and higher average page value (**27.26 vs 1.98**). | Test a clearer product discovery and purchase path for returning visitors. Use consented, first-party audience data and a randomized holdout before deploying retargeting; the session dataset itself does not identify individuals or prove retargeting eligibility. |
| The ad group converted at **2.55%** (**14,423/564,577**) versus **1.79%** (**420/23,524**) for PSA. The absolute lift was **0.77 percentage points** (95% Newcombe CI **0.59 to 0.94**; z = **7.37**, p = **1.7 × 10⁻¹³**). | The observed difference is statistically significant. Before scaling, verify random assignment, the PSA comparison's intended meaning, and incremental cost/revenue. Report both absolute lift and business impact; a small p-value is not a profitability measure. |
| Monday had the highest observed day conversion rate (**3.28%**, **2,857/87,073**); hour 16 had the highest observed hourly rate (**3.08%**, **1,156/37,567**). | Treat these as timing hypotheses only. Test matched schedule windows with a controlled holdout before changing delivery; the recorded most-advertised time is observational and its time zone is unspecified. |
| Campaign **916** had the lowest spend per approved conversion (**6.24** units) but only **24** approved conversions from **54** records. Campaign **1178** produced **872** approved conversions but had the highest cost (**63.83** units). | Validate campaign 916 in a larger controlled spend test before scaling. Review 1178's audience, creative, and post-click journey; shift budget gradually only after comparing approved-conversion value and cost. |

### Next tests

1. A/B test a returning-visitor landing-page or product-discovery change, using conversion as the primary outcome and a pre-set sample size.
2. Run a controlled traffic-type 8 budget test and separately investigate traffic type 13's high exit/low conversion pattern.
3. If the advertising experiment's assignment checks out, test creative or audience variants within the ad treatment and evaluate incremental cost per conversion.
4. Instrument ordered product, cart, and checkout events to measure actual funnel-step abandonment. The supplied session data supports only a segment-level funnel proxy, not a literal step-by-step journey.

Day/hour conversion patterns are exploratory associations with each user's most-advertised time, not evidence that scheduling caused conversions. These are e-commerce datasets; results may not transfer directly to other businesses.
