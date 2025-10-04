# Start Postgres via mise

Start:

```sh
"$(mise where postgres)/bin/pg_ctl" -D "$(mise where postgres)/data" -l "$(mise where postgres)/log" start
```

Connect:

```sh
"$(mise where postgres)/bin/psql" postgres postgres
```

Create:

```psql
CREATE ROLE contactopensource_with_loco_owner WITH CREATEDB LOGIN ENCRYPTED PASSWORD '67ae4e50b1778446468fd248c73bf73f';"
CREATE DATABASE contactopensource_with_loco_development with owner = contactopensource_with_loco_owner;
```
