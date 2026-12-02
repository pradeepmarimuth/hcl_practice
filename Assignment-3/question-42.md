# Question 42 - RIGHT JOIN

## Question

Display every department and its employees, including departments that don't have anyone assigned yet. Use a `RIGHT JOIN` between `employees` and `departments` on `department_id`.

## Answer

```sql
SELECT e.employee_name, d.department_name
FROM employees e
RIGHT JOIN departments d
  ON e.department_id = d.department_id;
```

Any department with no employees will show `NULL` in `employee_name`.
