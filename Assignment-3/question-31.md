# Question 31 - Update Book Stock

## Question

Set `available_copies` to 5 for all books in the `Programming` or `Database` categories.

## Answer

```sql
UPDATE books
SET available_copies = 5
WHERE category IN ('Programming', 'Database');
```
