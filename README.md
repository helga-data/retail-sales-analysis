# Retail Sales Analysis

A 3-page interactive Power BI report analyzing the performance of a retail store chain.

## 1. Data Source

* **Kaggle Dataset:** [Retail Sales Dataset](https://www.kaggle.com/datasets/buharishehu/retail-sales-dataset)
* A synthetic dataset simulating a retail business environment, capturing customer purchases across multiple stores and product categories. Designed for practicing data modeling, DAX calculations, and dashboard creation in Power BI.
* Includes 4 tables: `Transactions`, `Customers`, `Products`, and `Stores`.

## 2. Business Questions

* Which products and categories drive the most sales and profit?
* What is the trend of sales over time (monthly/quarterly/yearly)?
* Which stores or regions perform best?
* How do customer demographics (age, gender, city) influence sales?
* What is the average order value and customer lifetime value?
* How do discounts affect revenue?

## 3. Report Structure

### 1. Executive Overview

* **Answers:** What is the trend of sales over time? Which stores/regions perform best? What is AOV?
* **Top KPIs:** Total Revenue, Total Profit, Total Transactions, Average Transaction Value
* **Visuals:**
  * Line chart showing revenue and profit trends
  * Combo chart showing regional revenue vs. profit margin
  * Matrix with quarterly performance summary

### 2. Revenue, Profit & Discount Impact

* **Answers:** Which products/categories drive the most sales and profit? How do discounts affect revenue?
* **Top KPIs:** Total Profit, Top Category, Highest Margin Category, Avg Discount %
* **Visuals:**
  * Clustered bar chart showing revenue and profit broken down by category
  * Scatter plot showing the relationship between average discount % and profit at the sub-category level
  * Matrix summarizing performance at the category and product level

### 3. Customer Insights | Demographics & Lifetime Value

* **Answers:** How do customer demographics (age, gender, city) influence sales? What is Customer Lifetime Value?
* **Top KPIs:** Total Customers, Simple Customer Lifetime Value, Average Transactions / Customer, Average Transaction Value
* **Visuals:**
  * Column chart showing sales by age group
  * Bar chart showing sales by gender
  * Bar chart showing top 10 cities by revenue
  * Customer demographic performance matrix

*All pages include key insights and recommendations.*

![Page 1 - Executive Overview](image_page1) ![Page 2 - Revenue, Profit & Discount Impact](image_page2) ![Page 3 - Customer Insights](image_page3)

## 4. Key Insights

* **Sales Trend Over Time:** Monthly revenue remained steady between **\~\$0.5M** and **\$0.7M**, peaking in **April 2025**. Full-quarter revenue grew from **\$1.80M** (`2023 Q4`) to a peak of **\$2.02M** (`2025 Q2`), driven by higher transaction volume (**658**). *(Partial first/last months are excluded from the trend line; `2023 Q3` and `2025 Q3` are partial quarters.)*
* **Top-Performing Regions:** **East** leads revenue at **\~\$5.6M** (nearly double West, North, or South). However, **West** delivers the highest profitability at **27.53%** profit margin, outperforming **East** (**26.75%**), **North** (**26.54%**), and **South** (**26.17%**).
* **Transaction Value:** Overall **Average Transaction Value** is **\$2,860** across **5,000** transactions, reaching a full-quarter peak of **\$3,071.18** in `2025 Q2`. **Median Transaction Value** is **\$2,156**, indicating high-ticket orders pull the average upward.
* **Category & Sub-Category Performance:** **Electronics** generates the most revenue (**\$6.32M**), while **Fashion** slightly leads total profit (**\$1.66M** vs. **\$1.63M**) thanks to a stronger margin (**26.64%** vs. **25.84%**). **Groceries** is the smallest category by revenue (**\$1.75M**) but delivers the highest profit margin (**30.44%**). At the sub-category level, **Smartphones** lead total profit.
* **Discount Impact on Revenue & Profit:** Average discounting is narrow across categories. Across sub-categories, higher discounts do not automatically erode profit or revenue—**Smartphones** lead profit despite **\~7.9%** avg discount, while **Snacks** carry the steepest discount (**\~8.5%**) with lower total profit.
* **Age:** Core 10-year cohorts (**35–64**) are evenly sized (**38** customers each) and generate **\$2.7M–\$2.8M**, with **55–64** leading; splitting `55+` removed a bucketing spike.
* **Gender:** Revenue tracks headcount (**Male:** **\$8.1M** / **56.5%**; **Female:** **\$6.2M** / **43.5%**), showing similar spend per buyer.
* **City:** Low concentration risk across **200** cities; top 10 sit between **\$97K** and **\$117K** (**Lake Dawn** leads at **\~0.8%**).
* **Simple Customer Lifetime Value:** Averages **\$71,510**, peaking in **55–64** (**\$74,283**) and dipping in **65+** (**\$67,567**), driven mainly by **Average Transaction Value** differences (**\$2,925** vs. **\$2,758**).

## 5. Recommendations

* Audit product mix and discounting in the **West** region and apply those practices to **East** to lift overall profit margins.
* Investigate store-level capacity and local demand in **West**, **North**, and **South** to reduce over-reliance on **East**.
* Audit whether the **8.5%** discount on **Snacks** and the **\$1.17M** total discount pool are actually driving incremental volume, or simply compressing margins.
* Test cross-sell bundles or visibility boosts for **Groceries** to grow share in a category already operating above **30%** margin.
* Prioritize retention in **55–64** to protect the highest-value cohort and test replicating their high-ticket product mix with **35–54** shoppers.
* Lift value in the **65+** age group and grow headcount in the **18–34** cohort.

## 6. Technical

### 1. Data Cleaning and Preparation

* Verified column headers and data types
* Checked for duplicate IDs
* Checked for nulls/blanks in ID columns
* Inspected negative or zero values
* Standardized text casing and checked for whitespace
* Verified orphan foreign keys
* Replaced values in the `Gender` column (`M` → `Male`, `F` → `Female`) for better readability on visuals

### 2. Calculated Columns

* **Age**
* **Age Group:** Initially created five brackets (`18–24`, `25–34`, `35–44`, `45–54`, `55+`), where `55+` spanned 18 years (ages 55–72) and artificially inflated headcount and total revenue compared to 10-year cohorts. Split into `55–64` and `65+` (`18–24`, `25–34`, `35–44`, `45–54`, `55–64`, `65+`) for an apples-to-apples demographic comparison.

### 3. Sorting Fixes

* Applied sort-by-column fixes for **Month** and **Quarter** text fields so they sort chronologically.

### 4. DAX Measures (Dedicated Measures Table)

All measures are stored in a separate, unconnected `Measures Table`:

* `% of Female Customers`, `% of Male Customers`
* `Average Order per Customer`, `Average Transaction Value`, `Average Units per Customer`
* `Avg Discount %`
* `Median Transaction Value`, `Median Transactions per Customer`
* `Nb of Female Customers`, `Nb of Male Customers`
* `Profit Margin %`
* `Revenue Past Year`, `Revenue YTD`
* `Simple Customer Lifetime Value`
* `Total Cost`, `Total Customers`, `Total Discount Amount`, `Total Profit`, `Total Quantity Sold`, `Total Revenue`, `Total Transactions`
* `Units Per Transaction`

### 5. Dedicated Date Table

Marked as a date table:

```dax
Date = 
VAR MinDate = YEAR(MIN('Sales'[OrderDate]))
VAR MaxDate = YEAR(MAX('Sales'[OrderDate]))
RETURN
ADDCOLUMNS(
    CALENDAR(DATE(MinDate, 1, 1), DATE(MaxDate, 12, 31)),
    "Year", YEAR([Date]),
    "Quarter Number", QUARTER([Date]),
    "Quarter", "Q" & QUARTER([Date]),
    "Year-Quarter", YEAR([Date]) & " Q" & QUARTER([Date]),
    "Month Number", MONTH([Date]),
    "Month Name", FORMAT([Date], "MMM"),
    "Month Full", FORMAT([Date], "MMMM"),
    "Year-Month", FORMAT([Date], "YYYY-MM")
)
```

### 6. Data Modeling

* **Star Schema:** Centered on `Transactions` (fact table, 1 row per line item) connected to `Customers`, `Products`, `Stores`, and a dedicated DAX `Date` table.
* **Relationships:** All relationships are `1:*` (one-to-many) with single-direction filtering from Dimensions to Fact.
* **Key Hygiene:** Foreign keys in `Sales` are hidden from Report View to prevent slicing errors.
* Measures are kept in a separate, unconnected `Measures Table`.

![Star Schema](star_schema_image)

### 7. Rationale for the Selection of Visuals

* *\[Add visual selection notes here if desired\]*