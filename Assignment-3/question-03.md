# Question 3 - Employee Management

## Question

Write a query to create an `employees` table with `employee_id` (`INT`, primary key), `employee_name` (`VARCHAR(100)`), `department` (`VARCHAR(50)`), and `salary` (`DECIMAL(10,2)`).

## Answer

```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(100),
    department VARCHAR(50),
    salary DECIMAL(10, 2)
);
```
