# Regional Sales and Profit Analysis Dashboard (US Market, 2024–2025)

A **Microsoft Power BI** dashboard that shows how sales and profit are spread across four regions and over time, and what drives them.

![Regional sales and profit preview with total cards and charts by region, order quantity, unit price and month](images/dashboard.png)

*Recreated preview, not a screenshot. Charts are drawn from the data in the Power BI report.*

[**View the live dashboard**](https://app.powerbi.com/links/nxqMmMUxUl?ctid=3c0756a2-b7bd-4da6-af05-cb46a0b63cd5&pbi_source=linkShare) (may require a Power BI sign-in)

## Business Problem

The business needed to see how sales and profit were spread across US regions and over time, and what drives them. Management could not easily compare the East, West, South and North regions, or tell whether higher unit prices and larger order quantities were paying off. This dashboard answers those questions in one place.

## Key Metrics

| Metric | Value |
|---|---|
| Total sales | about 622K |
| Total profit | about 90K |
| Profit margin | about 14.5% |
| Orders | 600 |
| Top region | East, 27.6% of sales |
| Lowest region | North, 22.5% of sales |

## Key Insights

- **Order quantity:** Orders of 5 to 7 units bring in about 63% of sales.
- **Unit price:** A higher price does not go with higher regional sales. North has the highest average unit price but the lowest sales.
- **Region:** East leads in both sales and profit. West is second in sales, but South earns slightly more profit than West.
- **Time:** Monthly profit peaked at about 7K in February 2024, and came close to that again in November 2025.

## Dashboard Features

- **US map** showing sales by region
- **Date filter** by year, month and day
- **Regional comparison** of unit price and sales
- **Sales breakdown** by region and by order quantity
- **Daily trend** of profit against order volume, from January 2024 to December 2025

## Tools Used

- **Microsoft Power BI** (Power BI Service)
- **DAX** for measures such as `Sum of Sales`, `Sum of Profit` and `Count of Region`
- **Power Query** for data cleaning and a date table (year, month, day)
- **Visuals:** map, pie chart, donut chart, clustered column chart, line chart, small multiples, date slicer

## Contact

**Md. Wakil Ahmed** · [GitHub](https://github.com/CodeGame65) · [LinkedIn](https://www.linkedin.com/in/md-wakil-ahmed-401278400/)
