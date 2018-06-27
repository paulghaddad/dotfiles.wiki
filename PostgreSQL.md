* [Administration](#administration)

***

## Administration

* Starting and Stopping

To start Postgres:

```
pg_ctl start -D /usr/local/var/postgres
```
* Create a database: 
  * https://www.postgresql.org/docs/10/static/app-createdb.html

* Drop a database: https://www.postgresql.org/docs/current/static/app-dropdb.html

## SQL files

Running a SQL file from the command line:

```
psql -U postgres database_name < data.sql
```
