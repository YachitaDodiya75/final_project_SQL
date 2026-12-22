
## 📌 About The Project

**Data Transformer** is a SQL-based database management and data analysis project developed using MySQL.

This project focuses on managing customer information, tracking orders, analyzing employee records, and transforming data into meaningful information using SQL queries.

It demonstrates practical applications of SQL concepts, including joins, subqueries, aggregate functions, date functions, string functions, window functions, and conditional statements.

## 🎯 Project Objectives

- Create and manage relational databases.
- Store customer, order, and employee information.
- Retrieve data using SQL queries.
- Perform data transformation and analysis.
- Apply different types of SQL JOIN operations.
- Generate useful insights using SQL functions.

## 🗄️ Database Structure

The project contains three main tables:

### 1. Customers Table
Stores customer information.

| Column | Description |
|---|---|
| Customer_ID | Unique customer ID |
| First_Name | Customer first name |
| Last_Name | Customer last name |
| Email | Customer email |
| RegistrationDate | Registration date |

### 2. Orders Table
Stores customer order details.

| Column | Description |
|---|---|
| Order_ID | Unique order ID |
| Customer_ID | Customer reference |
| Order_Date | Date of order |
| TotalAmount | Total order amount |

### 3. Employees Table
Stores employee information.

| Column | Description |
|---|---|
| Employee_ID | Employee ID |
| First_Name | Employee first name |
| Last_Name | Employee last name |
| Department | Department name |
| HireDate | Joining date |
| Salary | Employee salary |

## ⚡ SQL Concepts Used

| No. | SQL Concept | Purpose |
|---|---|---|
| 01 | INNER JOIN | Matching customer and order records |
| 02 | LEFT JOIN | All customers and matching orders |
| 03 | RIGHT JOIN | All orders and matching customers |
| 04 | UNION | Combine JOIN results |
| 05 | Subqueries | Compare values with averages |
| 06 | AVG() | Calculate average values |
| 07 | YEAR() & MONTH() | Extract date information |
| 08 | DATEDIFF() | Calculate date differences |
| 09 | DATE_FORMAT() | Format dates |
| 10 | CONCAT() | Combine text values |
| 11 | REPLACE() | Replace text |
| 12 | UPPER() & LOWER() | Change text case |
| 13 | TRIM() | Remove extra spaces |
| 14 | SUM() OVER() | Calculate running totals |
| 15 | RANK() | Rank orders |
| 16 | CASE | Apply discount conditions |
| 17 | CASE | Categorize employee salaries |

## 📊 Project Features

- 👥 Customer Data Management
- 📦 Order Management
- 👨‍💻 Employee Management
- 🔗 Multiple JOIN Operations
- 📅 Date and Time Transformation
- 🔤 String Manipulation
- 📈 Running Total Calculation
- 🏆 Ranking Analysis
- 💰 Discount Calculation
- 📋 Salary Categorization

## 🛠️ Technologies Used

- **Database:** MySQL
- **Language:** SQL
- **Tool:** MySQL Workbench

## 🚀 How to Run This Project

1. Install MySQL Workbench.
2. Open the `data transformer.sql` file.
3. Connect to your MySQL server.
4. Execute the SQL script.
5. Explore the database tables.
6. Run individual queries to see the results.

## 📂 Project Structure

```text
DATA-TRANSFORMER/
│
├── 📄 data transformer.sql
│
└── 📄 README.md
```

## 📚 Learning Outcomes

Through this project, I practiced:

- Database creation and table management.
- SQL queries and data retrieval.
- Working with relational tables.
- Data transformation using built-in functions.
- Advanced SQL concepts and analytical queries.
- Extracting meaningful information from structured data.

## 🌟 Future Improvements

- Add more SQL analytical queries.
- Create interactive dashboards.
- Connect the database with Python.
- Perform advanced data analysis.
- Build a complete data analytics solution.

---

💙 Thank You 

**DATA TRANSFORMER**



<img src="https://capsule-render.vercel.app/api?type=waving&color=0:243B55,100:141E30&height=100&section=footer" width="100%" />

</div>
