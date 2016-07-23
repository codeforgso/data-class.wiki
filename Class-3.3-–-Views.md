```sql
create view housing_cases as
select * from cases where casetype in ('Housing', 'RUCO')
```

Q: Find all `closereason`s and how many of each.

Narrow in on the demolished ones.