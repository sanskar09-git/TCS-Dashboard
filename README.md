# TCS Stock Data Analysis Dashboard

An interactive Power BI dashboard that analyzes historical Tata Consultancy Services (TCS) stock data, with KPIs, trend charts, and time-based filtering.

![Dashboard](dashboard.png)

> **Disclaimer:** This project is for learning and portfolio purposes only. It is not financial advice.

## Overview

| Item | Details |
|---|---|
| Company | Tata Consultancy Services (TCS) |
| Dataset | [Source, e.g. Yahoo Finance / Kaggle], 2018 to 2023, [N] rows |
| Fields | Date, Open, High, Low, Close, Volume |
| Tools | Power BI, DAX, Power Query |

## Dashboard Features

- **KPI cards:** Open, Close, High, Low, and Volume
- **Slicers:** filter by Day, Month, Quarter, and Year
- **Market Summary charts:** Open vs Close by year (column and bar charts)
- **Stock trend by year and by day:** line charts
- **Volume by quarter:** donut chart showing each quarter's share of trading volume
- **Detail table:** daily Open, High, Low, and Close with totals

## Process

1. **Data preparation (Power Query):** cleaned the dataset, set data types, and split the date into Year, Quarter, Month, and Day
2. **Data modeling:** [created a date table / relationships, if you did]
3. **Measures:** [list your DAX measures, e.g. Average Close, Highest High, Lowest Low, Total Volume]
4. **Visualization:** designed the layout, slicers, and charts with a consistent theme
5. **Interactivity:** slicers and cross-filtering between all visuals

## Key Insights

- [Insight 1, e.g. the year with the highest average close]
- [Insight 2, e.g. the quarter with the highest trading volume]
- [Insight 3, e.g. the highest and lowest prices in the period and when they occurred]

## Repository Structure

```
├── TCS_Stock_Analysis.pbix
├── dashboard.png
├── data/
│   └── TCS.csv
└── README.md
```

*(Update this to match your actual files.)*

## How to Use

1. Download the repository
2. Open `TCS_Stock_Analysis.pbix` in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
3. Use the slicers to explore by year, quarter, month, or day

## Limitations and Future Improvements

- Add a closing price trend line with a 30-day moving average
- Use average or latest price measures instead of summed prices for KPIs
- Add a date table for better time intelligence
- Compare TCS with the NIFTY IT index or peer companies such as Infosys and Wipro
- Publish to Power BI Service for a live shareable link

## Author

**Sanskar Sase**
[GitHub](https://github.com/sanskar09-git) | [LinkedIn](https://linkedin.com/in/sanskarsase) | try.sanskar09@gmail.com
