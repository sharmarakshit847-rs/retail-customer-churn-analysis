# Retail performance and customer churn

Which categories generate profit, and where should a retailer focus retention efforts? This case study summarizes my Superstore analysis using Python, SQL and Power BI. Figures are rounded as shown in the project presentation.

| Metric | Result |
| --- | ---: |
| Sales | $2.30M |
| Profit | $286.4K |
| Customers | 793 |
| Orders | 5,009 |
| Technology sales | $836.15K |

## What the numbers suggest

- **Profitability** — About $12.45 of every $100 in sales remained as profit. Technology accounted for 36.4% of revenue. Compare margins alongside revenue before deciding which category to promote.
- **Retention** — The analysis flagged 183 consumer customers as churned. Compare each segment’s churn count with its total customer base before choosing a target group. A large segment can generate a high count even with a low churn rate.
- **Forecast** — The six-month sales forecast for 2018 totaled $439,658.94, or about $73,276 per month. Evaluating this projection requires actual sales for those months.

## Reproduce the calculations in SQLite

```sql
WITH totals(sales, profit, technology_sales, forecast) AS (
  VALUES (2300000.0, 286400.0, 836150.0, 439658.94)
)
SELECT ROUND(100 * profit / sales, 2) AS profit_margin_pct,
       ROUND(100 * technology_sales / sales, 1) AS technology_sales_pct,
       ROUND(forecast / 6, 2) AS monthly_forecast
FROM totals;
```

Expected results are 12.45%, 36.4% and $73,276.49. This public summary excludes customer records, the predictive model and the Power BI file.
