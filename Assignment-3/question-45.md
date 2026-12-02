# Question 45 - FULL JOIN Workaround in MySQL

## Question

Since MySQL doesn't support `FULL JOIN`, write a query that returns all customers and all orders, including customers without orders and orders whose customer record is missing. Show the customer ID, customer name, order ID, and order amount.

## Answer

We can grab all customers and their matching orders with a `LEFT JOIN`, then tack on any unmatched orders using `UNION ALL`:

```sql
SELECT c.customer_id, c.customer_name, o.order_id, o.amount
FROM customers c
LEFT JOIN orders o
  ON c.customer_id = o.customer_id

UNION ALL

SELECT c.customer_id, c.customer_name, o.order_id, o.amount
FROM orders o
LEFT JOIN customers c
  ON o.customer_id = c.customer_id
WHERE c.customer_id IS NULL;
```
