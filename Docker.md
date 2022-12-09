# Quick install
The image is now available in [Docker Hub](https://hub.docker.com/r/supabase/postgres) under the name `supabase/postgres`. 

You can use the [docker-compose file](https://github.com/supabase/postgres/blob/develop/docker/docker-compose.yml) available in this repository as your starting point. You can then run:
```
$ docker-compose up
```
As the image is based on the [postgreSQL 14 image](https://hub.docker.com/_/postgres), environment variables from the postgreSQL 14 image are applicable to this image.

# Build from scratch

- Build the image using the included Dockerfile
```
$ docker build --tag custom-postgres:latest --build-arg VERSION=14.1 .
```
- This will produce an image locally called `custom-postgres:latest`
- Run the image
```
$ docker run --detach --publish 5432:5432 --env POSTGRES_PASSWORD=postgres --name {{ container_name }} custom-postgres:latest
```

- Delete the container once you're done
```
$ docker rm --force {{ container_name }}
```