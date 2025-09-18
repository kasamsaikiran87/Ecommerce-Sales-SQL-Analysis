# E-commerce Sales Analysis

## Project Overview
This project performs a comprehensive analysis of an e-commerce sales dataset using **MySQL**. The dataset, `ecommerce_sales.csv`, contains transactional-level data including orders, customers, products, regions, and payment methods. The goal of this project is to extract actionable insights related to revenue, top products, customer behavior, and regional performance.

---

## Dataset
**File:** `ecommerce_sales.csv`

**Columns:**
- `OrderID` : Unique identifier for each order  
- `OrderDate` : Date of the order  
- `CustomerID` : Unique identifier for each customer  
- `CustomerName` : Customer name  
- `ProductID` : Unique product identifier  
- `ProductName` : Name of the product  
- `Category` : Product category  
- `Quantity` : Quantity purchased  
- `UnitPrice` : Price per unit  
- `TotalAmount` : Total revenue from the order (Quantity × UnitPrice)  
- `Region` : Geographical region of the customer  
- `PaymentMethod` : Payment method used for the order  

---

## SQL Script
The SQL script `ecommerce_sales_analysis.sql` performs the following analyses:

1. **Total Revenue**  
2. **Revenue by Year and Month**  
3. **Top 10 Products by Revenue**  
4. **Top 10 Customers by Lifetime Value**  
5. **Monthly Average Order Value (AOV)**  
6. **Repeat Customers Analysis**  
7. **Region-wise Revenue and Share**  
8. **Payment Method Trends**  
9. **Year-over-Year Revenue Growth**  
10. **Customer Cohort Analysis**  
11. **Top Products per Region**  
12. **Orders and Revenue by Day of Week**

---

## Setup Instructions

1. **Create Database**
```sql
CREATE DATABASE ecommerce;
USE ecommerce;
```

2. **Create Table**
```sql
CREATE TABLE ecommerce_sales_large (
  OrderID BIGINT PRIMARY KEY,
  OrderDate DATE,
  CustomerID VARCHAR(20),
  CustomerName VARCHAR(100),
  ProductID VARCHAR(20),
  ProductName VARCHAR(255),
  Category VARCHAR(100),
  Quantity INT,
  UnitPrice DECIMAL(10,2),
  TotalAmount DECIMAL(12,2),
  Region VARCHAR(50),
  PaymentMethod VARCHAR(50)
);
```

3. **Load Data from CSV**
```sql
LOAD DATA INFILE 'path/to/ecommerce_sales.csv'
INTO TABLE ecommerce_sales_large
FIELDS TERMINATED BY ','
ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 ROWS;
```

4. **Run Analysis Queries**  
Execute the SQL script `ecommerce_sales_analysis.sql` to generate insights.

---

## Insights
This project allows stakeholders to:
- Understand overall revenue trends  
- Identify top-performing products and customers  
- Analyze repeat customer behavior  
- Assess regional and payment method performance  
- Measure growth trends over time  

---

## Tools & Technologies
- **Database:** MySQL  
- **Data Format:** CSV  
- **SQL Concepts Used:** Aggregation, Window Functions, CTEs, Joins  

---

## Repository Structure
```
WalmartSalesAnalysis/
├── ecommerce_sales.csv          # Raw sales data
├── ecommerce_sales_analysis.sql # SQL analysis script
├── README.md                    # Project documentation
```

---

## Author
**Saikiran Kasam**  
Data Science Enthusiast | B.Tech Final Year | [GitHub](https://github.com/kasamsaikiran87)