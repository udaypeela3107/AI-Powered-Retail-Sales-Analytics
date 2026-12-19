# AI-Powered Retail Sales & Business Insights Assistant

## Project Overview

A low-code AI-powered retail analytics prototype designed
to simplify business reporting, automate data analysis,
identify profitability issues, and support business
decision-making through natural-language queries.

The solution combines generative AI, Excel-based validation,
and interactive Power BI reporting using 500 synthetic
retail transactions covering January–December 2025.

## Business Problem

Traditional retail reporting often involves repetitive
data preparation, manual calculations, dashboard development,
and investigation of business performance.

This project explores how AI can complement traditional
business intelligence tools by providing conversational
access to structured data and actionable insights.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| ChatGPT Projects | AI assistant and natural-language analysis |
| Python-based AI analysis | Dataset calculations and visualizations |
| Microsoft Excel | Independent data validation |
| Power BI Desktop | Interactive dashboard |
| DAX | Business KPI calculations |
| GitHub | Version control and project documentation |

## Solution Architecture

```mermaid
flowchart TD
    A[500 Synthetic Retail Transactions] --> B[Excel Data Validation]
    A --> C[ChatGPT AI Assistant]
    B --> D[Power BI Dashboard]
    C --> E[Business Insights and Recommendations]
    D --> F[Cross-Validation]
    E --> F
    F --> G[Business Decision Support]
```

## Dataset Overview

- Records: 500
- Columns: 12
- Reporting period: January–December 2025
- Product categories: 4
- Sales regions: 4
- Sales channels: 3
- Data source: Synthetic retail transaction data

The dataset includes order details, product information,
sales channels, quantities, pricing, costs, revenue,
and gross profit.

## Executive KPI Scorecard

| Business KPI | Result |
|---|---:|
| Total Revenue | $227,276.99 |
| Total Cost | $164,117.11 |
| Total Gross Profit | $63,159.88 |
| Gross Profit Margin | 27.79% |
| Total Orders | 500 |
| Total Units Sold | 3,186 |
| Average Order Value | $454.55 |
| Loss-Making Transactions | 5 |
| Combined Gross Loss | $78.34 |

## Key Business Insights

- August recorded the highest monthly revenue at
  $31,905.86, but had the lowest monthly gross
  profit margin of 22.63%.

- Outdoor Furniture was the highest revenue-generating
  product category, contributing $77,857.77.

- Home Storage achieved the highest product category
  gross profit margin at 33.02%.

- South was the highest revenue-generating region,
  contributing $76,143.64.

- Wholesale accounted for 67.75% of total revenue.

- Online achieved the highest sales channel gross
  profit margin at 34.65%.

- Five loss-making transactions were identified,
  representing a combined gross loss of $78.34.

These findings are based on fictional sales data and
represent illustrative business scenarios.

## AI Assistant Capabilities

- Natural-language business queries
- Automated KPI calculations
- Data quality checks
- Revenue and profitability analysis
- Product and regional performance comparisons
- Loss-making transaction identification
- AI-generated analytical visualizations
- Data-supported business recommendations

## Power BI Dashboard
![Power BI Dashboard](Power%20BI%20dashboard.png)

The interactive dashboard includes:

- Seven executive KPI cards
- Monthly revenue trend
- Revenue by product category
- Revenue by region
- Revenue by sales channel
- Interactive region and product category filters

The original Power BI report is available in the
[Power_BI](Power_BI/) folder.

Dashboard screenshots are available in the
[Screenshots](Screenshots/) folder.

## Data Validation and Testing
![Excel Validation](Excel%20validation.png)

Excel was used as an independent reference for validating
the AI-generated results.

| Validation Check | Result |
|---|---|
| Missing Values | 0 |
| Duplicate Order IDs | 0 |
| Revenue Calculation Errors | 0 |
| Cost Calculation Errors | 0 |
| Profit Calculation Errors | 0 |
| KPI Validation | 7 of 7 matched |
| Loss-Detection Validation | 2 of 2 matched |

All nine tested numerical metrics matched the independent
Excel calculations at the displayed precision.

This demonstrates accuracy on the selected test cases,
not guaranteed accuracy for every possible AI query.

## Business Recommendations

1. Investigate opportunities to improve wholesale margins
   while protecting its revenue contribution.

2. Evaluate opportunities to grow higher-margin Home
   Storage products and online sales.

3. Review loss-making transactions to identify potential
   pricing and cost-control issues.

These are recommendations for further investigation.
Actual business improvements have not been measured.

## Repository Structure

## Repository Structure

```text
AI-Powered-Retail-Sales-Analytics/
├── AI_Configuration/
│   ├── Project_Instructions.md
│   └── Analysis_Prompts.md
├── Retail_Sales_2025.csv
├── Retail_Sales_Dashboard.pbix
├── Retail_Sales_Validation.xlsx
├── Power BI dashboard.png
├── Excel validation.png
├── Uday_Kumar_Peela_Keter_AI_Case_Study.pdf
└── README.md
```

## How to Reproduce the Project

1. Download the dataset from the [Data](Data/) folder.
2. Review the Excel validation workbook.
3. Open the Power BI dashboard in Power BI Desktop.
4. Update the local data source path if refreshing
   the Power BI report.
5. Create a ChatGPT Project with data analysis capabilities.
6. Upload Retail_Sales_2025.csv.
7. Apply the provided AI project instructions.
8. Run the sample analysis prompts.
9. Compare the results with the Excel reference calculations.

## Project Outcome

This project demonstrates how generative AI can complement
traditional business intelligence workflows by transforming
structured transaction data into conversational analytics,
business insights and management recommendations.

It is a low-code proof of concept rather than a standalone
AI application or a production deployment. Operational
time savings and financial impact have not been measured.

## Data Privacy

All data used in this project is synthetic.
No confidential employer, client or customer data
has been included.

## Author

**Uday Kumar Peela**

MS in Management Information Systems

Business Analysis | Business Intelligence | Data Analytics | AI Automation

- [LinkedIn](https://www.linkedin.com/in/udaykumarpeela)
- [GitHub](https://github.com/udaypeela3107)
