# Indian E-Commerce Customer Analytics: RFM Segmentation, Retention & Cohorts in Power BI

A Power BI project on an Indian e-commerce dataset (sales, customers and products). I cleaned three raw CSV files in Power Query, rebuilt them as a star schema, and wrote DAX to segment customers with RFM, track retention and cohorts, and understand who buys, how often, and how much they spend.


## Key Insights

**1. Almost everyone is a repeat buyer, so the lever is order frequency and value, not getting a second order.**
- *Evidence:* Of 39,914 customers who ordered, 98.8% placed more than one order (only 483 bought once). The average customer places 6.25 orders, with an average order value of about 23.7K.
- *Recommendation:* Since repeat purchase is already the norm, I would stop treating "convert one-time buyers" as the goal and focus on lifting how often the middle of the base orders and how much they spend per order.

**2. A minority of customers drives most of the revenue.**
- *Evidence:* RFM scoring puts 13.5% of customers in *Champions* and 29.0% in *Loyal Customers*. Together they are 42.5% of customers but bring 65.6% of revenue (Champions alone: 27.6%). The top 20% of customers by spend account for 46% of revenue. At the other end, *Hibernating* customers are 9.9% of the base and only 2.0% of revenue, and they last ordered 304 days ago on average.
- *Recommendation:* Protect Champions first (they order 9.5 times on average and ordered about 32 days ago). Then run win-back offers on *At Risk* customers (25.1% of customers, 166 days since their last order) before they slide into Hibernating.

**3. Only about 1 in 5 customers orders in any given month, and this does not improve with tenure.**
- *Evidence:* Monthly retention averages 22.2% (range 20.1% to 23.6%), so about 78% of one month's buyers do not order the next month. Cohort retention is flat too: roughly 22% one month, three months, six months and twelve months after the first order. Each month about 8,850 customers order, out of a base of 40,000.
- *Recommendation:* There is no "first-month cliff" to fix. The opportunity is across the whole base, so I would test reactivation triggers (reminders, replenishment offers) aimed at the large share of customers who are not ordering in a given month.

**4. New customer growth has almost stopped, and demand sits with younger customers spread across many cities.**
- *Evidence:* New customers fall from 8,877 in June 2024 to just 24 in June 2026, while monthly revenue stays in a steady band of 215M to 248M. Customers aged 18 to 35 are 59.8% of the base and generate 68.3% of revenue (the 26 to 35 group alone: 43.2%). Gender is split evenly (50/50 in customers and revenue), and the top 3 cities hold only 8.3% of customers across 39 cities.
- *Recommendation:* Revenue is being carried by the existing base, so acquisition needs fresh attention. Target campaigns by age group rather than by city or gender, since those two show no concentration.

## Dashboard Pages

**1. Customer Overview**: total customers, active customers, orders, revenue, revenue per customer, new customer trend, top 10 cities, gender and age mix.

**2. Customer Segmentation**: customers, revenue and orders per customer by RFM segment, segment share, and a detail table with frequency, monetary value and recency days.

**3. RFM Analysis**: recency vs frequency scatter by segment, customers by RFM total score, and R, F, M scores for every customer.

**4. Customer Behavior**: orders per customer, average order value, items per order, repeat customer rate, purchase frequency distribution, and revenue trend.

**5. Retention & Cohort Analysis**: new vs retained customers, monthly retention and churn rate, and a cohort retention matrix.

**6. Customer Demographics**: customers and revenue by gender, age group, exact age, and city.

## Project Overview

- **Goal:** Understand who the customers are, how they segment by value, and how well the business keeps them.
- **Questions it answers:**
  - How many customers are active, new, and returning each month?
  - Which RFM segments drive revenue, and which customers are at risk of leaving?
  - How often do customers order, and how big is a typical order?
  - How fast do new cohorts lose customers?
  - Which cities, age groups and genders matter most?
- **Who it's for:** A marketing or CRM manager who needs to decide where to spend retention and acquisition effort.

## Data

