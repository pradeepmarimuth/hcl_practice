# Question 14 - Bank Account Registration

## Question

Insert the accounts below into `bank_accounts`. Since `status` defaults to `'Active'`, you don't need to pass it in the query.

| account_id | customer_name | account_number | balance |
|---:|---|---|---:|
| 401 | Suresh Kumar | ACC10001 | 25000.00 |
| 402 | Anitha Devi | ACC10002 | 45000.00 |
| 403 | Mohan Raj | ACC10003 | 18000.00 |

## Answer

```sql
INSERT INTO bank_accounts (account_id, customer_name, account_number, balance)
VALUES
  (401, 'Suresh Kumar', 'ACC10001', 25000.00),
  (402, 'Anitha Devi', 'ACC10002', 45000.00),
  (403, 'Mohan Raj', 'ACC10003', 18000.00);
```

Leaving `status` out lets the database fill in the default `'Active'` value for each row.
