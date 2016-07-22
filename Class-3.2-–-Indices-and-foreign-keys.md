```sql
create unique index on all_cases (casenumber);
alter table cases add column location geometry;
update cases set location = st_transform(st_setsrid(st_makepoint(xcoord, ycoord), 2264), 4326);
create index on cases (location) using gist;
```