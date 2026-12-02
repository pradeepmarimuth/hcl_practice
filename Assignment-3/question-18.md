# Question 18 - Products in a Price Range

## Question

An online store wants a list of product names and prices for items that cost anywhere from 1,000 to 5,000.

## Answer

```sql
SELECT product_name, price
FROM products
WHERE price BETWEEN 1000 AND 5000;
```
