# Question 13 - Employee Salary Records

## Question

Insert these employees into the `employees` table (`employee_id`, `employee_name`, `department`, `salary`):

| employee_id | employee_name | department | salary |
|---:|---|---|---:|
| 301 | Meena Krishnan | HR | 42000.00 |
| 302 | Rahul Kumar | IT | 58000.00 |
| 303 | Divya Raj | Finance | 51000.00 |

## Answer

```sql
INSERT INTO employees (employee_id, employee_name, department, salary)
VALUES
  (301, 'Meena Krishnan', 'HR', 42000.00),
  (302, 'Rahul Kumar', 'IT', 58000.00),
  (303, 'Divya Raj', 'Finance', 51000.00);
```
