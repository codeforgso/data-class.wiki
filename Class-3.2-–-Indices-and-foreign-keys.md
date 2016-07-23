```sql
create unique index on cases (casenumber);
alter table cases add column location geometry;
update cases set location = st_transform(st_setsrid(st_makepoint(xcoord, ycoord), 2264), 4326);
create index on cases (location) using gist;
```

```sql
alter table inspections add foreign key (casenumber) references cases (casenumber) on delete cascade;
alter table violations add foreign key (casenumber) references cases (casenumber) on delete cascade;
alter table case_history add foreign key (casenumber) references cases (casenumber) on delete cascade;
```

Now delete a random case from `cases` and see how it disappears from the other tables.

Left join cases to violations, inspections, and case_history.