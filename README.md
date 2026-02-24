# 📊 Task 7 – Basic Sales Summary Using SQLite & Python

## 🎯 Objective
Use SQL inside Python to calculate total quantity sold and total revenue, then display the results using print statements and a simple bar chart.


## 🛠 Tools Used
- Python
- SQLite (sqlite3)
- Pandas
- Matplotlib
- Jupyter Notebook


## 📂 Dataset
Created a SQLite database file named `sales_data.db` containing one table:

### Table: sales
Columns:
- id
- product
- quantity
- price

Sample data was inserted using Python.


## 📈 SQL Query Used

```sql
SELECT 
    product,
    SUM(quantity) AS total_qty,
    SUM(quantity * price) AS revenue
FROM sales
GROUP BY product;
