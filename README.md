# UrbanMart Retail — SQL Analytics Project

End-to-end SQL analytics project on a fictional Indian retail chain (UrbanMart), covering 6,000+ transactions across 90 SKUs, 9 cities, and 6 product categories. Built in MySQL Workbench.

## 📁 Project Structure

| File | Description |
|---|---|
| `schema_and_load.sql` | Database schema (2 tables) + CSV load instructions |
| `products.csv` | Product master data (90 rows) |
| `sales_transactions.csv` | Transaction-level sales data (6,000 rows) |
| `aniket_urbanmart_solutions.sql` | 25 SQL queries — Beginner, Intermediate, Advanced |
| `UrbanMart_Insight_Report.docx` | Business insight report summarizing key findings |

## 🗂 Data Model

Two related tables:
- **products** — SKU master (category, brand, cost/selling price, stock levels)
- **sales_transactions** — one row per line-item sale, linked to `products` via `product_id`

## 🛠 Skills Demonstrated

- **Beginner:** SELECT, WHERE, ORDER BY, DISTINCT
- **Intermediate:** JOINs, GROUP BY, HAVING, aggregate functions (SUM, AVG, COUNT)
- **Advanced:** CTEs, Window Functions (RANK, ROW_NUMBER, LAG), correlated subqueries, CASE-based segmentation

## 📊 Key Insights

- Electronics is the top revenue category (33.9% of total revenue)
- UPI is the dominant payment channel (39.8% of transactions)
- Pune and Mumbai lead all store cities in revenue and customer count
- Revenue jumps sharply in the Oct–Dec festive period (December MoM growth: 39.4%)
- Only 1 of 90 SKUs is currently below its reorder level

Full analysis in `UrbanMart_Insight_Report.docx`.

## ▶️ How to Run

1. Open `schema_and_load.sql` in MySQL Workbench and run the `CREATE DATABASE`/`CREATE TABLE` statements.
2. Use the Table Data Import Wizard to load `products.csv` and `sales_transactions.csv`.
3. Run the queries in `aniket_urbanmart_solutions.sql`.

---
**Author:** Aniket Kalushe
