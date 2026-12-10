# Customer Churn & Retention Analytics


<p align="center">
  <img src="assets/project-overview.svg" alt="customer churn retention analysis project overview" width="100%">
</p>


<p align="center">
  <img src="assets/project-overview.svg" alt="customer churn retention analysis project overview" width="100%">
</p>

A Python-based exploratory analytics project examining customer churn, retention, recurring revenue and customer lifetime value (CLV).

## Business questions

- What proportion of the sample customers churned?
- How does churn vary by contract type, tenure and payment method?
- What recurring revenue is associated with churned customers?
- Which customer signals may help prioritize retention efforts?

## Tools

- Python, Pandas and NumPy
- Matplotlib and Seaborn
- Jupyter Notebook (analysis workflow/reporting)

## Sample results

The accompanying report summarizes a small sample of 15 customers:

| Metric | Reported result |
|---|---:|
| Customers | 15 |
| Churned customers | 7 |
| Churn rate | 46.7% |
| Retention rate | 53.3% |
| Monthly recurring revenue | $1,269.85 |
| MRR lost from churn | $409.93 |
| MRR loss | 32.3% |
| Average observed CLV | $2,088.48 |

These values describe the sample in the report only. With such a small dataset, segment-level patterns are illustrative and should not be treated as statistically reliable business conclusions.

## Observations in the sample

- All month-to-month customers in this sample churned.
- Churned customers had shorter observed tenure.
- Churned customers averaged more support tickets than retained customers.
- Payment-method differences require validation with a larger dataset.

## Retention ideas to investigate

1. Improve onboarding and support during early customer tenure.
2. Review month-to-month customer experience and contract options.
3. Investigate repeated support contacts as a possible early-warning signal.
4. Review payment friction and failed-payment recovery.
5. Validate proposed interventions with larger datasets and controlled experiments.

## Repository contents

- `Customer_Churn_Analytics_Report.pdf` — report containing the analysis and findings.
- `README.md` — project overview and summary.

The repository currently provides the report artifact; the raw dataset, notebook and chart files referenced in earlier drafts are not included at the repository root. The numerical findings above are transcribed from the report summary.

## Limitations

This is an educational portfolio analysis using a very small sample. CLV and revenue figures are sample-derived, not a forecast. Correlation or segment differences do not establish causation.
