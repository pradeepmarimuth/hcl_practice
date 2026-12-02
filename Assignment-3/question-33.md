# Question 33 - Mark Delayed Flights

## Question

Due to weather, flights departing from Chennai or Coimbatore are delayed. Update their status to `Delayed`, but only if they are currently marked as `Scheduled`.

## Answer

```sql
UPDATE flights
SET status = 'Delayed'
WHERE source_city IN ('Chennai', 'Coimbatore')
  AND status = 'Scheduled';
```
