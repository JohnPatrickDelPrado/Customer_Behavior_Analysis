# 📊 Customer Shopping Behavior Analysis

## 📌 Overview
This project demonstrates a complete data analytics workflow — from loading raw data in Python to building an interactive Power BI dashboard. The goal was to analyze customer shopping behavior, uncover purchasing patterns, and present actionable insights.

Pipeline: Python (EDA & Cleaning) → PostgreSQL (SQL Analysis) → Power BI (Dashboard)

## 📂 Dataset
Source: customer_shopping_behavior.csv

Size: 3900 rows × 18 columns

Description: Customer purchase records including demographics, product details, purchase amounts, and transaction preferences.

Key Fields: Customer ID, Age, Gender, Item Purchased, Category, Purchase Amount (USD), Location, Size, Color, Season, Review Rating, Subscription Status, Shipping Type, Discount Applied, Promo Code Used, Previous Purchases, Payment Method, Frequency of Purchases

## 🛠️ Tools & Technologies
Python: Pandas, SQLAlchemy

Database: PostgreSQL

Visualization: Microsoft Power BI

Other: Jupyter Notebook, Git

## 🚀 Project Steps
### 1. Data Loading & EDA
Loaded the dataset into Python using Pandas.

Inspected data types, distributions, and summary statistics.

### 2. Data Cleaning
Handled missing values in Review Rating using median imputation.

Removed duplicates and corrected data types.

Engineered new features such as Age Group for deeper analysis.

### 3. SQL Analysis (PostgreSQL)
Loaded the cleaned data into a PostgreSQL database.

Ran SQL queries to answer business questions

### 4. Dashboard Creation (Power BI)
Connected Power BI to PostgreSQL.

Built an interactive dashboard with KPIs, filters, and charts.

## 📈 Dashboard
The final dashboard provides a clear view of customer shopping behavior.

Key Metrics: Number of Customers, Average Review Rating, Average Purchased Amount

Visuals: Clustered Bar charts, Donut charts, Column charts

Filters: Subscription status, Gender, Category, Shipping Type

## ⚙️ How to Run
1. Clone this repository.

2. Open the Jupyter Notebook to view the Python cleaning and EDA steps.

3. Run the SQL script in PostgreSQL.

4. Open the .pbix file in Power BI Desktop to view the dashboard.
