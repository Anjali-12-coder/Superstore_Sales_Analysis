# Superstore Sales Analysis

## Project Overview

This project analyzes the **Superstore Sales dataset** using **Python for data analysis and Power BI for interactive dashboard visualization**. The goal is to uncover insights about sales performance, profit trends, customer segments, and the impact of discounts on profitability.

---

## Tools & Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Power BI
* Jupyter Notebook

---

## Project Structure

```
SUPERSTORE_SALES_ANALYSIS
│
├── Dashboard
│   └── PowerBI_dashboard.pbix
│
├── Data
│   ├── superstore_dataset.csv
│   └── superstore_cleaned.csv
│
├── Images
│   ├── Superstore_dashboard.png
│   ├── Monthly Sales Trends.png
│   ├── Sales by Region.png
│   ├── Sales by Segment.png
│   ├── Profit by Category.png
│   ├── Profit by Subcategory.png
│   ├── Discount Vs Profit.png
│   └── Profit Margin by Discount Sale.png
│
├── Data_Analysis.ipynb
└── README.md
```

---

## Data Analysis Process

### 1. Data Cleaning

* Checked for missing values
* Converted date columns
* Created new features like:

  * Shipping days
  * Month and Year
  * Profit Margin

### 2. Exploratory Data Analysis (EDA)

Performed analysis to understand:

* Monthly sales trends
* Regional sales distribution
* Sales by customer segment
* Profit by product category
* Profit by sub-category
* Impact of discounts on profit

### 3. Dashboard Creation

The cleaned dataset was used in **Power BI** to build an interactive dashboard that highlights key business metrics.

---

## Power BI Dashboard Preview

![Dashboard](Images/Superstore_dashboard.png)

---

## Key Insights

* **West region** generates the highest sales compared to other regions.
* **Consumer segment** contributes the largest share of revenue.
* **Technology category** produces the highest overall profit.
* Higher **discount levels significantly reduce profit margins**.
* Certain **sub-categories generate losses due to heavy discounts**.

---

## Project Workflow

1. Load dataset using Python
2. Clean and preprocess data
3. Perform exploratory data analysis
4. Export cleaned dataset
5. Build interactive Power BI dashboard
6. Generate business insights

---

## Author 
Anjali M N
Data Analyst Project using Python & Power BI
