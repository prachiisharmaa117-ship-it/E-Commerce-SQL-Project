# E-Commerce Sales Analysis – SQL Mini Project

## Project Overview
This project focuses on analyzing an e-commerce business dataset using SQL. The goal is to explore customer behaviour, product performance, sales revenue, and monthly business trends to generate meaningful business insights.

## Project Objectives
- Analyze overall company revenue.
- Identify the best-performing products.
- Understand customer purchasing behaviour.
- Compare revenue across different cities.
- Analyze monthly sales performance.
- Identify repeat customers and products with no sales.

## Tools & Technologies
- MySQL
- MySQL Workbench
- SQL

## Database Tables

The project contains four tables:

1. **Customers** – Stores customer information, including names and cities.
2. **Products** – Contains product details, categories, and prices.
3. **Orders** – Stores order information and order dates.
4. **Order_Details** – Contains product quantities associated with each order.

## SQL Concepts Used
- SELECT, WHERE, DISTINCT
- ORDER BY and LIMIT
- Aggregate Functions (COUNT, SUM, AVG, MIN, MAX)
- GROUP BY and HAVING
- INNER JOIN and LEFT JOIN
- Subqueries
- COALESCE
- Window Functions (ROW_NUMBER and PARTITION BY)
- Date Functions
- Data Aggregation and Business Analysis

## Business Questions Covered
- What is the total number of customers, products, and orders?
- What is the company's total revenue?
- Which product generates the highest revenue?
- What is the revenue by product category?
- Who are the highest-spending customers?
- Which customers have never placed an order?
- Which products have never been sold?
- Which city generates the highest revenue?
- Which month has the highest revenue?
- Who are the repeat customers?

## Key Business Insights

- **Total Revenue:** ₹2,65,600
- **Top Revenue-Generating Product:** Laptop – ₹1,50,000
- **Top Revenue-Generating City:** Delhi – ₹1,38,000
- **Best Revenue-Generating Month:** January – ₹1,27,000
- **Repeat Customers:** Aman and Riya, with 2 orders each
- **Average Order Value (AOV):** ₹26,560

## Project Structure

```text
E-Commerce-SQL-Project/
│
├── Ecommerce_SQL_Project.sql
└── README.md
```

## How to Run the Project

1. Download or clone this repository.
2. Open MySQL Workbench.
3. Open the `Ecommerce_SQL_Project.sql` file.
4. Execute the SQL script.
5. Explore the queries and their results.

## Dataset Note
This project uses a sample practice dataset created for SQL learning and business analysis. It does not represent real company data.

## Conclusion
This project demonstrates the practical use of SQL for analyzing e-commerce data and extracting business insights from customer, product, and sales information.
