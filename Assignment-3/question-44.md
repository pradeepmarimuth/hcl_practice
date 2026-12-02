# Question 44 - INNER JOIN, GROUP BY, SUM and HAVING

## Question

Join `employees`, `departments`, and `sales` to find total sales per department. Keep only departments whose sales add up to more than 50,000, formatted to two decimal places.

## Answer

```sql
SELECT d.department_name,
       CAST(SUM(s.amount) AS DECIMAL(12, 2)) AS total_sales
FROM departments d
INNER JOIN employees e
  ON d.department_id = e.department_id
INNER JOIN sales s
  ON e.employee_id = s.employee_id
GROUP BY d.department_id, d.department_name
HAVING SUM(s.amount) > 50000;
```
