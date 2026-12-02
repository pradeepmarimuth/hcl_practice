# Question 36 - INNER JOIN

## Question

`employees` stores `employee_name` and `department_id`, while `departments` has `department_id` and `department_name`. Write an `INNER JOIN` query to pair each employee with their department name.

## Answer

```sql
SELECT e.employee_name, d.department_name
FROM employees e
INNER JOIN departments d
  ON e.department_id = d.department_id;
```
