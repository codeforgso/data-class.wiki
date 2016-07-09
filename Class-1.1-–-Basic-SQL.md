Basic data insert, update, etc.

```sql
create table holidays2016 (
name text,
occurence date -- not when
);

insert into holidays2016 values ('New Year''s', '2016-01-01', false);
insert into holidays2016 values ('MLK', '2016-01-18', false);
insert into holidays2016 (name, occurence) values 
('President''s', '2016-02-15'), 
('Memorial', '2016-05-30'), 
('Independence', '2016-07-04'), 
('Labor', '2016-09-02'),
('Thanksgiving', '2016-11-24');

alter table holidays2016 add column year_dependent boolean;

update holidays2016 set year_dependent = true where name = 'MLK';

update holidays2016 set year_dependent = true where name in ('President''s', 'Memorial', 'Labor', 'Thanksgiving');

update holidays2016 set year_dependent = false where year_dependent = null;
```

Day of week for each holiday.  Alter table alter column religious default false.  
We do: Add Xmas and update rest for religious.

Select by name.  Select by like name. Select all not religious. Select last holiday.  Select all in November.  Select next holiday.
We do: Select last holiday.

Select Thanksgiving in 2017, etc. with with/offset.