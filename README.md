# Customer Shopping Behavior Analysis

## Overview

This project analyzes customer shopping behavior using transactional data to uncover insights into spending patterns, customer segmentation, product preferences, and subscription trends.

The goal is to transform raw data into actionable insights using Python, SQL, and Power BI, enabling data-driven business decision-making.

## Dataset

* Total Records: 3,900 transactions 
* Features: 18 columns including:

  * Customer demographics (Age, Gender, Location, Subscription Status)
  * Purchase details (Item, Category, Amount, Season, Size, Color)
  * Behavioral metrics (Discount usage, Purchase frequency, Ratings, Shipping type)
  * Missing Values: 37 entries in the *Review Rating* column handled during preprocessing 

## Tools & Technologies

* **Python (Pandas, NumPy)** – Data cleaning and preprocessing
* **Matplotlib / Seaborn** – Exploratory Data Analysis (EDA)
* **PostgreSQL** – Business query analysis
* **Power BI** – Interactive dashboard creation

## Steps

### 1. Data Loading & Exploration

* Imported dataset using Pandas
* Performed structural checks using '.info()' and statistical summaries using '.describe()'

### 2. Data Cleaning & Feature Engineering

* Handled missing values in *Review Rating* using category-wise median imputation
* Standardized column names for consistency
* Created new features:

  * 'age_group' (customer segmentation)
  * 'purchase_frequency_days'
  * Removed redundant columns (e.g., promo code usage)

### 3. SQL Analysis (PostgreSQL)

Performed business-focused queries to extract insights:

* Revenue comparison by gender
* Identification of high-spending discount users
* Top-rated products analysis
* Shipping type vs purchase behavior
* Subscriber vs non-subscriber revenue comparison
* Customer segmentation (New, Returning, Loyal)
* Revenue contribution by age group

## Dashboard

An interactive Power BI dashboard was developed to visualize key metrics and trends.

**Key Highlights:**

* Total Customers: 3.9K
* Average Purchase Amount: $59.76
* Average Rating: 3.75 

**Features:**

* KPI cards for quick insights
* Category-wise revenue and sales analysis
* Subscription-based segmentation
* Age group-based revenue visualization
* Dynamic filters (Category, Gender, Shipping Type)

## Results & Insights

* Male customers generated significantly higher revenue compared to female customers
* Certain products (e.g., gloves, sandals, boots) showed higher average ratings
* Discount usage does not always reduce revenue—high-spending discount users exist
* Loyal customers form the largest segment, indicating strong retention
* Young adults contribute the highest revenue among all age groups
* Express shipping users tend to have slightly higher purchase amounts 

## Business Recommendations

* Introduce targeted subscription benefits to increase adoption
* Implement loyalty programs to retain high-value customers
* Optimize discount strategies to balance revenue and profitability
* Promote top-rated and high-performing products
* Focus marketing efforts on high-revenue customer segments

## How to Run

1. Clone the repository

   ```
[   git clone ](https://github.com/rebekahdhone1-prog/customer_behavior_analysis)
   ```

2. Run Python Notebook

   * Open '.ipynb' file in Jupyter Notebook
   * Execute all cells for EDA and preprocessing

3. PostgreSQL Setup

   * Import cleaned dataset into PostgreSQL
   * Run SQL queries from '.sql' file

4. Power BI Dashboard

   * Open '.pbix' file in Power BI Desktop
   * Interact with dashboard visuals


## Conclusion

This project demonstrates an end-to-end data analytics workflow, combining data cleaning, SQL-based analysis, and visualization to deliver actionable business insights. It highlights strong analytical thinking and the ability to translate data into strategic recommendations.

