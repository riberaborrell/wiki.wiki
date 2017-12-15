add data to a volume (Example: data/test.txt)

    docker volume create volname
    docker run -v volname:/data --name helper ubuntu:16.04 bash
    docker cp data/test.txt helper:/data/



Docker Postgres image

https://store.docker.com/images/postgres

Compose and Django

https://docs.docker.com/compose/django/


