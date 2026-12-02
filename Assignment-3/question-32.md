# Question 32 - Employee Experience Bonus

## Question

Staff with 3 to 6 years of experience get a bonus of 10% of their current salary. Update the `bonus` column for those employees.

## Answer

```sql
UPDATE employees
SET bonus = salary * 0.10
WHERE experience_years BETWEEN 3 AND 6;
```
