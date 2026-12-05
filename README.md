# FinSight Financial Analytics: Power BI Profit & Loss Project

A Power BI financial analytics project for **FinSight Distribution & Consumer Products Ltd.**, a mid-sized Nigerian FMCG distributor with 8 branches. It builds a monthly P&L, compares 2024 with 2025, and explains why revenue grew while profit did not.

Team project (Group 60).

## Business problem

Revenue rose sharply from 2024 to 2025, but margins compressed and profit before tax did not improve.

**Central question:** why hasn't profit increased at the same rate as revenue?

## Team and my role

| Group | Responsibility | Member |
|---|---|---|
| 1 | Data preparation and modelling | ODEWALE RACHAEL ABIMBOLA |
| 2 | Data analysis and business intelligence | USMAN MOHAMMED ISHAQ |
| 3 | Dashboard, visualization and presentation | IGUNMA UYIOGHOSA |

**Group 60:** We planned the data preparation, modelling, dashboard layout, data analysis, business intelligence of the business, chose the visuals for each insight, built and formatted the report pages and slicers, and organised the presentation of the team's findings.

## Tools used

| Tool | Function in this project |
|---|---|
| Microsoft Excel | Source workbook: transactions, dimension tables, data dictionary and case brief |
| Power Query | Data cleaning and type conversion |
| Power BI Desktop (model) | Star schema, relationships and the DAX date table |
| DAX | Measures for P&L, margins, year-over-year comparisons and cost ratios |
| Power BI Desktop (report) | P&L matrix, executive dashboard, expense drivers and branch analysis |
| GitHub | Hosting and version control |

## Dataset

About 4,500 transactions from 1 January 2024 to 31 December 2025, in a star schema:

- **Fact table:** `FactFinancialTransactions`
- **Dimensions:** `DimAccount`, `DimBranch`, `DimDepartment`, `DimCostCentre`
- **Date table:** built in DAX and related to `TransactionDate`

Source: (Data Analytics_Project FinSight_Financial_).

![Data model](data_model.png(2).png)

## Data preparation (Power Query)

- Converted `TransactionDate` and `OpeningDate` to Date, and `AmountNGN` to a currency type.
- Removed unused columns (`Description`, `TransactionReference`) and left out the duplicate `ChartOfAccounts_PL` sheet.
- Added `PLGroupClean` and `PLGroupSortFixed` so the P&L groups are unique and sort correctly.
- 96 transactions have no department and 58 have no cost centre. They appear as (Blank) in department and cost-centre views.

## Key measures

`Revenue`, `COGS`, `Gross Profit`, `Gross Margin %`, `Operating Expenses`, `Opex % of Revenue`, `Operating Profit`, `Profit Before Tax`, `PBT Margin %`, `Revenue PY`, `Revenue YoY %`, `P&L Amount`, `P&L YoY Change`, `Total Cost`, `Cost % of Revenue`, `PL Value`.

## Report pages

**Overview**
![Overview](screenshot/01_overview.png.png)

**Board**
![Board](screenshot/02_board.png.png)

**Profit & Loss**
![P&L summary](screenshot/03a_profit_and_loss_summary.png)
![P&L detail](screenshot/03b_profit_and_loss_detail.png.png)

**Expense Drivers**
![Total cost](screenshot/04a_expense_drivers_total_cost.png)
![Cost as % of revenue](screenshot/04b_expense_drivers_pct_revenue.png.png)

**Branch and Department**
![Branch and department](screenshot/05_branch_and_department.png.png)

## Key findings (₦ millions)

| | 2024 | 2025 | Change |
|---|---|---|---|
| Revenue | 1,410.1 | 2,152.2 | +52.6% |
| Gross profit | 236.0 | 251.1 | +6.4% |
| Gross margin | 16.7% | 11.7% | -5.1 pts |
| Operating expenses | 888.7 | 1,581.9 | +78.0% |
| Profit before tax | (691.1) | (1,375.4) | |

**Four cost lines grew about ₦575M faster than revenue:**

| Line | 2024 | 2025 | Growth |
|---|---|---|---|
| Generator diesel | 176.9 | 501.0 | +183% |
| Import and customs clearance | 168.6 | 396.6 | +135% |
| Inbound freight | 78.5 | 223.4 | +185% |
| Outbound delivery | 73.5 | 213.4 | +190% |

- Product cost improved (finished goods fell from 65.2% to 58.7% of revenue). The margin was lost to import, duty and freight.
- The increase sits in Facilities (+110%) and Logistics (+152%), while Sales was flat.
- All 8 branches lost money in both years. Benin, Ibadan and Kano had zero or negative gross margins in 2025.
- **Data note:** the brief describes profit as "flat to declining", but the data shows a loss in both years.

## Recommendations

1. **Cut energy cost.** Diesel rose from 12.5% to 23.3% of revenue. Start with Kano, Lagos Mainland and Port Harcourt. Returning to the 2024 ratio is worth about ₦231M.
2. **Control import and delivery cost.** Import plus inbound freight rose from 17.5% to 28.8% of revenue. Consolidate shipments, re-tender clearing agents and review FX cover. Restoring 2024 ratios is worth about ₦243M, plus about ₦101M on outbound delivery.
3. **Set gross-margin floors by branch.** Review pricing in Benin, Ibadan and Kano, and use Abuja as the benchmark.

Even with all four lines back at 2024 ratios, 2025 would still lose about ₦800M, so the base cost structure also needs review.

## Files

- `FinSight_Financial_Analytics.pbix`: the Power BI report
- `data/`: the source workbook
- `docs/management_narrative.docx`: the one-page management narrative

**Refreshing the data:** the report reads the Excel file from a local path. Go to **Transform data → Data source settings → Change source** and point it to your copy.
