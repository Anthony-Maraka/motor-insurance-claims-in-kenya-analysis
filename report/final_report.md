# Motor Insurance Claims and Profitability: Final Report

AReL Data Science & ML Programme, Python Portfolio Project

*All the data in this project is synthetic. I generated it myself with Python (see the notebook). SafeRoad Insurance is a made-up company, so these findings are not real company performance.*

## 1. Summary
SafeRoad Insurance pays out about 63% of its premium as claims. On its own, that number looks healthy. But when I split customers into groups, some of them cost much more in claims than they pay in premium. Motorcycles, matatus, drivers under 25 and the Mombasa portfolio are the main problem areas. I recommend raising prices for those groups and speeding up and tightening the handling of expensive claims.

## 2. The problem
Management doesn't know which customers make money and which lose it, so prices aren't matched to risk. I measure this with the loss ratio: claims paid divided by premium. Above 100% means the insurer paid out more than it collected, before any other costs.

I set out to:
1. Find the overall loss ratio.
2. Find the groups with the worst loss ratios.
3. Understand the claims: types, sizes, timing and settlement speed.
4. Suggest practical changes.

## 3. Data and method
I created three linked tables: customers (3,000), policies (3,600) and claims (about 640). I added common data problems on purpose: missing values, inconsistent labels, mixed date formats, duplicates, claims above the sum insured and claims dated before the policy started.

In the notebook I then:
1. Looked at the structure of the data, its missing values and its duplicates.
2. Cleaned it by removing duplicates, tidying labels and dates, filling missing numbers with medians and fixing impossible claims.
3. Calculated loss ratios for each group and looked at claim types, trends and settlement times.
4. Made six charts and wrote down what each one shows.

## 4. What I found
| Group | Loss ratio | Comment |
|---|---|---|
| Whole portfolio | about 63% | Looks fine, but hides big gaps |
| Motorcycles | about 142% | Claims paid are about 1.4 times the premium |
| Matatus | about 84% | Close to break-even before expenses |
| Drivers under 25 | about 94% | Much worse than other ages |
| Mombasa | about 91% | Worst county; Kisumu is best at about 36% |
| Online sales | about 48% | Most profitable channel |

Other points:
- Accidents are the most common claim. Theft and fire claims are rare but very large (average above KES 630,000). Windscreen claims are common but small.
- Theft claims take about 45 days to settle, about twice as long as other types.
- About 80% of claims are paid and about 12% are rejected.
- Claims fall during 2025. This comes from how I built the data (policies last 12 months and aren't renewed), so it doesn't mean driving got safer.

## 5. Recommendations
1. Reprice motorcycles and matatus, with higher premiums or higher excesses, so they stop losing money.
2. Raise the extra charge for young drivers, which is only 15% in this data. A no-claims discount or telematics could reward safe driving.
3. Review the Mombasa portfolio: pricing, repair costs and fraud checks.
4. Give theft claims a dedicated team and always check the police report.
5. Grow online sales, which bring in the most profitable customers.

## 6. Limitations
- The data is synthetic. I built the patterns in, so real data would be messier.
- The loss ratio leaves out expenses, commission, reinsurance and investment income.
- Pending claims aren't counted as payouts, so losses are slightly understated.
- Small groups, such as individual counties, give less certain results.
- Filling gaps with medians is a simple choice that could be tested against other methods.

## 7. Conclusion
A healthy overall number can hide groups that lose money. Looking at profitability group by group lets an insurer raise prices and tighten controls where it matters, instead of raising prices for everyone.

The charts are in the `figures` folder.
