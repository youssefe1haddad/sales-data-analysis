# Sales Data Analysis with Python

## Project Overview

This project analyzes sales transaction data using Python to identify revenue trends, top-performing products, regional performance, product category performance, and customer payment behavior.

The goal of this project is to demonstrate basic data cleaning, data transformation, KPI calculation, and data visualization skills for data analysis.

## Tools Used

- Python
- Pandas
- Matplotlib
- Excel
- Jupyter Notebook

## Dataset

The dataset contains sample sales transaction records with the following columns:

- Order ID
- Order Date
- Customer Name
- Product
- Category
- Region
- Quantity
- Unit Price
- Payment Method

A new column, `Total Sales`, was created by multiplying `Quantity` by `Unit Price`.

## Key Questions Answered

- What is the total revenue?
- What is the total number of orders?
- What is the average order value?
- Which months generated the highest revenue?
- Which products generated the most revenue?
- Which product categories performed best?
- Which regions generated the most sales?
- Which payment methods were used most frequently?

## Key Metrics

- Total Revenue
- Total Orders
- Total Quantity Sold
- Average Order Value

## Key Findings

- Electronics generated the highest revenue among all product categories.
- Laptops and smartphones were among the strongest contributors to total revenue.
- Cairo showed strong regional sales performance.
- Monthly revenue changed depending on high-value product purchases.
- Credit card and cash were commonly used payment methods.

## Visualizations

### Monthly Revenue Trend

![Monthly Revenue Trend](outputs/monthly_revenue.png)

### Revenue by Product

![Revenue by Product](outputs/revenue_by_product.png)

### Revenue by Category

![Revenue by Category](outputs/revenue_by_category.png)

### Revenue by Region

![Revenue by Region](outputs/revenue_by_region.png)

### Orders by Payment Method

![Orders by Payment Method](outputs/orders_by_payment_method.png)

## Project Structure

```text
sales-data-analysis/
├── data/
│   └── sales_data.csv
├── notebooks/
│   └── sales_analysis.ipynb
├── outputs/
│   ├── monthly_revenue.png
│   ├── revenue_by_product.png
│   ├── revenue_by_category.png
│   ├── revenue_by_region.png
│   └── orders_by_payment_method.png
├── README.md
├── requirements.txt
└── .gitignore