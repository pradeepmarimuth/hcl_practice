# Question 26 - Fix Patient Contact Number

## Question

Patient `1003` has the wrong phone number on file. Update their contact number to `9876543212`.

## Answer

```sql
UPDATE patients
SET contact_number = '9876543212'
WHERE patient_id = 1003;
```
