# Question 41 - GROUP BY, AVG and HAVING

## Question

List the departments where the average employee salary is over 60,000, showing the department and its average salary rounded to two decimal places.

## Answer

```sql
SELECT department,
       CAST(AVG(salary) AS DECIMAL(12, 2)) AS average_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > 60000;
```
