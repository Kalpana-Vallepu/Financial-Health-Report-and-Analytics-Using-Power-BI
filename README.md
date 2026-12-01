# Financial-Health-Report-and-Analytics-Using-Power-BI

**End-to-end financial analytics and business intelligence project**

## Project Overview

This project transforms monthly financial records into six interactive Power BI dashboards to evaluate profitability, budget performance, cash generation, financial position and financial ratios. It supports management decisions through KPI monitoring, variance analysis and actionable business insights.

**Data analysis period:** January 2024 – December 2025 (24 months).  
**Project scope:** 6 tables | 47 core DAX measures | 6 dashboards | 36 KPI cards | 29 analytical charts.

## Business Objectives

- Evaluate revenue, expenses, profitability and department performance.
- Compare actual financial results against budgets and identify variances.
- Analyse operating, investing and financing cash flows.
- Assess assets, liabilities, equity and working capital.
- Monitor liquidity, leverage and profitability ratios.
- Recommend actions to improve financial control and capital efficiency.

## Tools and Technologies

- Microsoft Power BI Desktop — interactive reports and data modeling.
- Power Query — data cleaning and transformation.
- DAX — financial measures and KPI calculations.
- CSV and Microsoft Excel — source data and supporting data review.

## Project Workflow

Business Understanding → Data Understanding → Data Cleaning → Power Query Transformation → Data Modeling → DAX Measures → KPI Validation → Dashboard Development → Business Insights → Recommendations.

## Dataset Description

| Model table | Rows | Grain / fields |
| --- | --- | --- |
| Dim_Accounts | 7 | AccountID, Account, Category |
| Dim_Departments | 4 | DepartmentID, Department |
| Fact_Actuals | 672 | Date, DepartmentID, AccountID, Amount |
| Fact_Budget | 672 | Date, DepartmentID, AccountID, Amount |
| Fact_CashFlow | 96 | Date, Activity, Direction, Amount |
| Fact_BalanceSheet | 24 | Date, Cash, Receivables, Inventory, FixedAssets, Payables, LongTermDebt, Equity |

Actuals and budget contain monthly records for four departments and seven accounts. Cash flow contains four activity/direction records per month. Balance sheet contains monthly closing snapshots.

## Data Cleaning and Transformation

- Imported six CSV files and assigned appropriate data types: whole-number IDs, dates, text and fixed-decimal financial amounts.
- Applied Trim and Clean to text fields and checked missing values, duplicates and composite keys.
- Created a category sort-order column for the profit waterfall.
- Applied transformations without adding any extra model tables.

## Data Model and Relationships

![Actual Power BI data model](Data_Model/Data_Model.png)

Four active, single-direction one-to-many relationships connect the account and department dimensions to the actuals and budget fact tables. Cash flow and balance sheet remain independent company-level tables. Date alignment is handled using DAX measures rather than an additional calendar table.

## DAX Measures and KPI Calculations

The 47 core measures cover profitability, budget variance, cash flow, balance sheet and financial ratios. Representative calculations from the project documentation:

```dax
Total Revenue = CALCULATE(SUM(Fact_Actuals[Amount]), Dim_Accounts[Category] = "Revenue")
Gross Profit = [Total Revenue] - [Total COGS]
Net Profit = [Operating Profit] - [Total Interest] - [Total Tax]
Revenue Variance = [Total Revenue] - [Budget Revenue]
Expense Variance = [Budget Expenses] - [Actual Expenses]
Budget Achievement % = DIVIDE([Total Revenue], [Budget Revenue])
Net Cash Flow = [Total Cash Inflow] - [Total Cash Outflow]
Working Capital = [Total Current Assets] - [Total Payables]
Balance Sheet Check = [Total Assets] - [Total Liabilities] - [Total Equity]
Current Ratio = DIVIDE([Total Current Assets], [Total Payables])
```

TREATAS aligns date filters across independent facts; LASTDATE retrieves closing balance sheet values. ROA and ROE map month-end dates to month-start actuals.

## Key Financial Results

