
# User Funnel Analysis (Python and Power BI)

## 1. Project Title
**E-commerce User Funnel Analysis: from Browse to Purchase**

## 2. Project Overview
This project analyses how users of an online store move through four steps: **Browse → Add to Cart → Checkout → Purchase**. It combines a Python (Jupyter) analysis with a two-page Power BI dashboard, using 21,663 events from 10,000 users (1–31 October 2025).

> **Data note:** this is a practice project on simulated data. The notebook includes Faker-based data generation code with stage probabilities of 70%, 50% and 30%, which closely match the observed funnel.
> # 3. Business Problem
Only **10.8%** of users who browse make a purchase. The business needs to know where users leave, where revenue comes from and what to improve first.

## 4. Project Objectives
- Measure conversion and drop-off at each funnel step.
- Find the weakest step.
- Compare revenue by channel, region, device and product category.
- Track daily revenue.
- Check the dashboard figures against the raw data and note its limits.

## 5. Dataset Description
CSV file with 21,663 rows and 10 columns. Each row is one user event.

| Column | Description |
|---|---|
| User_ID | User identifier |
| Session_ID | Session identifier (one session per user) |
| Event | Browse, Add to Cart, Checkout or Purchase |
| Timestamp | Date and time of the event |
| Device | Desktop, Mobile or Tablet |
| Region | East, West, North or South |
| Channel | Email, Google Ads, Organic or Social Media |
| Product_Category | Beauty, Electronics, Fashion, Home or Sports |
| Revenue | Order value on Purchase rows, otherwise 0 |
| Bounce_Flag | Yes or No (in this data, "Yes" matches users who did not purchase) |

The data has no cost, profit or marketing spend fields. The currency is not stated.

## 6. Tools and Technologies Used
- **Power BI Desktop:** data model and dashboard
- **Power Query:** data loading and transformation
- **DAX:** KPI measures
- **Python:** pandas for analysis
- **Matplotlib, Seaborn, Plotly:** charts
- **Faker:** simulated data
- **Jupyter Notebook and openpyxl:** notebook and Excel export
- **CSV:** data source
- ## 7. Key KPIs

| KPI | Value | Definition |
|---|---|---|
| Total users | 10,000 | Distinct users |
| Purchasing users | 1,080 | Distinct users with a Purchase event |
| Total revenue | 1,176,406 | Sum of Revenue |
| Conversion rate | 10.8% | Purchasing users / browsing users |
| Drop-off rate | 89.2% | 1 − conversion rate |
| Average order value* | 1,089 | Revenue / purchases |

\*Calculated during analysis. It is not a card on the dashboard.
## 8. Business Questions
1. At which step do we lose the most users?
2. Why might users reach checkout but not pay?
3. Why might carts not move to checkout?
4. Which channel brings the most revenue and buyers?
5. Does any device show a checkout problem?
6. Which categories and regions drive revenue?
7. How does revenue change by day?
8. How much do large orders contribute?
## 9. Data Cleaning and Transformation
**Power Query steps**
- Promoted the first row to headers.
- Set data types for all columns.
- Created `Date`, `Time` and `Month` columns from `Timestamp`.
- Removed the original `Timestamp` column.

**Python steps (`funnel_analysis.ipynb`)**
- Checked data types, missing values and duplicates.
- Converted `Timestamp` to date-time.
- Added an event sequence number for each session.
- Built one summary row per session: first device, region, channel and category, start and end time, revenue and furthest funnel stage.
- Calculated session duration, funnel metrics, segment performance and daily and hourly patterns.
- Exported the results to Excel.

**Data quality checks**
- No missing values and no duplicate rows were found.
- Device, region, channel and category often change within the same session (79% to 88% of users with more than one event).

**Main DAX measures**
```DAX
Total browse =
CALCULATE(
    DISTINCTCOUNT('funnel_analysis_data (1)'[User_ID]),
    'funnel_analysis_data (1)'[Event] = "browse"
)

total conversion rate = DIVIDE([Total purchase], [Total browse])

drop off rate = 1 - [total conversion rate]
```

## 10. Key Business Insights

