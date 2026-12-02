# Question 29 - Update Order Delivery Charges

## Question

Change the delivery charge to `75.00` for any order with a total amount between 1,000 and 5,000.

## Answer

```sql
UPDATE orders
SET delivery_charge = 75.00
WHERE total_amount BETWEEN 1000 AND 5000;
```
