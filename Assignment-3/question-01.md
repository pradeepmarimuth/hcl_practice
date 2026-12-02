# Question 1 - College Course Catalog

## Question

Set up a `courses` table for a college to keep track of each course's ID (`INT`), name (`VARCHAR(100)`), duration in months (`INT`), and fee (`DECIMAL(10,2)`).

## Answer

```sql
CREATE TABLE courses (
    course_id INT,
    course_name VARCHAR(100),
    duration_months INT,
    course_fee DECIMAL(10, 2)
);
```
