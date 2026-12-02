# Question 4 - Online Product Catalog

## Question

Create a `products` table with `product_id` (`INT`) as the primary key, a required `product_name` (`VARCHAR(100)`), `category` (`VARCHAR(50)`), and `price` (`DECIMAL(10,2)`).

## Answer

```sql
CREATE TABLE products (
    product_id INT PRIMARY KEY,
    product_name VARCHAR(100) NOT NULL,
    category VARCHAR(50),
    price DECIMAL(10, 2)
);
```
