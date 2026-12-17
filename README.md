# Motor Insurance Claims and Profitability Analysis

My Python portfolio project for the AReL Data Science & ML Programme.

**Please note:** all the data here is synthetic. I generated it myself inside the notebook. The insurer in this project (SafeRoad Insurance) is made up, so the results don't describe any real company.

## What this project is about
Insurers pay out a lot in claims, but not every type of customer is equally profitable. I wanted to find out which groups cost an insurer more in claims than they pay in premium. I used the loss ratio (claims paid divided by premium) to compare vehicle types, driver ages, counties, cover types and sales channels.

## What I found
- Overall, claims paid are about 63% of premium. That looks healthy, but it hides big differences.
- Motorcycles (about 142%) and matatus (about 84%) are the weakest vehicle types.
- Drivers under 25 (about 94%) and customers in Mombasa (about 91%) have the highest loss ratios in their groups.
- Theft and fire claims are rare but expensive, and theft claims take about twice as long to settle.
- Online sales are the most profitable channel (about 48%).

## What's in this repository
```
README.md
datasets/
    customers.csv
    policies.csv
    claims.csv
notebooks/
    insurance_claims_analysis.ipynb
report/
    project_proposal.md
    final_report.md
    figures/   (6 charts)
```

- **notebooks/insurance_claims_analysis.ipynb** has everything: the business problem, how I created the data, cleaning, analysis, charts and recommendations.
- **datasets/** has the three tables the notebook creates and then analyses.
- **report/** has my proposal, my final report and the charts.

## How to run it
You'll need Python with `pandas`, `numpy`, `matplotlib`, `seaborn` and `jupyter` installed. Then:

1. Download the repository and open `notebooks/insurance_claims_analysis.ipynb` in Jupyter or VS Code.
2. Choose "Run All". The notebook creates the datasets (the random seed is fixed, so you'll get the same data every time), then cleans and analyses it.

## About the data
The notebook creates three linked tables: customers (about 3,000), policies (3,600) and claims (about 640). I set some rules so the data behaves like real life, for example motorcycles and matatus have more accidents, and drivers under 25 claim more often but only pay a small extra premium.

I also added some mistakes on purpose so there was something to clean: missing values, messy labels like "M" and "male", two different date formats, duplicate rows, claims bigger than the sum insured, and claims dated before the policy started.

I checked the data after generating it. Every claim links to a real policy, the cleaned amounts never go above the sum insured, and the segment results match the rules I set.

The prompt I used to get help designing it:
> "Help me design a simple synthetic motor insurance dataset for Kenya with customers, policies and claims tables, where claim frequency depends on vehicle type, driver age and county, and include realistic data quality issues."

## Limitations
The data is synthetic, the loss ratio leaves out expenses and commission, and some segments (like individual counties) are small.
