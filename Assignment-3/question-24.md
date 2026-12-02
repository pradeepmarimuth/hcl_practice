# Question 24 - Filtering Employees with Multiple Checks

## Question

Show the employee name, department, years of experience, and salary for employees who work in IT, Data Science, or Engineering, have 3 to 8 years of experience, and have the letter `a` somewhere in their name.

## Answer

```sql
SELECT employee_name, department, experience_years, salary
FROM employees
WHERE department IN ('IT', 'Data Science', 'Engineering')
  AND experience_years BETWEEN 3 AND 8
  AND employee_name LIKE '%a%';
```