| Core KPI | Full-period / closing result |
| --- | --- |
| Revenue | ₹13,341,875 |
| COGS | ₹5,659,590 |
| Gross profit | ₹7,682,285 |
| Gross margin | 57.58% |
| Operating expenses | ₹4,008,995 |
| Operating profit | ₹3,673,290 |
| Interest | ₹202,112 |
| Tax | ₹674,224 |
| Net profit | ₹2,796,954 |
| Net margin | 20.96% |
| Budget revenue | ₹13,401,792 |
| Budget expenses | ₹10,520,406 |
| Actual expenses | ₹10,544,921 |
| Revenue variance | ₹-59,917 |
| Revenue variance % | −0.45% |
| Expense variance | ₹-24,515 |
| Expense variance % | −0.23% |
| Budget net profit | ₹2,881,386 |
| Net profit variance | ₹-84,432 |
| Budget achievement | 99.55% |
| Cash inflow | ₹13,341,875 |
| Cash outflow | ₹11,144,921 |
| Net cash flow | ₹2,196,954 |
| Operating cash flow | ₹2,796,954 |
| Investing cash flow | −₹480,000 |
| Financing cash flow | −₹120,000 |
| Estimated free cash flow | ₹2,316,954 |
| Cash | ₹2,696,954 |
| Receivables | ₹150,000 |
| Inventory | ₹100,000 |
| Fixed assets | ₹1,180,000 |
| Current assets | ₹2,946,954 |
| Assets | ₹4,126,954 |
| Payables | ₹50,000 |
| Long-term debt | ₹280,000 |
| Liabilities | ₹330,000 |
| Equity | ₹3,796,954 |
| Working capital | ₹2,896,954 |
| Balance sheet check | ₹0 |
| Current ratio | 58.94 |
| Quick ratio | 56.94 |
| Cash ratio | 53.94 |
| Debt-to-equity | 0.07 |
| Debt-to-assets | 6.78% |
| Operating margin | 27.53% |
| ROA | 98.75% |
| ROE | 114.40% |

Income and cash flow figures cover the full 24-month period. Balance sheet values are closing December 2025 snapshots. ROA and ROE are not annualized. Payables are the only available current liability, and estimated free cash flow assumes investing outflows are capital expenditure.

## Six Interactive Dashboards

### 1. Financial Executive Summary

![Financial Executive Summary](Dashboard_Images/Financial_Executive_Summary.png)

| Business question | Answer | Visual |
| --- | --- | --- |
| Total revenue? | ₹13,341,875 | Card |
| Total expenses? | ₹10,544,921 | Card |
| Net profit? | ₹2,796,954 | Card |
| Net margin? | 20.96% | Card |
| Net cash flow? | ₹2,196,954 | Card |
| Budget achievement? | 99.55% | Card |
| Monthly revenue and profit pattern? | Revenue and profit vary monthly. | Combo |
| Highest revenue department? | Technology: ₹3,906,209 | Bar |
| Revenue versus expenses by department? | All four departments profitable. | Clustered column |
| Cash flow by activity? | Operating +₹2,796,954; investing −₹480,000; financing −₹120,000. | Bar |

### 2. Revenue & Profitability Analysis

![Revenue & Profitability Analysis](Dashboard_Images/Revenue_and_Profitability.png)

| Business question | Answer | Visual |
| --- | --- | --- |
| Revenue? | ₹13,341,875 | Card |
| Gross profit? | ₹7,682,285 | Card |
| Net profit? | ₹2,796,954 | Card |
| Gross margin? | 57.58% | Card |
| Operating margin? | 27.53% | Card |
| Net margin? | 20.96% | Card |
| Monthly revenue and profit? | Positive profit across the period; monthly variation. | Combo |
| Most profitable department? | Technology: ₹931,778 | Clustered bar |
| Largest expense category? | COGS: ₹5,659,590 | Donut |
| Monthly profit margins? | Gross margin exceeds operating and net margin. | Line |
| How does revenue become profit? | Revenue less COGS, operating expenses, interest and tax. | Waterfall |

### 3. Budget vs Actual Analysis

![Budget vs Actual Analysis](Dashboard_Images/Budget_vs_Actual.png)

| Business question | Answer | Visual |
| --- | --- | --- |
| Budget revenue? | ₹13,401,792 | Card |
| Actual revenue? | ₹13,341,875 | Card |
| Revenue variance? | −₹59,917 | Card |
| Budget expenses? | ₹10,520,406 | Card |
| Actual expenses? | ₹10,544,921 | Card |
| Budget achievement? | 99.55% | Card |
| Monthly budget vs actual revenue? | Monthly deviations around plan. | Combo |
| Department revenue against budget? | Compare each department; Technology leads actual revenue. | Clustered bar |
| Monthly expenses against budget? | Total overrun ₹24,515. | Clustered column |
| Expense variance by category? | COGS −₹30,836; operating +₹11,540; interest −₹1,085; tax −₹4,134. | Bar |
| Monthly profit against budget? | Overall shortfall ₹84,432. | Line |

### 4. Cash Flow Analysis

![Cash Flow Analysis](Dashboard_Images/Cash_Flow_Analysis.png)

| Business question | Answer | Visual |
| --- | --- | --- |
| Cash inflow? | ₹13,341,875 | Card |
| Cash outflow? | ₹11,144,921 | Card |
| Net cash flow? | ₹2,196,954 | Card |
| Operating flow? | ₹2,796,954 | Card |
| Investing flow? | −₹480,000 | Card |
| Financing flow? | −₹120,000 | Card |
| Monthly inflow vs outflow? | Inflow exceeds outflow overall. | Combo |
| Cash flow by activity? | Operating is the positive source. | Bar |
| Monthly net cash flow? | Positive monthly values. | Line |
| Largest cash outflow activity? | Operating: 94.62%. | Donut |
| Estimated free cash flow trend? | Full-period estimated FCF ₹2,316,954. | Line |

