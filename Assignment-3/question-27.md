# Question 27 - Move Support Staff to Customer Success

## Question

Everyone currently listed under the `Support` department is moving to `Customer Success`. Update the employee records to reflect this change.

## Answer

```sql
UPDATE employees
SET department = 'Customer Success'
WHERE department = 'Support';
```
