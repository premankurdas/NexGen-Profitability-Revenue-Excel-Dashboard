# 📊 NexGen Profitability & Revenue Analysis Dashboard

An interactive **Microsoft Excel** dashboard that shows revenue, gross profit and margin by month, country, region and sales channel.

<img width="1602" height="892" alt="dashboard" src="https://github.com/user-attachments/assets/ffed52a1-6abb-470a-a280-055012ff902c" />

**Tools:** Excel · PivotTables · PivotCharts · Slicers · Map Chart  
**Author:** Premankur Das

[⬇️ Download the Excel file](dashboard/NexGen_Profitability_Revenue_Dashboard.xlsx)

## Business Objectives

The dashboard helps answer:

- How much revenue and gross profit does the business make, and at what margin?
- How do revenue and profit change from month to month?
- Which countries and regions contribute the most revenue?
- Which sales channel brings in the most revenue?
- How do results change by product category, country and quarter?

## Dashboard Overview

### Headline KPIs

| KPI | Value |
|---|---|
| Total Revenue | $645,223 |
| Total Gross Profit | $296,384 |
| Gross Profit Margin | 45.94% |
| Total Units Sold | 6,698 |
| Total Orders | 2,707 |
| COGS | $348,839 |

Derived from the KPIs above: average revenue per order is about **$238**, and average revenue per unit is about **$96**.

### Visuals

| Visual | What it shows |
|---|---|
| Monthly Revenue & Profit | Line chart of revenue and gross profit, January to December |
| Top 5 Country by Revenue | Five highest-revenue countries |
| Revenue Share by Channel | Corporate, Marketplace, Online Store and Retail Partners |
| Region-wise Comparison | Central, Northern, Southern and Western Europe |
| Country-wise Map Chart | Revenue by country across Europe |
| Slicers | Filter by Product Category, Country and Quarter |

## Key Insights

Based on the full-year view with no slicers applied. Chart values are rounded to the nearest thousand.

| Area | Insight |
|---|---|
| **Profitability** | Gross margin is **45.94%**, so COGS takes about 54% of revenue. |
| **Seasonality** | Revenue peaks in **June ($70K)**, dips to **$36K in February**, and rebounds to **$66K in November**. Gross profit follows the same pattern and peaks at $31K in June and July. |
| **Channels** | **Online Store** leads with **40%** ($260,307), then Corporate 28% ($179,634) and Retail Partners 18% ($112,447). **Marketplace** is smallest at 14% ($92,836). |
| **Regions** | **Western Europe (31%)** and **Central Europe (30%)** together bring in about 60% of revenue. Northern Europe has 20% and Southern Europe 19%. |
| **Countries** | The top five are the **United Kingdom ($74K)**, **Germany ($70K)**, France ($55K), Italy ($50K) and Spain ($47K). Together they make up about 46% of revenue. |
| **Country range** | On the map, country revenue ranges from about **$16.6K** to **$74.4K**. |

## Workbook Structure

| Sheet | Contents |
|---|---|
| **Dashboard** | KPI cards, charts, map, slicers and navigation buttons |
| **Pivot Tables** | The PivotTables behind each KPI and chart |
| **Data** | 2,707 order records, one row per order ID |

<img width="1907" height="987" alt="pivot-tables" src="https://github.com/user-attachments/assets/cc7b486a-0c0d-4641-a9ea-329e475dff91" />

## Dataset

Source: [add the dataset source here, and say if it is a practice or simulated dataset]

| Column | Description |
|---|---|
| `ID` | Order record identifier |
| `Order Date`, `Year`, `Quarter`, `Month No`, `Month` | Date and the parts used for time analysis |
| `Region`, `Country` | Where the sale was made (4 regions, 17 countries) |
| `Sales Channel` | Online Store, Corporate, Retail Partners or Marketplace |
| `Customer Type` | New, Returning or Business |
| `Product Category`, `Product` | Camping, Cycling, Fitness, Hiking or Travel, and the product name |
| `Units Sold` | Units in the order |
| `Unit Price`, `Discount %`, `Unit Cost` | Price before discount, discount applied, and cost per unit |
| `Revenue`, `COGS`, `Gross Profit`, `Gross Margin %` | Calculated measures |

<img width="1668" height="653" alt="data-preview" src="https://github.com/user-attachments/assets/8a29700f-9118-42a6-8537-7907b3927ca2" />

### How the measures are calculated

| Measure | Calculation |
|---|---|
| Revenue | Units Sold × Unit Price × (1 − Discount %) |
| COGS | Units Sold × Unit Cost |
| Gross Profit | Revenue − COGS |
| Gross Margin % | Gross Profit ÷ Revenue |

Example (ID 4836): 4 units × $94.18 with a 15% discount gives $320.21 revenue. COGS is 4 × $45.03 = $180.12, so gross profit is $140.09 and margin is 43.7%.

## Business Recommendations

These are proposed actions to confirm with further analysis.

| Area | Recommendation | Based on |
|---|---|---|
| **Sales channels** | Keep investing in the Online Store, the largest channel. Review fees and visibility on Marketplace, the smallest. | Channel share |
| **Regional growth** | Protect Western and Central Europe, and run targeted campaigns in Northern and Southern Europe. | Region comparison |
| **Seasonal planning** | Prepare stock and promotions ahead of June and November. Plan offers to lift demand in February. | Monthly trend |
| **Profitability** | The margin is steady across the year. Test whether discounts are helping or hurting profit. | Margin and `Discount %` |

## How to Use

1. Download the Excel file and open it in **Microsoft Excel** (Microsoft 365 or Excel 2019 or later, with an internet connection for the map chart).
2. On the **Dashboard** sheet, use the slicers to filter by Product Category, Country and Quarter. Use the clear-filter icon to reset.
3. Click **All Pivot Tables** or **Sales Data** to move to those sheets.
4. If you change the Data sheet, go to **Data > Refresh All**.

## Future Improvements

- Add visuals for **Customer Type** (New, Returning, Business) and for individual **products**.
- Analyse how **discount levels** affect gross margin.

## Repository Structure

```
NexGen-Profitability-Revenue-Dashboard/
├── README.md
├── dashboard/   Excel workbook
└── images/      dashboard and sheet screenshots
```
