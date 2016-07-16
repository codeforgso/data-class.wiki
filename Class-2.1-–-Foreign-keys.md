Person table: first_name, last_name, birthday.

We do: how old are you? (extract days)

To demonstrate:
first, last as primary key (or unique, see https://www.postgresql.org/docs/current/static/ddl-constraints.html)
unique – no two John Doe's
no nulls – automatically added constraint
go to id column and serial (auto increment in mysql)

Jobs table: company, start_date, end_date, reference to person.id
introduce on delete cascade

Add at least two jobs.
Add another person (sig other? parent?) and one job.

Basic select and join on jobs.  Show count and array_agg functions with group by.