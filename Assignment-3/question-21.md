# Question 21 - Pro Products in Laptop or Mobile

## Question

List the product name, category, and price for any `Laptop` or `Mobile` product that has `Pro` in its name.

## Answer

```sql
SELECT product_name, category, price
FROM products
WHERE category IN ('Laptop', 'Mobile')
  AND product_name LIKE '%Pro%';
```