- **Source:** [Indian E-Commerce Sales Analytics Dataset](https://www.kaggle.com/datasets/jatinkhandelwal112/indian-e-commerce-sales-analytics-dataset) on Kaggle (files used: `sales.csv`, `customers.csv`, `products.csv`).
- **Size:** `sales.csv` has 250,000 rows and 21 columns (one row per order), `customers.csv` has 40,000 customers and 15 columns, and `products.csv` has 2,000 products and 12 columns.
- **Period:** June 2024 to June 2026 (25 months), based on `Order_Date`.

## Data Modeling

**The problem:** Customer attributes, order details and product details sit in three separate files, and the sales file repeats city, state, payment mode, order status, rating and coupon on every row.

**The fix:** A star schema with one fact table and 4 dimensions, plus separate tables that hold only measures.

| Table | What it holds |
|---|---|
| `fact_table` | Orders with quantity, unit price, order value, shipping cost, coupon discount, and total amount |
| `dim_customers` | Name, gender, age, age group, city, state, registration date, plus RFM and cohort columns |
| `dim_products` | Product, category, brand, prices, discount, stock, weight, rating, reviews |
| `dim_order_profile` | Coupon code, payment mode, order status, rating, city, state (4,661 unique combinations) |
| `Dim_Date` | Calendar built from the first to the last order date, with year, quarter, month, month start and month index |

**Design decisions:**
- **Grain:** one row per order in this dataset (250,000 unique `Order_ID` values). I still count orders with `DISTINCTCOUNT` on `Order_ID`, so the measure stays correct if an order ever has several lines.
- **Junk dimension:** `dim_order_profile` combines six low-cardinality columns into one small table with a surrogate key (`order_profile_id`), so the fact table stays narrow.
- **Calculated dimension attributes:** RFM scores, customer segment, and cohort month are calculated columns on `dim_customers`, so they can be used directly in slicers, axes and tables.
- **Date table:** `Dim_Date` is generated with `CALENDAR` from the order dates, and `Month Start` and `Month Index` support the cohort and month-over-month logic.
- **Measures tables:** measures live in separate tables (`core_customers_metrics`, `customer behavior metrics`, `customer purchase metrics`, `customer racency`, `customer tenuer`) to keep the field list clean.
- **Relationships:** all one-to-many, single direction, from dimensions to the fact table:
  - `fact_table[Customer_ID]` → `dim_customers[Customer_ID]`
  - `fact_table[Product_ID]` → `dim_products[Product_ID]`
  - `fact_table[order_profile_id]` → `dim_order_profile[order_profile_id]`
  - `fact_table[Order_Date]` → `Dim_Date[Date]`

## Power Query Steps

**Sales (becomes `fact_table`)**
1. Loaded `sales.csv`, promoted headers, and set the correct data type for all 21 columns.
2. Removed `Review_Text`, `Customer_Age` and `Customer_Age_Group`. Customer age already lives in the customers table.
3. Removed duplicate rows (none were found in this file, so the step works as a safeguard).
4. Replaced blank `Coupon_Code` values with a "no coupon" label, converted `Rating` to text, and replaced missing ratings with `unknown`, so orders without a coupon or rating are not lost in the join.
5. Merged the fact with `dim_order_profile` (left outer join on coupon, payment mode, order status, rating, city and state), expanded `order_profile_id`, then removed those six text columns.
6. Reordered the columns. The fact table went from 21 columns to 13, and keeps all 250,000 rows.

**Order profile (becomes `dim_order_profile`)**
1. Started from the same sales file and kept only coupon code, payment mode, order status, rating, city and state.
2. Applied the same coupon and rating cleanup, removed duplicates, and added an index as `order_profile_id`.

**Customers (becomes `dim_customers`)**
1. Loaded `customers.csv` and set data types for all 15 columns.
2. Removed `Email`, `Phone`, `Pincode`, `Customer_Tier`, `Total_Orders` and `Total_Spent`. The last three are recalculated in DAX from the fact table instead of trusting the pre-aggregated values.

**Products (becomes `dim_products`)**
1. Loaded `products.csv` and set data types for all 12 columns.

## Customer Segmentation (RFM)

RFM is built as calculated columns on `dim_customers`:

- **Recency:** days between the customer's last order and the latest order date in the data.
- **Frequency:** number of distinct orders (`Purchase Frequency`).
- **Monetary:** total amount spent (`Customer Monetary`).
- Each metric is scored from 1 to 5 using percentile cut-offs (20/40/60/80). For recency the scale is reversed, so recent customers get the highest score.
- The three scores are added into an `RFM Total Score` (3 to 15) and mapped to a segment:

| RFM Total Score | Segment |
|---|---|
| 13 and above | Champions |
| 10 to 12 | Loyal Customers |
| 8 to 9 | Potential Loyalists |
| 5 to 7 | At Risk |
| Below 5 | Hibernating |
| No orders | No Purchase |

## Key DAX Measures

```DAX
-- Customers whose first purchase happened in the selected month
New Customers =
CALCULATE(
    DISTINCTCOUNT(dim_customers[Customer_ID]),
    TREATAS(VALUES(Dim_Date[Month Start]), dim_customers[Cohort Month])
)

-- Customers who ordered both in this month and the previous month
Retained Customers =
VAR CurrentCustomers  = CALCULATETABLE(VALUES(fact_table[Customer_ID]))
VAR PreviousCustomers = CALCULATETABLE(VALUES(fact_table[Customer_ID]), DATEADD(Dim_Date[Date], -1, MONTH))
RETURN
COUNTROWS(INTERSECT(CurrentCustomers, PreviousCustomers))

-- Share of last month's active customers who came back
Monthly Retention Rate = DIVIDE([Retained Customers], [Previous Month Active Customers])

Monthly Churn Rate = 1 - [Monthly Retention Rate]

-- Cohort matrix: active customers in a month divided by the original cohort size
Cohort Retention Rate =
VAR CohortIndex  = SELECTEDVALUE(dim_customers[Cohort Month Index])
VAR CurrentIndex = SELECTEDVALUE(Dim_Date[Month Index])
RETURN
IF(CurrentIndex >= CohortIndex, DIVIDE([acticv_customers], [Cohort Size]))

-- Share of active customers with more than one order
repeat_customers_rate = DIVIDE([repeatcustomers], [acticv_customers], 0)

-- Days since the customer's last order, measured against the latest date in the data
Recency Days =
VAR _LastDate = [Last Purchase Date]
VAR ReferenceDate = CALCULATE(MAX(Dim_Date[Date]), REMOVEFILTERS(Dim_Date))
RETURN IF(NOT ISBLANK(_LastDate), DATEDIFF(_LastDate, ReferenceDate, DAY))

-- Core KPIs
total_orders = DISTINCTCOUNT(fact_table[Order_ID])
total_revenue = SUM(fact_table[Total_Amount])
AVG_order_value = DIVIDE([total_revenue], [total_orders])
AVG_revenue_per_customer = DIVIDE([total_revenue], [total_customers], 0)
```

```DAX
-- RFM segment (calculated column on dim_customers)
Customer Segment =
SWITCH(
    TRUE(),
    ISBLANK(dim_customers[RFM Total Score]), "No Purchase",
    dim_customers[RFM Total Score] >= 13, "Champions",
    dim_customers[RFM Total Score] >= 10, "Loyal Customers",
    dim_customers[RFM Total Score] >= 8,  "Potential Loyalists",
    dim_customers[RFM Total Score] >= 5,  "At Risk",
    "Hibernating"
)
```

## Tools Used

- Power BI Desktop (report design, PBIP project format)
- Power Query (M) for cleaning and shaping
- DAX for measures, RFM scoring, cohorts and time intelligence
- Data modeling (star schema)

## Contact

**Mahmoud Abdalrahman El-Sokary**
- LinkedIn: https://www.linkedin.com/in/mahmoud-abdalrahman-el-sokary-101982283/
- Email: mahmoudelsukary8@gmail.com
- GitHub: https://github.com/Mahmoud-Elsokary
