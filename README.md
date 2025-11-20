# SQL Developer Internship - Task 5: SQL Joins (Inner, Left, Right, Full)

## 🎯 Objective

To demonstrate mastery in combining data from multiple tables using the four main types of SQL Joins.

---

## ✅ Key Concepts Demonstrated

The submitted queries successfully join the `Customers` and `Orders` tables, illustrating the following join behaviors:

* **INNER JOIN:** Returns only the matching rows (customers who have placed orders).
* **LEFT JOIN:** Returns all rows from the left table (`Customers`) and the matched rows from the right table (`Orders`). Unmatched orders show NULLs.
* **RIGHT JOIN:** Returns all rows from the right table (`Orders`) and the matched rows from the left table (`Customers`).
* **FULL OUTER JOIN:** Conceptual demonstration provided via the standard `LEFT JOIN UNION RIGHT JOIN` workaround, showing all records from both tables.
* **Relationships:** Joined tables using the Foreign Key constraint (`C.customer_id = O.customer_id`).

