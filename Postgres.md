Docu: https://www.postgresql.org/docs/

Get started (v 9.5): https://postgresapp.com/


Create a database

    CREATE DATABASE myproject;
    CREATE USER myprojectuser WITH PASSWORD 'password';
    GRANT ALL PRIVILEGES ON DATABASE myproject TO myprojectuser;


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



