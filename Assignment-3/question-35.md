# Question 35 - Restock Low Inventory

## Question

For items in `Electronics` or `Accessories` that have under 10 units left, add 20 to `stock_quantity` and change the status to `In Stock`.

## Answer

```sql
UPDATE inventory
SET stock_quantity = stock_quantity + 20,
    status = 'In Stock'
WHERE category IN ('Electronics', 'Accessories')
  AND stock_quantity < 10;
```
