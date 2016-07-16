Get LOE data sets from https://data.greensboro-nc.gov/browse?limitTo=datasets

Fix Fal.se data first
```sql
create table public."loe_all_cases"
(
  "casetype" text,
  "casenumber" integer,
  "adsakey" integer,
  "assignedinspcode" integer,
  "assignment" text,
  "entrydate" text,
  "lastupdate" text,
  "duedate" text,
  "closedate" text,
  "closereason" text,
  "casenotes" text,
  "origin" text,
  "casestatus" text,
  "rentalstatus" text,
  "censustract" real,
  "ownername" text,
  "ownername2" text,
  "ownermailaddr" text,
  "ownermailaddr2" text,
  "ownermailcity" text,
  "ownermailstate" text,
  "ownermailzip" integer,
  "adlot" text,
  "usecode" text,
  "zoning" text,
  "annexdate" text,
  "stnumber" integer,
  "stapt" text,
  "stpfxdir" text,
  "stname" text,
  "sttype" text,
  "stsfxdir" text,
  "city" text,
  "state" text,
  "xcoord" real,
  "ycoord" real,
  "fulladdress" text
)
```

```sql
create table public."loe_all_inspections"
(
  "inspectionid" text,
  "inspectionsakey" integer,
  "casesakey" integer,
  "adsakey" integer,
  "casetype" text,
  "casenumber" integer,
  "inspectiondate" text,
  "inspectiontype" text,
  "inspector" text,
  "compliant" text,
  "unfounded" text,
  "inspectiontypedesc" text,
  "inspectionnotes" text,
  "entrydate" text,
  "lastupdate" text,
  "casestatus" text,
  "stnumber" integer,
  "stapt" text,
  "stpfxdir" text,
  "stname" text,
  "sttype" text,
  "stsfxdir" text,
  "city" text,
  "state" text,
  "xcoord" real,
  "ycoord" real,
  "fulladdress" text
)
```

```sql
CREATE TABLE public.loe_all_violations
(
  violationid text,
  violationsakey integer,
  casesakey integer,
  adsakey integer,
  casetype text,
  casenumber integer,
  numberofitems integer,
  violationcode text,
  responsibleparty text,
  violationdescription text,
  comments text,
  majorviolation text,
  violationissued text,
  issueddate timestamp without time zone,
  issuedby text,
  violationcleared text,
  cleardate timestamp without time zone,
  clearedby text,
  violationreissued text,
  reissuedate text,
  reissuedby text,
  entrydate timestamp without time zone,
  lastupdate text,
  casestatus text,
  stnumber integer,
  stapt text,
  stpfxdir text,
  stname text,
  sttype text,
  stsfxdir text,
  city text,
  state text,
  xcoord real,
  ycoord real,
  fulladdress text
)
```

```sql
create table public."loe_case_history"
(
  "casehistoryid" text,
  "casehistorysakey" integer,
  "casesakey" integer,
  "adsakey" integer,
  "casetype" text,
  "casenumber" integer,
  "date" timestamp without time zone,
  "actioncode" text,
  "action" text,
  "inspector" text,
  "casestatus" text,
  "stnumber" integer,
  "stapt" text,
  "stpfxdir" text,
  "stname" text,
  "sttype" text,
  "stsfxdir" text,
  "city" text,
  "state" text,
  "xcoord" real,
  "ycoord" real,
  "fulladdress" text
)
```