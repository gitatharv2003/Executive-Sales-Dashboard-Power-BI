# Executive Sales Performance Dashboard | Power BI

An interactive executive dashboard designed to monitor sales performance, profitability and market contribution across countries, product categories and sales channels.

## Project Objectives

- Track key sales and profitability indicators.
- Compare monthly revenue and gross profit.
- Identify high- and low-revenue countries.
- Explore product categories and sales channels.
- Use interactive slicers for focused business analysis.

## Dashboard Preview

![Executive Sales Dashboard](Dashboard.png)

## Tools and Technologies

- Microsoft Power BI Desktop
- DAX measures
- Excel and CSV datasets
- Interactive data visualization
- Microsoft PowerPoint

## Dataset Overview

The supplied sales dataset contains 2,707 records, 16 columns and 17 countries, covering 1 January to 30 December 2026. Fields include order date, geography, product, customer type, channel, units sold, pricing, discounts, costs, revenue and profit.

The CSV is a conversion of the original Excel data sheet, with dates in ISO format.

## Key Performance Indicators

| KPI | Unfiltered dataset value |
|---|---:|
| Total Revenue | $645,223.18 |
| Total Gross Profit | $296,384.25 |
| Weighted Gross Margin | 45.94% |
| Total Quantity | 6,698 |
| Unique Transaction IDs | 2,707 |
| Cost of Goods Sold | $348,838.93 |

Gross margin is calculated as total gross profit divided by total revenue. Values were independently computed from the supplied Excel data; report values may differ with filters or measure definitions. The source displays a dollar symbol but does not specify a currency code.

## Dashboard Features

- Monthly revenue and gross profit comparison
- Top and bottom five countries by revenue
- Revenue comparison by sales channel
- Gross profit distribution by product category
- Interactive quarter, month, product category and country slicers

## Key Business Insights

- June recorded the highest monthly revenue ($69.5k); February recorded the lowest ($35.6k).
- The United Kingdom led country revenue ($74.4k), while Ireland recorded the lowest ($16.6k).
- Camping contributed the most gross profit ($84.9k).
- Online Store generated $260.3k in revenue, representing 40.3% of total revenue.

## Repository Contents

| File | Description |
|---|---|
| [Executive_Level_Dashboard.pbix](Executive_Level_Dashboard.pbix) | Original interactive Power BI report |
| [Sales_Data.xlsx](Sales_Data.xlsx) | Original Excel dataset |
| [Sales_Data.csv](Sales_Data.csv) | CSV version of the sales dataset |
| [Executive_Sales_Dashboard_Presentation.pptx](Executive_Sales_Dashboard_Presentation.pptx) | Eight-slide business insights presentation |
| README.md | Project overview and documentation |

## How to Use

1. Download the PBIX file and both datasets.
2. Open the PBIX in Microsoft Power BI Desktop.
3. Use the slicers to explore the report.
4. If refreshing is needed, configure the correct data source path or authorized credentials.
5. Open the presentation to review the unfiltered dataset findings.

## Report Review Notes

The PBIX is preserved as supplied. The visual titled "Product Category By Revenue" uses gross profit in the report configuration; consider renaming the visual to match its measure. Check that the monthly trend is sorted chronologically before publishing. Add a screenshot of the final Power BI dashboard to the repository when available.

## Conclusion

The dashboard provides a baseline for monitoring sales performance and profitability. Further analysis of product economics, discount patterns and channel costs can help identify opportunities to improve business outcomes.

## Author

**Atharv Kumar Verma**  
B.Tech Computer Science and Engineering  
Aspiring Data Analyst
