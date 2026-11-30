# GoldScope – Indian Gold & Silver Price Analysis (2016–2025)

An exploratory data analytics project analysing ten years of historical Indian gold and silver prices to identify long-term price movements, monthly seasonality, historical deviations from trend, and differences in market behaviour using **Python, Pandas, NumPy and Power BI**.

## Project Overview

Gold and silver are important commodities in the Indian market, particularly for the jewellery industry. Their prices fluctuate over time due to changes in market conditions, economic factors and demand.

For jewellery businesses, understanding historical price movements and recurring calendar patterns can provide useful context for inventory planning and purchasing decisions.

**GoldScope** analyses monthly historical gold and silver prices from January 2016 to December 2025. The project investigates long-term price movements, identifies months that have historically recorded prices above or below their estimated trends, and compares the behaviour of both metals.

The analysis also examines broad calendar windows associated with Akshaya Tritiya, Dhanteras and the wedding season to understand their historical relationship with gold price deviations.

## Business Objective

The primary objective is to help a jewellery business understand historical commodity price behaviour and identify patterns that could support more informed stocking decisions.

The project addresses the following questions:

- How have Indian gold and silver prices changed between 2016 and 2025?
- Which calendar months have historically recorded prices below or above their estimated trends?
- How frequently do individual months record below-trend prices?
- Do broad festival and wedding-season windows show noticeable deviations from the estimated gold price trend?
- How do gold and silver compare in terms of overall price growth and monthly return volatility?
- Which metal has experienced greater fluctuations over the analysis period?

**Key business question:** Can historical price and seasonality patterns provide useful context for jewellery inventory planning, and how does silver behave compared with gold?

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data cleaning, transformation and exploratory analysis |
| Pandas | Data manipulation, grouping and calculations |
| NumPy | Numerical calculations |
| Matplotlib & Seaborn | Data visualization and heatmaps |
| Power BI | Interactive dashboards, KPIs and comparative analysis |
| Microsoft Excel | Source data inspection and validation |

## Dataset Overview

The project uses two monthly historical price datasets covering January 2016 to December 2025.

| Attribute | Gold | Silver |
|---|---|---|
| Analysis period | Jan 2016 – Dec 2025 | Jan 2016 – Dec 2025 |
| Observations | 120 months | 120 months |
| Unit | INR per 10 grams | INR per kg |
| Frequency | Monthly | Monthly |
| Market | India (Mumbai gold price series) | Indian silver price series |

**Gold data source:** Bombay Bullion Association Ltd.

**Data interpretation:** The gold dataset represents monthly average standard gold prices in Mumbai. It should not be interpreted as daily retail jewellery prices or a national spot-price benchmark. The silver series is analysed using its supplied Indian monthly average price data.

## Project Workflow

### 1. Data Cleaning & Preparation

Both datasets were processed using Python and Pandas.

The workflow included:

- Importing and inspecting the original datasets.
- Converting date and price columns into appropriate data types.
- Identifying missing and invalid records.
- Checking duplicate dates and missing price values.
- Filtering both datasets to the 2016–2025 analysis period.
- Extracting year, month number and month name.
- Calculating 12-month moving averages.
- Estimating the underlying price trend.
- Calculating percentage deviations from the estimated trend.
- Exporting cleaned datasets and monthly seasonality summaries for further analysis.

**Silver data validation:**
- 120 monthly observations retained.
- No missing dates or price values.
- No duplicate dates.
- Missing moving-average and trend values at the beginning of the series were retained as expected rolling-window edge effects, rather than treated as missing source prices.

### 2. Historical Price & Trend Analysis

The first stage examined the long-term movement of both commodities.

The analysis included:

- Monthly historical price trends.
- Year-wise average prices.
- Overall average, minimum and maximum prices.
- Beginning-to-ending price growth.
- 12-month moving averages to understand underlying price direction.

A centred 12-month moving average was used to estimate the underlying trend and reduce the influence of shorter-term fluctuations.

### 3. Trend Deviation Analysis

To investigate monthly seasonality, actual prices were compared with their estimated trend values.

**Seasonal deviation formula:**

\[
\text{Deviation (\%)} =
\frac{\text{Actual Price} - \text{Estimated Trend}}
{\text{Estimated Trend}}\times100
\]

Interpretation:

- **Negative deviation:** Actual price was below its estimated trend.
- **Positive deviation:** Actual price was above its estimated trend.
- **Zero deviation:** Actual price was equal to its estimated trend.

This calculation helps distinguish short-term deviations from the broader long-term upward price movement.

