# Documentation
```bash
https://www.postgresql.org/docs/current/
```

# Installation
Install PosgreSQL

_mac OS_
```bash
brew update
brew install postgres
```

Start the PostgreSQL service in the background:

_mac OS_
```bash
brew services start postgresql
```

# Useful commands
### General overview
```bash
# list databases
\l

# list users
\du  

# connect to a database
\c database_name

# list database relations (tables)
\dt 

# show table information
\d+ table_name  #table description

# execute a script
\i script.sql

# list of user mappings
\deu+  
```
### Databases
Create a database
```
CREATE DATABASE myproject;
CREATE USER myprojectuser WITH PASSWORD 'password';
GRANT ALL PRIVILEGES ON DATABASE myproject TO myprojectuser;
ALTER DATABASE myproject OWNER TO myprojectuser;
```

### Tables
Create a table
```
CREATE TABLE table_name(
   column1 datatype,
   column2 datatype,
   .....
   columnN datatype,
   PRIMARY KEY( one or more columns )
);
```
Delete a table
```
DROP TABLE table_name ;
```
Query a table
```
select * from table_name ;
```
### Columns
Add column into a table
```
ALTER TABLE table_name ADD COLUMN column_name data_type ;
```
Delete column from a table
```
ALTER TABLE table_name DROP COLUMN column_name ;
```

### Rows
Insert row (data) into table
```
INSERT INTO TABLE_NAME (column1, column2, column3,...columnN)
VALUES (value1, value2, value3,...valueN);
```
Insertion depending on the type of data
``` 
to_date('XXXX-XX-XX', 'YYYY-MM-DD') #date type 
timestamp 'XXXX-XX-XX XX:XX:XX' #timestamp type
#day number from timespan
```
Update row from a table
```
UPDATE table_name SET column_name1 = value1, column_name2 = value2 ,... WHERE table_name.id = row_number ;
```
Delete row from a table
```
DELETE FROM table_name WHERE table_name.id = row_number ;
```


### Views
```
# list views
select table_name from INFORMATION_SCHEMA.views;

#create view
CREATE [ OR REPLACE ] [ TEMP | TEMPORARY ] VIEW name [ ( column_name [, ...] ) ]
    AS query

#drop view
DROP VIEW name;
```

Django connection to a postgres databse settings
``` 
    DATABASES = {
        'default': {
            'ENGINE': 'django.db.backends.postgresql',
            'NAME': 'mydatabase',
            'USER': 'mydatabaseuser',
            'PASSWORD': 'mypassword',
            'HOST': '127.0.0.1',
            'PORT': '5432',
        }
    }
```
## Create a dump file
```
sudo su postgres
pg_dump mydatabase -f /tmp/pgdump.sql
```

## Move Postgresql data directory
```
# show default data directory
psql -U postgres
show data_directory ;

# stop postgresql service
service postgresql stop

# copy old data directory
sudo rsync -av /old-data-directory/postgresql /new-data-directory/postgresql

# pointing new data location
sudo vim /etc/postgresql/10/main/postgresql.conf
data_directory = '/new-data-directory/postgresql/10/main'

# start postgresql service
service postgresql start
```