| Funnel step | Users | Moved on from previous step | Users lost |
|---|---|---|---|
| Browse | 10,000 | | |
| Add to Cart | 7,059 | 70.6% | 2,941 |
| Checkout | 3,524 | 49.9% | 3,535 |
| Purchase | 1,080 | 30.6% | 2,444 |

- **Checkout to purchase is the weakest step:** 69.4% of users at checkout do not buy.
- **Cart to checkout loses the most users:** 3,535.
- **Average session duration:** 4.08 minutes across all sessions.
- **Large orders matter:** orders above 1,000 are 56% of orders and about 76% of revenue.
- **No clear monthly trend:** one month is too short, and 1 October is a partial day.
- **No clear segment winner:** conversion differences by first recorded device, region, channel or category are not statistically significant.
### Segment performance (Python, first recorded value per session)

| Segment | Highest conversion | Lowest conversion | Highest revenue |
|---|---|---|---|
| Channel | Organic 11.19% | Email 10.20% | Google Ads 312,769 |
| Region | South 11.25% | West 10.38% | South 311,019 |
| Device | Desktop 11.17% | Tablet 10.38% | Mobile 405,452 |
| Category | Beauty 11.43% | Electronics 10.17% | Beauty 241,835 |
### Why Python and Power BI can rank segments differently
The notebook assigns each session its **first** recorded segment. The dashboard revenue charts use the value on the **Purchase** row, so they show Email, East, Tablet and Electronics as the top revenue segments. Total revenue is the same. Because segment values change within sessions, neither view should be used alone to move budget. Dashboard slicers filter individual rows, so their filtered conversion rates are not reliable either.
## 11. Business Recommendations

| Priority | Recommendation | KPI to monitor |
|---|---|---|
| High | A/B test a simpler checkout | Checkout-to-purchase rate |
| High | Fix tracking of device, region and channel | Sessions with consistent values |
| High | Send cart and checkout reminders to users who agreed to be contacted | Recovery rate |
| Medium | Record payment failures and exit reasons | Payment failure rate |
| Medium | Show delivery cost and date on the cart page | Cart-to-checkout rate |
| Medium | Improve dashboard visuals and segment logic | Validation checks passed |
| Medium | Add marketing spend data before changing budgets | Return on ad spend |
| Low | Test bundles and free-delivery thresholds | Average order value |
| Low | Collect at least 12 months of data | Monthly revenue and conversion |

## 12. Dashboard Overview
### Page 1: User Funnel Analysis
- Slicers: category, device, channel, region and day
- KPI cards: total users, total revenue, drop-off rate, conversion rate
- Funnel chart, two step comparison bars, revenue by channel, users by device and revenue by region

![User Funnel Analysis page](Funnel drop off diagnostics.png)

### Page 2: Funnel Drop Off Diagnostics
- Percentage cards for Browse, Add to Cart, Checkout and Purchase
- Revenue by channel, drop-off rate by device and revenue by day

![Funnel Drop Off Diagnostics page](Funnel drop off diagnostics.png)

**Reading notes**
The 100% stacked bars show each step's share of the two counts combined, not the conversion rate.
- Users can appear under more than one device, so device counts add to more than 10,000.

## 13. Business Impact / Expected Impact
These are estimates, not achieved results. They assume the average order value stays at 1,089.

| Scenario | Extra orders | Extra revenue |
|---|---|---|
| Checkout-to-purchase rises from 30.65% to 35% | about 153 | about 167,000 |
| 5% of lost checkouts are recovered | about 122 | about 133,000 |

The two scenarios overlap, so do not add them together.
## 14. Conclusion
The funnel loses most users after they add items to the cart. The checkout and cart steps are the first places to investigate. Better tracking, drop-off reasons and cost data are needed before making decisions about individual segments or marketing budgets.
## How to Run
1. Install the libraries: `pip install pandas matplotlib seaborn plotly faker openpyxl jupyter`
2. Put the CSV in the same folder as the notebook.
3. In the notebook, set the load line to `df = pd.read_csv("funnel_analysis_data.csv")`.
4. Run the cells in order.
5. Open the `.pbit` file in Power BI Desktop and point the data source to your copy of the CSV.

# Author 
Khushi singh | linkedin[https://www.linkedin.com/in/khushi-singh-4295b9426/]| email[khushisinghggn2004@gmail.com]
