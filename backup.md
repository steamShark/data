# Backup postgres database

In order to have the database safe, everyday an backup of the databse is going to take place!

## SQL Dump

```
pg_dump -U <uset> -d <database> > <file_name>
```
[Official docs](https://www.postgresql.org/docs/8.1/backup.html)
