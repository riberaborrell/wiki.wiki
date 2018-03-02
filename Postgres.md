Docu: https://www.postgresql.org/docs/

Get started (v 9.5): https://postgresapp.com/


Useful commands

    \l  #list of databases
    \du  #list of rolles (users)
    \deu+  #list of user mappings
    \dt  #list of relations (tables)
    \d+ tablename  #table description


Create a database

    CREATE DATABASE myproject;
    CREATE USER myprojectuser WITH PASSWORD 'password';
    GRANT ALL PRIVILEGES ON DATABASE myproject TO myprojectuser;

    
Create a table

    CREATE TABLE table_name(
       column1 datatype,
       column2 datatype,
       column3 datatype,
       .....
       columnN datatype,
       PRIMARY KEY( one or more columns )
    );


Insert data

    INSERT INTO TABLE_NAME (column1, column2, column3,...columnN)
    VALUES (value1, value2, value3,...valueN);


Insertion depending on the type of data
 
    to_date('XXXX-XX-XX', 'YYYY-MM-DD') #date type 
    timestamp 'XXXX-XX-XX XX:XX:XX' #timestamp type

Django connection to a postgres databse settings
 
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

Create a dump file

    sudo su postgres
    pg_dump mydatabase -f /tmp/pgdump.sql


Useful commands

    \l  #list of databases
    \du  #list of rolles (users)
    \deu+  #list of user mappings
    \dt  #list of relations (tables)
    \d+ tablename  #table description



