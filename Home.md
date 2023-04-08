# How to enter psql mode on macOS?

1.Typing command below in the macOS termial.

```shell
/Library/PostgreSQL/{your_postgresql_version}/scripts/runpsql.sh
```

2.Keep everything default except you will need to type your PostgreSQL password.
```shell
Server [localhost]: 
Database [postgres]: 
Port [5432]: 
Username [postgres]: 
Password for user postgres:
psql (15.2)
Type "help" for help.
```

# How to show the list of databases?

Typing command below in the psql mode.

```shell
postgres=# \l
```

# How to connect to specific database?

Typing command below in the psql mode.

```shell
postgres=# \c {some_database_name}
```