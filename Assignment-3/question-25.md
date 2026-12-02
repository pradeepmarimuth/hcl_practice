# Question 25 - Promotional Products Query

## Question

We need products for an upcoming promo. Get the product ID, name, category, and price for items in Electronics, Accessories, or Computer priced between 2,000 and 50,000, where the name begins with either `Smart` or `Pro`.

## Answer

```sql
SELECT product_id, product_name, category, price
FROM products
WHERE category IN ('Electronics', 'Accessories', 'Computer')
  AND price BETWEEN 2000 AND 50000
  AND (product_name LIKE 'Smart%' OR product_name LIKE 'Pro%');
```

Parentheses around the `OR` condition make sure it stays grouped with the category and price filters.
