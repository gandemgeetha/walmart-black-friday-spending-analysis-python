# Walmart Black Friday: Do Women Spend More Than Men?

## Problem
Walmart wants to know if women spend more than men per purchase
on Black Friday, and whether marital status and age change spending.

## Dataset
550,068 transactions, 5,891 customers, 10 columns (Gender, Age,
Occupation, City_Category, Marital_Status, Product_Category,
Purchase, etc.).

## Tools
Python, pandas, NumPy, SciPy, Matplotlib, Seaborn

## Methods
Data cleaning and type conversion, IQR outlier check, univariate
and bivariate visual analysis, correlation heatmap and pair plot,
Welch t-test, bootstrap sampling (n = 300, 3,000, 30,000) to build
90%, 95% and 99% confidence intervals, Central Limit Theorem

## Key Insights
- Women do not spend more: average purchase is ~$8,735 for women
  vs ~$9,438 for men (about 7.4% lower)
- Male and female confidence intervals overlap at n = 300 but
  separate clearly at n = 3,000 and above
- Married and unmarried customers spend the same (~$9,261 vs ~$9,266)
- Age has only a small effect; product category is the biggest
  driver of purchase amount
- Women are only 28% of customers in the data, versus Walmart's
  50/50 assumption

## Recommendations
Bring more women in with targeted campaigns, nudge their baskets up
with bundles and free-delivery thresholds, push high-value product
categories, and do not split offers by marital status.

## Files
- Walmart_CaseStudy.pdf: full report with charts, tables and insights

## Author
Geetha 
