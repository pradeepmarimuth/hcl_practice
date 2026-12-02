# Question 39 - GROUP BY, COUNT and HAVING

## Question

Which departments have more than 2 employees? Display the department name and employee count.

## Answer

```sql
SELECT department, COUNT(*) AS employee_count
FROM employees
GROUP BY department
HAVING COUNT(*) > 2;
```
