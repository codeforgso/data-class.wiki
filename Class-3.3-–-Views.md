```sql
create view housing_cases as
select * from cases where casetype in ('Housing', 'RUCO')
```