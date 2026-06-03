Chocolate Sales SQL Analysis
Project Overview
This project explores a chocolate sales dataset using SQL Server to uncover insights related to revenue, product performance, customer behavior, and store performance. It demonstrates how raw transactional data can be cleaned, structured, and analyzed to support business decision-making.

Objective
The main objectives of this project are:
Clean and validate raw sales data
Establish relationships between tables using foreign keys
Analyze sales performance across products, customers, and stores
Generate actionable business insights using SQL queries

Tools Used
SQL Server (SSMS)
SQL (Data Analysis & Querying)

Dataset Description
The dataset consists of four main tables:
Sales – transaction-level sales records
Products – product details including category, brand, and cocoa percentage
Customers – customer demographics and loyalty status
Stores – store locations and attributes

Data Cleaning & Preparation
Key data preparation steps included:
Standardizing data types across tables
Identifying and removing invalid product IDs
Checking referential integrity between tables
Establishing primary and foreign key relationships

🔗 Data Model
Relationships were established using:
Sales ↔ Products (Product_ID)
Sales ↔ Customers (Customer_ID)
Sales ↔ Stores (Store_ID)

Key Business Analysis
The following analyses were performed:
Total revenue and profit analysis
Product and brand performance
Customer segmentation (loyal vs non-loyal customers)
Store and country-level sales performance
Category-wise product distribution
Discount impact on sales

Key Insights
Certain product categories generated significantly higher sales volumes
Loyal customers contributed a large share of total revenue
Specific stores and countries outperformed others in total sales
Data cleaning improved dataset accuracy by removing invalid product records
