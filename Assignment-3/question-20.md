# Question 20 - Salary Filter by Department

## Question

Fetch the name, department, and salary of employees in `IT` or `Finance` earning between 50,000 and 80,000.

## Answer

```sql
SELECT employee_name, department, salary
FROM employees
WHERE department IN ('IT', 'Finance')
  AND salary BETWEEN 50000 AND 80000;
```
