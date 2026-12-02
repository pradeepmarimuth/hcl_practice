# Question 6 - Bank Account Management

## Question

Create a `bank_accounts` table with an integer primary key, a required `customer_name`, and a required unique `account_number`. `balance` can be left empty, and `status` should default to `'Active'`.

## Answer

```sql
CREATE TABLE bank_accounts (
    account_id INT PRIMARY KEY,
    customer_name VARCHAR(100) NOT NULL,
    account_number VARCHAR(20) NOT NULL UNIQUE,
    balance DECIMAL(12, 2),
    status VARCHAR(20) DEFAULT 'Active'
);
```
