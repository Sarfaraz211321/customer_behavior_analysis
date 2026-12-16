# customer_behavior_analysis
Data Analytics Project Showcasing Customer Behavior Analysis Using Python, Sql and Power Bi

# Overview

Retail businesses need to understand customer behavior to improve sales, marketing and customer retention. This project answers business questions such as:

- Which product categories and items generate the most revenue?
- How do season, location, age and gender affect spending?
- Do subscribers spend more than non-subscribers?
- How much do discounts and promo codes influence purchases?
- Which payment methods and shipping types do customers prefer?

# Dataset

| Detail | Value |
|---|---|
| File | `customer_shopping_behavior.csv` |
| Records | 3,900 customer transactions |
| Columns | 18 |
| Missing values | 37 (in `Review Rating`) |

**Main columns:** Customer ID, Age, Gender, Item Purchased, Category, Purchase Amount (USD), Location, Size, Color, Season, Review Rating, Subscription Status, Shipping Type, Discount Applied, Promo Code Used, Previous Purchases, Payment Method, Frequency of Purchases.

# Tools & Technologies

| Purpose | Tool |
|---|---|
| Data loading & EDA | Python (Pandas, NumPy, Matplotlib, Seaborn), Jupyter Notebook |
| Data cleaning | Microsoft Excel (Power Query) |
| Querying & analysis | MySQL |
| Dashboard | Power BI |
| Presentation | Gamma (AI presentation tool) |

# Project Steps

1. **Load the dataset in Python** – Read the CSV file with Pandas and check its shape, data types and first rows.
2. **Exploratory Data Analysis (EDA)** – Review summary statistics, missing values, duplicates, and the distribution of age, purchase amount and ratings. Compare spending across categories, seasons and customer groups.
3. **Clean the data** – Treat the 37 missing review ratings, fix data types, standardize column names and validate the records using Excel Power Query.
4. **Run SQL queries in MySQL** – Load the cleaned data into a MySQL database and write queries (aggregate functions, `GROUP BY`, `CASE` statements) to answer business questions, for example:
   - Revenue by category, season and location
   - Subscriber vs non-subscriber spending
   - Impact of discounts and promo codes
   - Top-selling items and most-used payment methods
5. **Build the Power BI dashboard** – Create KPI cards, charts and slicers to explore the data interactively.
6. **Create the report** – Document the process, findings and business recommendations.
7. **Make the presentation** – Build a short presentation of the findings using Gamma.

## Dashboard

![Power BI Dashboard](images/dashboard.png)

The dashboard includes KPI cards (total revenue, average purchase amount, average review rating) and visuals by category, season, location, age group, gender and subscription status, with slicers for interactive filtering.

## Key Results

- **Total revenue:** $233,081 from 3,900 transactions
- **Average purchase amount:** $59.76
- **Average review rating:** 3.75 out of 5
- **Top category:** Clothing, with about 44.7% of revenue, followed by Accessories (31.8%), Footwear (15.5%) and Outerwear (7.9%)
- **Customers:** about 68% of revenue comes from male customers
- **Subscriptions:** 27% of customers are subscribers; their average spend ($59.49) is almost the same as non-subscribers ($59.87)
- **Discounts:** 43% of purchases used a discount
- **Seasons:** spending is fairly even across seasons, with Fall slightly the highest ($60,018)

**Business recommendations**
- Focus marketing and stock on Clothing and Accessories.
- Improve the subscription program, since subscribers do not spend more yet.
- Target female customers with new campaigns to grow their share of revenue.

## How to Run

**1. Clone the repository**
```bash
git clone https://github.com/<your-username>/customer-shopping-behavior-analysis.git
cd customer-shopping-behavior-analysis
```

**2. Install Python libraries**
```bash
pip install pandas numpy matplotlib seaborn jupyter
```

**3. Run the EDA notebook**
```bash
jupyter notebook notebooks/eda.ipynb
```

**4. Run the SQL queries**
- Open MySQL Workbench and create a database: `CREATE DATABASE shopping_db;`
- Import the cleaned CSV from the `data/` folder into a table.
- Open and run `sql/queries.sql`.

**5. Open the dashboard**
- Install Power BI Desktop and open `dashboard/customer_shopping_dashboard.pbix`.

## Project Structure

```
customer-shopping-behavior-analysis/
├── data/            # raw and cleaned dataset
├── notebooks/       # Python EDA notebook
├── sql/             # MySQL queries
├── dashboard/       # Power BI (.pbix) file
├── images/          # dashboard screenshots
├── report/          # project report
├── presentation/    # Gamma presentation (PDF/PPT)
└── README.md
```

## Author

**Md Sarfaraz Khan**
B.Tech in Computer Science and Engineering | Aspiring Data Analyst

- LinkedIn: [linkedin.com/in/mohd-sarfaraz-khan-0724962a6](https://linkedin.com/in/mohd-sarfaraz-khan-0724962a6)
- GitHub: [github.com/Sarfaraz211381](https://github.com/Sarfaraz211381)
