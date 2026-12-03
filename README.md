# Excel Sales Performance Dashboard

## Project Overview
An Excel-based sales analytics dashboard built to monitor revenue, gross profit, gross margin, units sold and transaction volume. It also presents sales trends and revenue contribution across countries, sales channels and regions.

## Business Objective
Convert transaction-level sales data into a concise management view so sales, finance and business stakeholders can review performance over time and compare geographic and channel contributions.

## Workbook Structure
| Sheet | Purpose |
|---|---|
| `Data` | Transaction-level sales dataset (2,707 records; 24 columns) |
| `Pivot_tables` | Aggregated KPIs and summaries used by the dashboard |
| `Dashboard` | KPI summary and four visualizations |

## Dataset
- **Period:** 1 January 2026 – 30 December 2026
- **Records:** 2,707
- **Geography:** 4 regions and 17 countries
- **Sales channels:** Corporate, Marketplace, Online Store, Retail Partners
- **Customer types:** New, Returning, Business
- **Product categories:** Cycling, Hiking, Travel, Camping, Fitness

Important fields include Order Date, Region, Country, Sales Channel, Customer Type, Product Category, Product, Units Sold, Unit Price, Discount %, Unit Cost, Revenue, COGS, Gross Profit and Gross Margin %.

## KPI Definitions
| KPI | Calculation |
|---|---|
| Revenue | Units Sold × Unit Price × (1 − Discount %) |
| COGS | Units Sold × Unit Cost |
| Gross Profit | Revenue − COGS |
| Gross Margin % | Gross Profit ÷ Revenue |
| Total Units Sold | Sum of Units Sold |
| Transaction Count | Count of ID |

## Dashboard Features
1. **KPI cards:** Total Revenue, Total Gross Profit, Gross Profit Margin, Units Sold and Transaction Count.
2. **Monthly trend:** Line chart comparing revenue and gross profit from January to December.
3. **Country comparison:** Bar chart of revenue for France, Germany, Italy, Spain and the United Kingdom.
4. **Sales-channel contribution:** Pie chart of revenue by sales channel.
5. **Regional contribution:** Doughnut chart of revenue by region.

## Key Observations
Based on the summaries in the supplied workbook:
- Total revenue: **645,223.18**
- Total gross profit: **296,384.25**
- Total COGS: **348,838.93**
- Gross profit margin: **approximately 45.93%**
- Units sold: **6,698**
- Transaction records: **2,707**
- Online Store has the highest sales-channel revenue (**260,307.06**); Marketplace has the lowest (**92,836.01**).
- Western Europe has the highest regional revenue (**198,040.41**).
- Of the five countries displayed in the chart, the United Kingdom leads (**74,427.37**), while Spain is lowest (**46,624.59**).
- June records the highest monthly revenue (**69,504.34**); February is lowest (**35,647.72**).

These are descriptive findings from the workbook and do not establish why the differences occurred. The workbook does not specify a currency, so figures are presented without a currency symbol.

## Tools & Techniques
- Microsoft Excel
- Excel formulas and calculated columns
- PivotTables / summarized tables
- Line, bar, pie and doughnut charts
- KPI reporting and descriptive analysis

## How to Use
1. Download `Excel Sales Dashboard_3.xlsx` from this repository.
2. Open it in Microsoft Excel.
3. Review the `Dashboard` sheet for the summary view.
4. Review `Pivot_tables` for the underlying aggregations.
5. Review `Data` for transaction-level records.
6. If you append new records, extend the source Excel Table and refresh the PivotTables/charts. Verify formula ranges and totals after refresh.

## Limitations
- The workbook covers one year only; year-over-year analysis is not included.
- The country chart displays five selected countries, although the dataset contains 17.
- The workbook does not document a currency, live data connection, cleaning log, refresh automation or business targets.
- Forecasting, profitability by product, and target-versus-actual analysis are not included.

## Future Enhancements
- Add interactive slicers for year, quarter, region, country, sales channel and product category.
- Include all countries in the country comparison or label the current view as selected countries.
- Add product and product-category profitability analysis.
- Add historical comparisons and target tracking when additional data is available.
- Document refresh and data-quality procedures.

## Repository Files
- `Excel Sales Dashboard_3.xlsx` — dashboard workbook
- `Business_Requirements_Excel_Sales_Dashboard.docx` — business requirements document
- `README.md` — project documentation



