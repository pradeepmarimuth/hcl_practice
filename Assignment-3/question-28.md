# Question 28 - 8% Price Hike on Laptops

## Question

Because supplier costs went up, increase the price of all products in the `Laptop` category by 8%.

## Answer

```sql
UPDATE products
SET price = price * 1.08
WHERE category = 'Laptop';
```
