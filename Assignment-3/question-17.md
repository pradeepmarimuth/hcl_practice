# Question 17 - Employees in IT and Finance

## Question

Pull the name, department, and salary for all employees who work in either the `IT` or `Finance` department.

## Answer

```sql
SELECT employee_name, department, salary
FROM employees
WHERE department IN ('IT', 'Finance');
```
