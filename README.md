# E-Commerce Customer Analysis Dashboard – Power BI

## Project Overview
This project focuses on analyzing E-commerce sales, customer purchasing behavior, product performance, and revenue using Microsoft Power BI.

An interactive dashboard is developed using three tables: Customers, Products, and Orders.

## Tools & Technologies
- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- CSV Dataset

## Dataset Description

### 1. Customers Table
- customer_id
- customer_name
- gender
- age
- city
- signup_date

### 2. Products Table
- product_id
- product_name
- category
- price

### 3. Orders Table
- order_id
- customer_id
- product_id
- order_date
- quantity
- amount
- payment_method

## Data Model and Relationships

The Power BI data model contains three tables:

- Customers (1) → Orders (*)
- Products (1) → Orders (*)

Relationships are created using:
- customers[customer_id] = orders[customer_id]
- products[product_id] = orders[product_id]

Cross-filter direction: Single

## Data Cleaning – Power Query
- Imported three CSV files.
- Checked and corrected column data types.
- Converted date columns into Date format.
- Checked missing and duplicate values.
- Applied changes using Close & Apply.

## DAX Measures

### Basic Measures

dax
Total Revenue =
SUM(orders[amount])

Total Orders =
DISTINCTCOUNT(orders[order_id])

Total Customers =
DISTINCTCOUNT(orders[customer_id])

Total Quantity =
SUM(orders[quantity])

Total Products =
DISTINCTCOUNT(products[product_id])


### Additional Measures

dax
Average Order Value =
DIVIDE([Total Revenue], [Total Orders], 0)

Revenue Per Customer =
DIVIDE([Total Revenue], [Total Customers], 0)

Average Selling Price =
DIVIDE([Total Revenue], [Total Quantity], 0)

Repeat Customers =
COUNTROWS(
    FILTER(
        VALUES(orders[customer_id]),
        CALCULATE(
            DISTINCTCOUNT(orders[order_id])
        ) > 1
    )
)


## Dashboard Pages

### Page 1 – Sales Overview
- Total Revenue
- Total Orders
- Total Customers
- Total Quantity
- Monthly Revenue
- Category-wise Revenue
- City-wise Revenue
- Payment Method Analysis

### Page 2 – Customer Analysis
- Customer-wise Revenue
- Customers by City
- Gender-wise Customer Analysis
- Age-wise Customer Analysis
- Repeat Customer Analysis

### Page 3 – Product Analysis
- Product-wise Revenue
- Category-wise Revenue
- Product Quantity Analysis
- Average Selling Price

## Interactive Filters (Slicers)
- Order Date
- City
- Gender
- Product Category
- Payment Method

## Key Learning Outcomes
- Connecting multiple CSV tables in Power BI.
- Creating table relationships.
- Data cleaning using Power Query.
- Writing DAX measures.
- Developing interactive dashboards.
- Analyzing sales and customer performance.

## Project Files

text
powerbi/
├── Ecommerce_Customer_Dashboard.pbix
└── README.md


## Dashboard Screenshot

Add your Power BI dashboard screenshot here after completing the report.

Example:



## Author
Vijay Sonpure

## Project Type
Data Analytics Mini Project