### 5. Balance Sheet Analysis

![Balance Sheet Analysis](Dashboard_Images/Balance_Sheet_Analysis.png)

| Business question | Answer | Visual |
| --- | --- | --- |
| Assets? | ₹4,126,954 | Card |
| Liabilities? | ₹330,000 | Card |
| Equity? | ₹3,796,954 | Card |
| Current assets? | ₹2,946,954 | Card |
| Working capital? | ₹2,896,954 | Card |
| Cash? | ₹2,696,954 | Card |
| Monthly assets, liabilities and equity? | Assets and equity rise; liabilities decline. | Line |
| Largest asset component? | Cash: 65.35%. | Donut |
| Short vs long-term liabilities? | Payables ₹50,000; debt ₹280,000. | Bar |
| Working capital trend? | Rises to ₹2,896,954. | Line |
| Assets vs liabilities and equity? | Both ₹4,126,954. | Clustered column |

### 6. Financial Ratio Analysis

![Financial Ratio Analysis](Dashboard_Images/Financial_Ratio_Analysis.png)

| Business question | Answer | Visual |
| --- | --- | --- |
| Current ratio? | 58.94 | Card |
| Quick ratio? | 56.94 | Card |
| Cash ratio? | 53.94 | Card |
| Debt-to-equity? | 0.07 | Card |
| ROA? | 98.75% | Card |
| ROE? | 114.40% | Card |
| Liquidity trend? | All three ratios rise. | Line |
| Liquidity comparison? | Current > quick > cash. | Bar |
| Debt-to-equity trend? | Declines to 0.07. | Line |
| Profitability ratio comparison? | ROE exceeds ROA. | Clustered column |
| Debt-to-assets trend? | Declines to 6.78%. | Line |

## Business Insights

| Dashboard | Insight |
| --- | --- |
| Executive | Positive net margin of 20.96% and positive cash flow. |
| Profitability | COGS consumes 42.42% of revenue; operating costs further reduce margin. |
| Budget | Revenue shortfall and expense overrun jointly explain the profit shortfall. |
| Cash flow | Operating cash covers investing and financing outflows. |
| Balance sheet | Cash is 65.35% of closing assets; equity funds most assets. |
| Ratios | High liquidity and falling leverage; investigate potentially idle cash. |

## Business Recommendations

| Area | Recommended action |
| --- | --- |
| Executive | Review financial KPIs monthly and investigate deviations. |
| Profitability | Review procurement, pricing and operating cost drivers. |
| Budget | Assign owners to revenue and expense variances; refresh forecasts. |
| Cash flow | Set reserve requirements and evaluate capital spending. |
| Balance sheet | Review receivables, inventory and productive uses of cash. |
| Ratios | Validate completeness of liabilities and monitor sustainable leverage. |

## Suggested Business Action Plan

| Suggested timing | Action | Suggested owner |
| --- | --- | --- |
| 0–3 months | Investigate variances and cash reserve needs | Finance / department leads |
| 3–6 months | Improve forecasting and working capital processes | FP&A / operations |
| 6–12 months | Evaluate asset productivity and growth opportunities | Management |
| Monthly | Review dashboard KPIs and corrective actions | Finance / BI |

## Validation and Limitations

The project author confirmed dashboard navigation, date slicers, clear filters, visuals and KPI checks. The project documentation records reconciliation of aggregate results against the original CSV archive. The live PBIX was not independently inspected. The model screenshot is from development; the six dashboard screenshots show the final full-period report. Recommendations are proposed actions, not measured business outcomes.

## Future Scope

Rolling forecasts, annualized return metrics, automated refresh, separate capital expenditure classification and richer liability detail. A shared calendar could be considered if the six-table constraint is relaxed.

## Repository Contents

```text
README.md
README.txt
Dashboard_Images/
  Financial_Executive_Summary.png
  Revenue_and_Profitability.png
  Budget_vs_Actual.png
  Cash_Flow_Analysis.png
  Balance_Sheet_Analysis.png
  Financial_Ratio_Analysis.png
Data_Model/
  Data_Model.png
```

To publish, upload README.md and the two image folders together, preserving their names and structure. README.txt is a plain-text alternative with image paths. Add your original PBIX and approved source datasets separately if you want visitors to reproduce the report; they are not included in this package.

## Conclusion

The project demonstrates financial reporting, data preparation, modeling, DAX and business analysis using Power BI. Results show positive profitability and cash generation, near-target revenue, a reconciled closing balance sheet and low long-term leverage. Budget deviations, cost control and productive use of cash are key management priorities.

## Author

**Vallepu Kalpana**  
Aspiring Data Analyst | Computer Science graduate, RGUKT Basar  
Skills: Python, SQL, Microsoft Excel, Power BI and Data Analysis.

