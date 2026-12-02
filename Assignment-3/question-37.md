# Question 37 - LEFT JOIN

## Question

List every customer alongside their `order_id`, making sure customers who haven't placed any orders still show up. Both `customers` and `orders` share `customer_id`.

## Answer

```sql
SELECT c.customer_name, o.order_id
FROM customers c
LEFT JOIN orders o
  ON c.customer_id = o.customer_id;
```

If a customer has no orders, `order_id` will come back as `NULL`.
