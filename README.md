# Customer Churn Analysis Dashboard (Power BI)

An interactive Power BI dashboard that profiles 10,000 bank customers and shows where churn is concentrated. The project has a **descriptive** stage (Power BI dashboard) and a **diagnostic** stage (Python notebook); a predictive stage is in progress (see [Next steps](#next-steps)).

![Customer Churn Analysis dashboard](images/dashboard.png)

## Business question
The bank's churn rate is above its 15% target. **Which customer segments are leaving, and where should we look first?**

## Data
- Source: [Predicting Churn for Bank Customers](https://www.kaggle.com/adammaus/predicting-churn-for-bank-customers) (Kaggle), a public dataset of 10,000 customers of a European bank in France, Germany and Spain; column names were cleaned and the row-number and surname columns dropped for this project
- Fields include age, gender, country, credit score, account balance, number of products, credit card ownership, active membership and whether the customer churned

## What I built
| Step | Details |
|---|---|
| Cleaning (Power Query) | Cleaned and shaped the raw customer data |
| Binning | Grouped customers into age groups, credit-score bands and account-balance bands |
| DAX measures | Customer count, churned customers, churn rate, and a 15% target |
| Visuals | Target gauge, churn slicer, donut charts by segment, combo charts pairing customer volume with churn rate |

## Key findings
- **Overall churn is 20.37%**, about 5 points above the 15% target.
- **Age is the clearest divide.** Churn is about 12% for ages 31–40 (the largest group) but rises to about 56% for ages 51–60.
- **Credit score barely matters.** Churn stays near 20% across every credit-score band above 400. The ≤400 band shows very high churn but holds very few customers.
- **Balance shows a pattern worth checking.** Customers with a zero balance churn less than those holding $100K–200K, the largest balance group.
- **Customer mix:** France holds about half the customers (Germany and Spain about a quarter each); almost all customers hold 1 or 2 products; about half are inactive members.

## Diagnostic analysis (Python)
Notebook: [`notebooks/01_churn_diagnostic.ipynb`](notebooks/01_churn_diagnostic.ipynb)

| Step | Method | Result |
|---|---|---|
| Which groups churn more? | Churn rate by segment | Germany, women, inactive members and 3–4 products churn most |
| Are the gaps real? (categories) | Chi-square test + Cramér's V | Products strongest (V = 0.39); country, activity, gender weaker; tenure and credit card not significant |
| Are the gaps real? (numbers) | Mann–Whitney test | Age and balance differ; credit score significant but negligible; salary and tenure no difference |
| Combined effects | Age group × activity | Inactive customers aged 51+ churn at over 80% |
| Is the balance pattern real? | Check by country | Country confounds it: no German customer has a zero balance |

## Limitations
- Descriptive only: the charts show where churn is high, not why.
- Some bands (credit score ≤400, balance $1K–10K, ages 81+) contain very few customers, so their churn rates are unreliable.

## Next steps
1. ~~**Diagnostic:**~~ done (see above).
2. **Predictive:** a logistic regression in Python to score each customer's churn risk.
3. **Action:** turn the findings into a short retention brief with target segments.

## Files
- `Customer_Churn_Analysis.pbix`: the Power BI file (open in Power BI Desktop)
- `notebooks/01_churn_diagnostic.ipynb`: diagnostic analysis (place `Bank Customer Churn Prediction.csv` in the same folder to re-run)
- `images/dashboard.png`: dashboard screenshot

## Tools
Power BI Desktop · Power Query · DAX · Python (pandas, seaborn, SciPy)
