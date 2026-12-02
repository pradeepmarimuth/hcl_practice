# Question 40 - GROUP BY and SUM

## Question

Each sale is recorded as its own row in the `sales` table. Total up the sales amount per product and format the result to two decimal places.

## Answer

```sql
SELECT product_name,
       CAST(SUM(amount) AS DECIMAL(12, 2)) AS total_sales
FROM sales
GROUP BY product_name;
```
