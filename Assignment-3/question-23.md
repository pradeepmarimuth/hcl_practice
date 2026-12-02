# Question 23 - Customers by City and Ending Letter

## Question

Find the customer ID, name, and city for customers based in Chennai or Coimbatore whose names end with `a`.

## Answer

```sql
SELECT customer_id, customer_name, city
FROM customers
WHERE city IN ('Chennai', 'Coimbatore')
  AND customer_name LIKE '%a';
```
