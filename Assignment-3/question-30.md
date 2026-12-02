# Question 30 - Gold Membership Upgrade

## Question

Move customers who have spent 75,000 or more to `Gold` membership and give them a `15.00` discount.

## Answer

```sql
UPDATE customers
SET membership = 'Gold',
    discount = 15.00
WHERE total_spent >= 75000;
```
