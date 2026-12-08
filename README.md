# Retail Sales Performance & Customer Analysis

**Tools:** MySQL · SQL · MySQL Workbench

A SQL portfolio project exploring retail sales performance, customer purchasing behaviour, product and category performance, geographic patterns and payment activity.

The project uses a relational database with five connected tables and a small synthetic dataset. It demonstrates how SQL can be used to answer practical business questions and prepare sales and customer performance summaries.

> **Dataset note:** The included customer, product, order and payment records are fictional demonstration data. The results are illustrative and should not be presented as findings from a real company.

## Business Questions

- What are total revenue, order volume, total customers and average order value?
- How does revenue change month by month?
- Which products and categories contribute the most sales?
- Which customers have the highest recorded spend?
- How does sales performance vary by state?
- Which payment methods account for the most transactions and payment value?
- Which customers have not placed an order?
- How can customers be grouped by total spend?

## Database Design

The SQL script creates five relational tables:

| Table | Purpose |
|---|---|
| \`customers\` | Customer profile and location details |
| \`categories\` | Product category lookup |
| \`products\` | Product, category and unit-price information |
| \`orders\` | Customer purchases, dates, quantities and order amounts |
| \`payments\` | Payment dates, methods, statuses and amounts |

Primary keys identify records. Foreign keys connect products to categories, orders to customers and products, and payments to orders.

## Analysis and KPIs

| Analysis area | What the SQL queries examine |
|---|---|
| Sales overview | Total revenue, number of orders, customer count and average order value |
| Monthly performance | Monthly order count and revenue |
| Product performance | Units sold and revenue by product |
| Category performance | Units sold, orders and revenue by category |
| Customer behaviour | Orders, items purchased and total spend by customer |
| Geographic performance | Orders, customers and revenue by state |
| Payment analysis | Transaction count and payment amount by payment method |
| Inactive customers | Customers without matching order records |
| Customer segmentation | Spend-based High Value, Medium Value and Low Value groups |

The spend-based segmentation thresholds are defined in the SQL query as:
- High Value: total spend of at least 50,000
- Medium Value: total spend of at least 20,000 and below 50,000
- Low Value: total spend below 20,000

These are demonstration thresholds for this sample project, not validated business rules.

## SQL Concepts Demonstrated

- Database and table creation
- Primary keys and foreign keys
- Multi-table \`INNER JOIN\` operations
- \`LEFT JOIN\` for identifying customers without orders
- Aggregations using \`SUM\`, \`COUNT\` and \`AVG\`
- \`GROUP BY\` and \`ORDER BY\`
- Monthly grouping with \`DATE_FORMAT\`
- Conditional categorisation using \`CASE\`
- KPI calculations and business-oriented query design

## Project Documentation

- [Retail Sales SQL Project Report (PDF)](documentation/SQL_Retail_sales_Ashiba.pdf) — supporting report covering the project objective, SQL analysis and findings.

## Repository Contents

- \`retail_sales_analysis.sql\` — database schema, fictional seed data and analysis queries.

## Run the Project

1. Install MySQL Server and MySQL Workbench.
2. Open \`retail_sales_analysis.sql\` in MySQL Workbench.
3. Execute the script from the beginning to create the database, tables, relationships, sample records and queries.
4. Review each result set and relate it to the business question in the SQL comments.

## Interpretation and Limitations

- The sample dataset is intentionally small and synthetic.
- Revenue and customer-segment outputs are examples for demonstrating SQL, not real business performance.
- The segmentation thresholds should be reviewed and adapted before applying this approach to an actual business.
- A future improvement would be to add a data dictionary, refreshed query-result screenshots and a documented real-world dataset source if one is used.

## Author

**Ashiba B** · SQL · MySQL · Data Analytics

[LinkedIn](https://www.linkedin.com/in/ashiba-data-analyst) · [GitHub](https://github.com/ash-sheik)