### 4. Monthly Seasonality Analysis

The trend deviations were grouped by calendar month to identify recurring patterns.

The following metrics were calculated separately for gold and silver:

- Average deviation from trend.
- Median deviation from trend.
- Standard deviation.
- Number of observations.
- Number of below-trend observations.
- Percentage of observations below trend.

The results were used to identify months that historically recorded relatively lower or higher prices compared with their estimated trends.

### 5. Gold Festival & Wedding Season Analysis

The gold analysis also examined broad calendar windows associated with important occasions in the Indian jewellery market.

| Period | Calendar window |
|---|---|
| Akshaya Tritiya | April–May |
| Dhanteras | October–November |
| Wedding Season | November–February and April–May |

For each window, the analysis compared:

- Average deviation from trend.
- Median deviation from trend.
- Frequency of below-trend observations.

These are broad calendar-month comparisons rather than exact festival-date event studies.

### 6. Gold vs Silver Comparative Analysis

The final analytical stage compared the historical performance and fluctuations of both metals.

The comparison focused on:

- Overall price growth between January 2016 and December 2025.
- Monthly return volatility.
- Historical price movements.
- Differences in monthly price behaviour.

**Monthly return volatility** was calculated using the population standard deviation of monthly percentage returns.

This provides a measure of how widely monthly returns varied during the analysis period.

Since gold and silver are measured in different units, their absolute price levels are not directly comparable. Percentage growth and percentage-based volatility provide more meaningful comparisons.

## Key Findings & Business Insights

### 1. Historical Gold Price Movement

| Metric | Result |
|---|---:|
| Average monthly price | ₹50,066 per 10 grams |
| Lowest monthly average | ₹25,998 |
| Highest monthly average | ₹1,31,172 |
| Analysis period | 2016–2025 |
| Overall price growth | Approximately 404.55% |

Gold prices experienced a substantial upward movement during the ten-year period, with the highest monthly average recorded in the later part of the analysis period.

### 2. Gold Monthly Seasonality

| Month | Key observation |
|---|---|
| December | Lowest average deviation: -2.62% |
| November | Below-trend prices in 7 out of 9 observations |
| December | Below-trend prices in 8 out of 9 observations |
| April | Highest average deviation: +1.49% |

**Key insight:** December recorded the most consistently negative historical deviation from the estimated trend, while April showed the highest average positive deviation.

These patterns are historical observations and should not be interpreted as guaranteed future price movements.

### 3. Gold Festival & Wedding Season Findings

| Period | Average deviation |
|---|---:|
| Akshaya Tritiya | +1.08% |
| Dhanteras | -0.63% |
| Wedding Season | -0.52% |

**Key insight:** Dhanteras and the wedding-season window recorded modest negative average deviations, whereas the Akshaya Tritiya window recorded a positive average deviation.

These results describe historical price behaviour within the selected calendar windows and do not establish that festivals or wedding demand cause price movements.

### 4. Historical Silver Price Movement

| Metric | Result |
|---|---:|
| Average monthly price | ₹61,654.70 per kg |
| Median monthly price | ₹60,952 per kg |
| Lowest monthly average | ₹34,287 |
| Highest monthly average | ₹1,98,182 |
| Analysis period | 2016–2025 |
| Overall price growth | Approximately 478.01% |

Silver also experienced substantial price growth over the ten-year period.

The increase from the beginning to the end of the analysis period was higher in percentage terms than the corresponding increase in gold.

### 5. Silver Monthly Seasonality

| Month | Key observation |
|---|---|
| August | Highest average deviation: +1.90% |
| December | Lowest average deviation: -1.63% |

**Key insight:** August recorded the highest average positive deviation from the estimated silver price trend, while December recorded the lowest average deviation.

This indicates that the historical monthly pattern for silver was not identical to the pattern observed in gold.

### 6. Gold vs Silver Comparison

| Metric | Gold | Silver |
|---|---:|---:|
| Analysis period | 2016–2025 | 2016–2025 |
| Monthly observations | 120 | 120 |
| Overall price growth | 404.55% | 478.01% |
| Monthly return volatility | 3.13% | 5.97% |
| Lowest average seasonal deviation | December: -2.62% | December: -1.63% |
| Highest average seasonal deviation | April: +1.49% | August: +1.90% |

**Key comparative insights:**

- Silver recorded higher overall percentage price growth than gold during the analysis period.
- Silver also recorded higher monthly return volatility.
- Gold's monthly return volatility was approximately 3.13%, compared with 5.97% for silver.
- Both metals recorded their lowest average monthly trend deviations in December.
- Their highest average monthly deviations occurred in different months: April for gold and August for silver.

