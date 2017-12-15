add data to a volume (Example: data/test.txt)

    docker volume create volname
    docker run -v volname:/data --name helper ubuntu:16.04 bash
    docker cp data/test.txt helper:/data/

prepare postgres container with production db

    docker run -d --name postgres-cont -v docker-production:/db postgres:9.3 # postgres container creation
    docker exec -i postgres-cont psql -U postgres postgres < db/docker-production.sql
    docker run -i -t --rm --link postgres-cont:postgres postgres:9.3 psql -h postgres -U postgres
   

Docker Postgres image

https://store.docker.com/images/postgres

Compose and Django

https://docs.docker.com/compose/django/


