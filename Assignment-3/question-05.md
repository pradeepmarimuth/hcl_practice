# Question 5 - Library Member Registration

## Question

Create a `library_members` table with an integer primary key, a required `member_name` (`VARCHAR(100)`), a required and unique `email` (`VARCHAR(150)`), and an optional `phone` (`VARCHAR(15)`).

## Answer

```sql
CREATE TABLE library_members (
    member_id INT PRIMARY KEY,
    member_name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    phone VARCHAR(15)
);
```
