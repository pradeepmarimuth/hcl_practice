# Question 19 - Customers Starting with A

## Question

Get the customer ID and name for all customers whose name starts with the letter `A`.

## Answer

```sql
SELECT customer_id, customer_name
FROM customers
WHERE customer_name LIKE 'A%';
```
