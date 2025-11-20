# Multi-Year-Financial-Analysis-Using-Power-BI
A comprehensive Power BI project designed to analyze multi-year financial data from Income Statements, Balance Sheets, and Cash Flow reports. This dashboard transforms raw financial records into actionable insights, helping decision-makers evaluate profitability, liquidity, financial health, and long-term growth of companies.

## 📝 Project Overview

This project consolidates financial data from six datasets (annual & quarterly) and builds an end-to-end analytical system using Power BI. It includes interactive dashboards, custom DAX calculations, a clean star schema model, and in-depth KPIs for evaluating company-level financial performance.

The solution enables users to answer key questions like:

Which companies generate the highest revenue and net income?

How do assets and liabilities trend over the years?

What is each company’s cash flow strength?

Which companies show consistent financial growth?

How do operational, investing, and financing activities evolve over time?

## 📂 Dataset Details

#### Dataset Name: Financial Statement Dataset
#### Source: Kaggle
#### Format: CSV (uploaded to Power BI)

### Included Datasets (6 files)

- incomeStatementHistory_annually.csv

- incomeStatementHistory_quarterly.csv

- balanceSheetHistory_annually.csv

- balanceSheetHistory_quarterly.csv

- cashflowStatement_annually.csv

- cashflowStatement_quarterly.csv

Dataset Size

- Total Records: ~10,000 combined

- Columns per file: 20–30 (Revenue, Net Income, Assets, Liabilities, Cash Flow, etc.)

## 🔧 Data Preparation Steps

Data cleaning & transformation performed inside Power BI:

✔ Removal of duplicate and null entries
✔ Standardized date formats
✔ Converted all financial columns into numeric types
✔ Merged annual & quarterly datasets
✔ Aligned columns using stock & endDate
✔ Created calculated fields like:

Gross Margin %

- Operating Income

- Free Cash Flow (FCF)

- Debt-to-Equity Ratio

✔ Built a Star Schema Model including:

- Date Table

- Stock Table

- Financial Fact Tables

✔ Validated calculations for accuracy across all dashboards

## 🧩 Data Model (Star Schema)

Dimension Tables:

- Date Table

- Stock Table

- Fact Tables:

- Income Statement

- Balance Sheet

- Cash Flow Statement

This model ensures clean one-to-many relationships and accurate time-series analysis.

## 📈 Dashboards & Features
### 1️⃣ Financial Performance Dashboard

Visuals Used:

- Bar chart – Top Companies by Net Income

- Combo chart – Total Assets vs Liabilities

- Line chart – Cash & Equivalents

- Line chart – Retained Earnings Trend

- Column chart – Revenue by Year & Company

- KPI Cards – Revenue, Net Income, Assets, Liabilities, YoY Growth

Purpose:
Provides a complete overview of profitability, revenue trend, and financial stability.

### 2️⃣ Income Statement Analysis Dashboard

Visuals Used:

- Heatmap – Gross Profit Margin %

- Column chart – Operating Income

- Scatter plot – Revenue vs Net Income

- Treemap – Cost of Revenue by Company

- Table – Loss-making companies

- Slicers – Stock, Year

Purpose:
Helps analyze profit margins, operational efficiency, and cost structure.

### 3️⃣ Cash Flow Analysis Dashboard

Visuals Used:

- Horizontal bar – Operating Cash Flow Ranking

- Table – Negative FCF companies with highlights

- Area chart – Capital Expenditure Trends

- Clustered bar – Operating vs Investing vs Financing CF

- Cards – OpCF, InvCF, FinCF, CapEx, FCF

Purpose:
Shows liquidity, cash generation ability, and long-term sustainability of companies.

### 4️⃣ KPI & Comparative Analysis Dashboard

Visuals Used:

- Line chart – Growth consistency (Revenue, Net Income, Assets)

- Bar chart – Net Income Leaders

- Gauge – Gross Profit Margin %

- Column chart – Revenue Growth YoY

- Donut chart – EndDate Distribution

- KPI Cards – Revenue, Assets, Net Income YoY %, Growth YoY

Purpose:
Compare companies over time and identify top performers vs underperformers.

## 🎯 Key Insights

- Companies like AAPL, MSFT, JPM show strong growth and consistent profitability.

- Several firms show weak Free Cash Flow, signaling potential liquidity concerns.

- Debt-to-Equity ratios indicate which firms are financially at risk.

- Operating cash flow patterns reveal long-term financial stability.

## 🚀 Applications

This dashboard is useful for:

- ⭐ Investors & Portfolio Managers

- ⭐ Financial Analysts

- ⭐ Corporate Strategy Teams

- ⭐ Management & Decision Makers

Use cases include:

✔ Identifying high-performing companies
✔ Analyzing financial growth year-over-year
✔ Monitoring cash flow sustainability
✔ Industry-level benchmarking
✔ Detecting financial risks early

## 📄 Project Files

Power BI File: Financial Data analysis power bi project.pbix

Presentation: Financial Data Analysis.pptx

Documentation: README.md (this file)

## 💡 How to Use

- Download the .pbix file

- Open it in Power BI Desktop

- Refresh the data (if needed)

- Explore dashboards using filters and slicers

## 👍 Conclusion

This Power BI project successfully transforms raw financial data into interactive dashboards that help analyze revenue, profitability, cash flow, and overall financial structure.
The insights support better investment decisions and business strategy.
