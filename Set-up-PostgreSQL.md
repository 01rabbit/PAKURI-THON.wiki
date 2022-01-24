1. Install PostgreSQL

If you need to install run the command as below:

``` shell
sudo apt install postgresql -y
```

You can go ahead to start postgresql in Kali Linux using any of the following commands:

``` shell
sudo /etc/init.d/postgresql start
or
sudo systemctl start postgresql
```

``` shell
sudo su - postgres
[sudo] kali password

postgres=#
```

``` sql
postgres=# CREATE USER [POSTGRES_USER] WITH ENCRYPTED PASSWORD '[POSTGRES_USER_PASSWORD]';
CREATE ROLE
``` 

create database

```sql
postgres=# CREATE DATABASE pakuri
CREATE DATABASE
```

```sql
postgres=# GRANT ALL PRIVILEGES ON DATABASE pakuri to [POSTGRES_USER];
GRANT
```

login created user

``` shell
psql -u [POSTGRES_USER] -h localhost pakuri
```
