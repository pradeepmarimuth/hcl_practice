# Question 22 - 2025 Orders by Amount

## Question

Look up the order ID, customer name, and total amount for orders from `2025` where the total is between 2,000 and 10,000.

## Answer

```sql
SELECT order_id, customer_name, total_amount
FROM orders
WHERE order_year = 2025
  AND total_amount BETWEEN 2000 AND 10000;
```
