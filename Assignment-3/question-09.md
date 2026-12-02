# Question 9 - Department and Employee Management

## Question

Create `departments` and `employees` tables. Department names and employee emails must both be required and unique, while department `location` is optional. Every employee needs a name and must belong to a valid department, with salary >= 0 and `employment_status` defaulting to `'Active'`.

## Answer

```sql
CREATE TABLE departments (
    department_id INT PRIMARY KEY,
    department_name VARCHAR(100) NOT NULL UNIQUE,
    location VARCHAR(100)
);

CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    department_id INT NOT NULL,
    salary DECIMAL(10, 2),
    employment_status VARCHAR(20) DEFAULT 'Active',
    FOREIGN KEY (department_id) REFERENCES departments(department_id),
    CHECK (salary >= 0)
);
```