**Business interpretation:** Silver experienced stronger percentage growth but also greater fluctuations in monthly returns. Gold showed comparatively lower monthly return volatility over the same period.

These comparisons describe the historical dataset and do not imply that either commodity will maintain the same performance in the future.

## Power BI Dashboard

The final Power BI dashboard brings together the historical analysis, seasonality findings and comparative insights through four interactive pages.

### Dashboard Pages

**1. Gold Analysis**

- Gold price KPIs.
- Historical monthly price movement.
- Year-wise price trends.
- Monthly seasonality analysis.
- Average deviation from trend.
- Below-trend frequency.
- Year-wise and month-wise seasonality heatmap.

**2. Gold Festival Analysis**

- Akshaya Tritiya comparison.
- Dhanteras comparison.
- Wedding-season analysis.
- Average and median trend deviations.
- Below-trend frequency across selected calendar windows.

**3. Silver Analysis**

- Silver price KPIs.
- Historical monthly price movement.
- Year-wise average prices.
- Monthly average deviation from trend.
- Monthly seasonality analysis.
- Below-trend behaviour.

**4. Gold vs Silver Comparison**

- Comparative price growth KPIs.
- Gold and silver monthly return volatility.
- Historical price movement comparison.
- Monthly return behaviour.
- Comparative seasonal patterns.

The dashboard uses interactive visuals and filters to make it easier to explore price behaviour across years, months and commodities.

## Business Recommendations

Based on the historical analysis, the following considerations may be useful for a jewellery business:

1. **Use historical seasonality as supporting information:** December and November showed relatively frequent below-trend observations in the gold dataset. These patterns can be considered when reviewing historical stocking decisions.

2. **Monitor both commodities separately:** Gold and silver displayed different monthly seasonality patterns. Inventory planning should therefore account for each metal's individual price behaviour.

3. **Consider volatility when planning purchases:** Silver recorded higher monthly return volatility than gold. Businesses may need to account for its larger historical fluctuations when planning purchase quantities and budgets.

4. **Combine historical analysis with current market conditions:** Past price movements should be considered alongside current prices, supplier quotations, inventory requirements and business demand.

5. **Avoid relying on a single calendar month:** A historical below-trend pattern does not guarantee that prices will be lower in the same month in future years.

## Conclusion

GoldScope analyses ten years of Indian gold and silver price data to understand historical price movements, monthly seasonality and differences in commodity behaviour.

The analysis identifies recurring monthly deviations from estimated price trends, examines selected gold festival and wedding-season windows, and compares the overall growth and monthly return volatility of both metals.

The findings show that silver recorded higher percentage growth and higher monthly return volatility than gold during the selected period. Both commodities also displayed distinct seasonal patterns.

By combining Python-based exploratory data analysis with interactive Power BI dashboards, the project demonstrates how historical commodity data can be transformed into meaningful business insights to support inventory planning and decision-making.

**Disclaimer:** This project is intended for educational and exploratory data analysis purposes only. It does not provide price predictions, investment recommendations or guaranteed stocking strategies. Historical patterns do not guarantee future performance.

## Repository Structure

```text
GoldScope/
│
├── data/
│   ├── Gold_Cleaned_Data.csv
│   ├── Silver_Cleaned_Data.csv
│   ├── Gold_Monthly_Seasonality.csv
│   └── Silver_Monthly_Seasonality.csv
│
├── notebooks/
│   ├── Gold_Analysis.ipynb
│   └── Silver_Analysis.ipynb
│
├── dashboard/
│   ├── GoldScope_Dashboard.pbix
│   └── dashboard-preview.png
│
├── README.md
└── requirements.txt
```

*File names and folder structure should match the final repository contents.*

## Project Skills Demonstrated

- Exploratory Data Analysis (EDA)
- Data Cleaning and Data Transformation
- Python and Pandas
- NumPy
- Moving Average and Trend Analysis
- Time-Series Analysis
- Monthly Seasonality Analysis
- Statistical Measures and Percentage Calculations
- Business Insight Generation
- Data Visualization
- Power BI Dashboard Development
- KPI Reporting and Comparative Analysis

---

**Project:** GoldScope – Indian Gold & Silver Price Analysis  
**Analysis Period:** January 2016 – December 2025  
**Technologies:** Python, Pandas, NumPy, Matplotlib, Seaborn, Power BI and Excel
