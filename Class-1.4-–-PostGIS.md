Want to find all bi_permits w/in 1 mile. Look at xcoord, ycoord. In ft/US.

http://prj2epsg.org/search

```sql
select st_asgeojson(st_transform(st_setsrid(st_makepoint(xcoord, ycoord), 2264), 4326)), * 
from bi_permits 
where fulladdress ilike '1201 grayland%' limit 10;
```

Test coordinates on latlong.net.

Create new column, loc with geography type.  Do a search within 1.6 km for all the BI permits.  

Do a union and get a geojson object.  Plug into: http://geojson.io/

alter table bi_permits add column location geography;

update bi_permits
set location = 
st_transform(ST_SetSRID(st_makepoint(xcoord, ycoord), 2264), 4326)::geography

select st_asgeojson(st_makepoint(-79.801034, 36.090519));