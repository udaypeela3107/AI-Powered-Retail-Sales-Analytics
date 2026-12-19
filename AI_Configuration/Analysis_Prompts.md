# AI Analysis Prompts

This document contains the prompts used to test the
AI-Powered Retail Sales & Business Insights Assistant.

## Prompt 1 — Data Validation and KPI Analysis

Analyze Retail_Sales_2025.csv using data analysis tools.

Validate the dataset for missing values, duplicate order
IDs, and revenue, cost and profit calculation errors.

Calculate:

1. Total Revenue
2. Total Cost
3. Total Gross Profit
4. Total Orders
5. Total Units Sold
6. Gross Profit Margin
7. Average Order Value

Present the results in a professional KPI table and
explain the calculation methods.

## Prompt 2 — Advanced Business Analysis

Act as a senior retail business analyst and analyze
the uploaded 2025 retail sales dataset.

1. Identify the highest and lowest revenue months.
2. Rank product categories by revenue, gross profit
   and gross profit margin.
3. Compare regional sales performance.
4. Compare sales channels by revenue and profitability.
5. Identify all loss-making transactions, including
   order IDs, products and gross losses.
6. Identify three data-supported business opportunities.
7. Provide three actionable management recommendations.

Generate supporting charts and tables.

Calculate results directly from the CSV.
Distinguish verified findings from potential causes.
Do not invent unsupported explanations or benefits.

## Prompt 3 — Short Demonstration Prompt

Using the uploaded retail sales dataset, calculate
annual revenue, gross profit and profit margin.

Identify the highest revenue product category and all
loss-making transactions.

Provide two data-supported business recommendations.

## Validation Results

| Metric | Excel Result | AI Result | Status |
|---|---:|---:|---|
| Total Revenue | $227,276.99 | $227,276.99 | Pass |
| Total Cost | $164,117.11 | $164,117.11 | Pass |
| Gross Profit | $63,159.88 | $63,159.88 | Pass |
| Total Orders | 500 | 500 | Pass |
| Units Sold | 3,186 | 3,186 | Pass |
| Gross Profit Margin | 27.79% | 27.79% | Pass |
| Average Order Value | $454.55 | $454.55 | Pass |
| Loss-Making Transactions | 5 | 5 | Pass |
| Total Gross Loss | $78.34 | $78.34 | Pass |

All nine tested metrics matched independent Excel
calculations at the displayed precision.

Prompts 1 and 2 were used for testing. Prompt 3 is
prepared for the short screen-recorded demonstration.

All findings are based on synthetic data.
