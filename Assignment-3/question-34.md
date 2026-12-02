# Question 34 - Software Engineer Promotions

## Question

Promote any `Software Engineer` who has 5 or more years of experience to `Senior Software Engineer` and bump their salary by 12%.

## Answer

```sql
UPDATE employees
SET designation = 'Senior Software Engineer',
    salary = salary * 1.12
WHERE designation = 'Software Engineer'
  AND experience_years >= 5;
```
