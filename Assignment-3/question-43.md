# Question 43 - LEFT JOIN, COUNT and SUM

## Question

Build a summary for each customer showing how many orders they placed and their total spend. Customers with zero orders should still appear with `0` for both columns.

## Answer

```sql
SELECT c.customer_name,
       COUNT(o.order_id) AS order_count,
       CAST(COALESCE(SUM(o.amount), 0) AS DECIMAL(12, 2)) AS total_spending
FROM customers c
LEFT JOIN orders o
  ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.customer_name;
```

Using `COUNT(o.order_id)` instead of `COUNT(*)` ensures customers with no orders return `0` rather than `1`.
