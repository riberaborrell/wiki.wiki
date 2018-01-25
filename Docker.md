add data to a volume (Example: data/test.txt)

    docker volume create volname
    docker run -v volname:/data --name helper ubuntu:16.04 bash # -v: bind mount a volume into /data/ in the container helper
    docker run -it -v volname:/data --name helper ubuntu:16.04 bash # -it: interactive mode
    docker cp data/test.txt helper:/data/

prepare postgres container with production db

    docker run -d --name postgres-cont -v docker-production:/db postgres:9.3 # create postgres container
    docker exec -i postgres-cont createdb -U postgres docker-production # create an empty database
    docker exec -i postgres-cont psql -U postgres docker-production < db/docker-production.sql # populate the empty database
    docker run -i -t --rm --link postgres-cont:postgres postgres:9.3 psql -h postgres -U postgres # connect to the database
   

Docker Postgres image

https://store.docker.com/images/postgres

Compose and Django

https://docs.docker.com/compose/django/


