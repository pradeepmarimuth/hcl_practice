# Question 38 - GROUP BY and COUNT

## Question

Get the headcount for each department from the `employees` table.

## Answer

```sql
SELECT department, COUNT(*) AS employee_count
FROM employees
GROUP BY department;
```
