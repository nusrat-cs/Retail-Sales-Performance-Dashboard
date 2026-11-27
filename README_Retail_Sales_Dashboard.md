# Retail Sales Performance Dashboard

**A Power BI portfolio project by Nusrat Jahan**  
**M.S. in Computer Science, The University of Southern Mississippi**

> The numbers below come from the prepared retail demo data shown in the dashboard. They do not represent the financial results of a real company.

## Project overview

This project uses Power BI Desktop to explore retail sales, gross profit, orders, product categories, regions, and refunds. The report combines KPI cards, a monthly sales trend, category and region comparisons, and Year and Region slicers on one page.

## Dashboard preview

Upload the final dashboard image to this repository's root folder with the name `dashboard.png` to display it here.

![Retail Sales Performance Dashboard](dashboard.png)

## Project goals

- Summarize net sales, gross profit, gross margin, and order volume.
- Track monthly net sales across the displayed 2024–2025 period.
- Compare net sales by product category and customer region.
- Explore the results with Year and Region slicers.
- Summarize refund value and returned-line activity.

## Data model

The Power BI model contains five tables:

| Table | Role |
|---|---|
| `FactSales` | Sales lines, quantities, prices, unit costs, discounts, and order identifiers |
| `FactReturns` | Return lines and refund amounts |
| `DimCustomer` | Customer attributes, including region and segment |
| `DimProduct` | Product descriptions and category |
| `DimDate` | Calendar fields, including year, quarter, month, and `year_month` |

The report follows a dimensional model pattern: descriptive dimensions filter transaction facts. The visible sales joins include customer, product, and order date keys. Confirm all relationship endpoints, especially the `FactReturns` joins, in the PBIX Model view before extending the model.

## Measures and calculation logic

The following DAX reflects the documented project logic. Confirm the field names and discount scale in the PBIX before reusing these formulas with a different dataset.

```DAX
Net Sales =
SUMX(
    FactSales,
    FactSales[quantity] * FactSales[unit_price] * (1 - FactSales[discount_pct])
)
```

`discount_pct` should be stored as a decimal (for example, `0.10` for 10%). If the source stores whole-number percentages such as `10`, adjust the formula.

```DAX
Total Cost =
SUMX(FactSales, FactSales[quantity] * FactSales[unit_cost])

Gross Profit =
[Net Sales] - [Total Cost]

Gross Margin % =
DIVIDE([Gross Profit], [Net Sales])

Orders =
DISTINCTCOUNT(FactSales[order_id])

Average Order Value =
DIVIDE([Net Sales], [Orders])

Refund Amount =
SUM(FactReturns[refund_amount])
```

The `Total Cost` expression was visible in the Power BI formula bar. The precise saved denominator for `Line Return Rate` was not captured, so verify that measure in the PBIX before presenting it as an audited rate.

## Report visuals

- KPI cards: Net Sales, Gross Profit, Orders, Gross Margin %, Line Return Rate, Average Order Value, and Refund Amount.
- Line chart: Net Sales by `year_month`.
- Horizontal bar chart: Net Sales by product category.
- Column chart: Net Sales by region.
- Slicers: Year and Region.

## Final all-data snapshot

| KPI | Value shown |
|---|---:|
| Net Sales | $1.16M |
| Gross Profit | $360.57K |
| Orders | 2K |
| Gross Margin | 31.05% |
| Line Return Rate | 7.81%* |
| Average Order Value | $580.65 |
| Refund Amount | $52.39K |

\*The dashboard displayed 7.81%; validate the saved measure denominator in the PBIX. Values change when Year or Region filters are applied.

## Tools

- Microsoft Power BI Desktop
- DAX
- Dimensional data modeling
- Interactive report design

## Repository files

Suggested files to add:

```text
README.md
Retail Sales Dashboard.pbix
Retail_Sales_Performance_Dashboard_Project_Report.pdf
Retail_Sales_Performance_Dashboard_Presentation.pptx
dashboard.png
```

Do not add the source data file until its origin and redistribution license have been confirmed. The source URL and license were not retained in the project notes. Remove any private, identifying, or account information from files and screenshots before making the repository public.

## Author

**Nusrat Jahan**  
M.S. in Computer Science  
The University of Southern Mississippi
