# India CPI Inflation Analysis (Jan 2013 to May 2023)

An Excel case study on India's consumer price inflation, built from government data with Power Query and formulas only. It answers five questions about what drives inflation, when it peaked, how COVID changed it, and how closely it follows crude oil.

![Overview](images/overview_sheet.png)

## Questions and answers

| # | Question | Answer |
|---|----------|--------|
| 1 | Which category contributes most to the CPI basket? | **Food and beverages**, at 49.6% (12 of 24 items, equal weights) |
| 2 | Which year had the highest inflation? | **2022**, at 6.62% (calendar-year average) |
| 3 | What drove food inflation from May 2022 to May 2023? | The 12-item food index rose **3.0%**. **Spices** added the most (+33.1 index points) |
| 4 | How did COVID change inflation? | Average inflation rose from **4.51% to 5.88%** after March 2020. **Transport and communication** moved most (+6.3 points) |
| 5 | How closely does inflation follow crude oil? | **Fuel and light** moved most with oil (correlation **+0.48** after a one-month delay) |

## Key findings

- **Food is the biggest swing factor.** Spices, cereals and milk pushed food prices up, while edible oils and vegetables pulled them down.
- **2022 was the peak.** The Russia-Ukraine war, Indonesia's palm oil export ban and a spring heatwave arrived together. The RBI responded with an off-cycle rate hike in May 2022.
- **COVID did not hit every category equally.** Transport and communication rose sharply, while health, education and housing eased.
- **Oil works with a delay.** Fuel and light followed crude oil with a one-month lag. Headline CPI and food barely reacted to monthly oil swings.
- **Inflation cooled by May 2023.** It reached 4.31%, close to the RBI's 4% target but still above it.

## Data sources

- **CPI index:** Ministry of Statistics and Programme Implementation (MoSPI), Rural + Urban, 125 months, 27 index columns
- **Crude oil:** Petroleum Planning and Analysis Cell (PPAC), Indian Basket monthly average price, Jan 2021 to May 2023
- **Policy context:** RBI Governor's Statement, 4 May 2022

## Method

1. **Cleaned the raw data in Power Query.** I fixed month typos and converted "NA" to blank.
2. **Estimated three missing months.** April 2019 is the average of March and May 2019. April and May 2020 use neighbouring months. These cells are shaded orange in `CPI_Working`.
3. **Built every answer with formulas.** I used INDEX/MATCH, AVERAGEIFS, SUMIF, EDATE and CORREL.
4. **Used month-on-month changes for the oil analysis.** I tested same-month, 1-month and 2-month delays, and compared all nine categories.

## Workbook guide

Open `India_CPI_Inflation_Case_Study.xlsx` and start at the **Overview** sheet.

| Sheet | What it holds |
|-------|---------------|
| Overview | Key numbers, answers at a glance, takeaways, charts |
| Category_Contribution | Q1: basket shares by category |
| YoY_Inflation | Q2: yearly inflation and the reasons for the 2022 peak |
| Food_Inflation | Q3: food index, monthly changes, item drivers |
| Covid_Impact | Q4: monthly inflation across 7 categories, before vs after March 2020 |
| Oil_vs_CPI | Q5: crude oil prices, correlations, scatter plot |
| CPI_Working | Rural + Urban data used for all calculations |
| Clean_Data, Raw_Data | Cleaned and original data |

**A note on charts:** the charts on the Overview sheet are static pictures so the layout looks the same on any computer. The live, formula-linked charts are on each analysis sheet.

## Charts

![Basket share](images/basket_share.png)
![Year-on-year inflation](images/yoy_inflation.png)
![Food drivers](images/food_drivers.png)
![COVID impact](images/covid_impact.png)
![Oil correlation](images/oil_correlation.png)
![Oil scatter](images/oil_scatter.png)

## Limits

- **Weights are equal, not official.** The real CPI uses official weights, so basket shares here are an illustration.
- **Three months are estimated.** April 2019, April 2020 and May 2020 were filled in. A second check window that avoids them is included in `Covid_Impact`.
- **One month repeats in the source.** For September 2021, many categories show no change from August in the MoSPI data, which slightly weakens the oil correlations.
- **A short sample shows a link, not a cause.** The oil analysis uses 29 months, and domestic fuel pricing policy blurs the monthly link.

## Tools

Excel (formulas, charts), Power Query

## Author

**Rasheed Mohommed**

Moving into data analytics from Banking & Financial Services (4+ years)

[LinkedIn](https://www.linkedin.com/in/mohommed-rasheed-analyst)
