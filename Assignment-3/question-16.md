# Question 16 - Active Employees

## Question

Given the `employees` table (with `employee_id`, `employee_name`, `department`, and `status`), write a query to list the ID, name, and department of everyone whose status is `Active`.

## Answer

```sql
SELECT employee_id, employee_name, department
FROM employees
WHERE status = 'Active';
```
