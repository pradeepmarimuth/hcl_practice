# Question 8 - Customer and Order Management

## Question

Set up `customers` and `orders` tables. Both IDs are primary keys; customer names are required, and customer emails must be present and unique. Each order should link to a customer, prevent negative order amounts, and default `order_status` to `'Pending'`.

## Answer

```sql
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    customer_name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE
);

CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT NOT NULL,
    order_amount DECIMAL(10, 2),
    order_status VARCHAR(20) DEFAULT 'Pending',
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id),
    CHECK (order_amount >= 0)
);
```
