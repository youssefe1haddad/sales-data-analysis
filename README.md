# Sales Data Analysis with Python

## Project Overview
This project analyzes sales transaction data using Python to identify revenue trends, top-performing products, regional sales performance, and key business metrics.

The goal of the project is to demonstrate basic data cleaning, transformation, KPI calculation, and visualization skills for data analysis.

## Tools Used
- Python
- Pandas
- Matplotlib
- Jupyter Notebook

## Dataset
The dataset contains sample sales transactions with the following fields:
- Order ID
- Order Date
- Customer Name
- Product
- Category
- Region
- Quantity
- Unit Price
- Payment Method

## Key Analysis Performed
- Calculated total revenue, total orders, total quantity sold, and average order value
- Analyzed monthly revenue trends
- Identified top-performing products
- Compared sales performance across regions
- Created visualizations to summarize business insights

## Key Insights
- Electronics generated the highest revenue among all product categories.
- Cairo was one of the strongest performing regions.
- Laptops and smartphones contributed significantly to total revenue.
- Monthly revenue varied based on high-value product purchases.

## Project Structure
```text
sales-data-analysis/
├── data/
│   └── sales_data.csv
├── notebooks/
│   └── sales_analysis.ipynb
├── outputs/
│   ├── monthly_revenue.png
│   ├── top_products.png
│   └── sales_by_region.png
├── README.md
└── requirements.txt