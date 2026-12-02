# Question 15 - Student Course Enrollment

## Question

Add the students, courses, and enrollments listed below into their tables. Since enrollment status already defaults to `Active`, leave that column out of the insert.

**Students**

| student_id | student_name | email | age |
|---:|---|---|---:|
| 501 | Arun Prakash | arun@example.com | 20 |
| 502 | Kavya Devi | kavya@example.com | 19 |
| 503 | Rohit Kumar | rohit@example.com | 21 |

**Courses**

| course_id | course_name | duration_months |
|---:|---|---:|
| 601 | Python Programming | 6 |
| 602 | Data Science | 8 |

**Enrollments**

| enrollment_id | student_id | course_id |
|---:|---:|---:|
| 701 | 501 | 601 |
| 702 | 502 | 601 |
| 703 | 503 | 602 |

## Answer

We need to insert the `students` and `courses` rows first so the foreign keys in `enrollments` have valid records to point to:

```sql
INSERT INTO students (student_id, student_name, email, age)
VALUES
  (501, 'Arun Prakash', 'arun@example.com', 20),
  (502, 'Kavya Devi', 'kavya@example.com', 19),
  (503, 'Rohit Kumar', 'rohit@example.com', 21);

INSERT INTO courses (course_id, course_name, duration_months)
VALUES
  (601, 'Python Programming', 6),
  (602, 'Data Science', 8);

INSERT INTO enrollments (enrollment_id, student_id, course_id)
VALUES
  (701, 501, 601),
  (702, 502, 601),
  (703, 503, 602);
```
