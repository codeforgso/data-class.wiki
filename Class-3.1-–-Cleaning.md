```sql
create table all_cases as
select
casetype::text,
casenumber::text,
adsakey::int,
assignedinspcode::int,
assignment::text,
entrydate::date,
lastupdate::date,
duedate::date,
closedate::date,
closereason::text,
casenotes::text,
origin::text,
casestatus::text,
rentalstatus::text,
censustract::text,
-- need to reassert column name. move from UPPERCASE to Normal
initcap(lower(ownername)) as ownername,
-- shift over the ownermailaddr. use case statement as a value
initcap(lower(case when ownermailaddr is null then null else ownername2 end)) as ownername2,
initcap(lower(case when ownermailaddr is null then ownername2 else ownermailaddr end)) as ownermail,
ownermailaddr2,
initcap(lower(ownermailcity)) as ownermailcity,
ownermailstate,
-- just use 5 char zipz
substring(ownermailzip from 1 for 5) as ownermailzip,
usecode::text,
adlot::text,
zoning::text,
initcap(lower(annexdate)) as annexdate,
stnumber::int,
stapt::text,
stpfxdir::text,
initcap(lower(stname))::text as stname,
sttype::text,
stsfxdir::text,
city::text,
state::text,
xcoord::real,
ycoord::real,
initcap(lower(fulladdress))::text
from loe_all_cases;
```

