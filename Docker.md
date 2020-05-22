# Quick install
The image is now available in [Docker Hub](https://hub.docker.com/r/supabase/postgres) under the name `supabase/postgres`. 

You can use the [docker-compose file](https://github.com/supabase/postgres/blob/develop/docker/docker-compose.yml) available in this repository as your starting point. You can then run:
```
$ docker-compose up
```
As the image is based on the [postgreSQL 12 image](https://hub.docker.com/_/postgres), environment variables from the postgreSQL 12 image are applicable to this image.

# Build from scratch
- Make sure that you are in the correct directory of this repository
```
$ cd docker
```

- Build the image
```
$ docker build --tag {{ docker_tag }} --tag {{ docker_tag }}:{{ version }}
```

- Run the image
```
$ docker run --publish 5432:5432 -e POSTGRES_PASSWORD=postgres --name {{ container_name }} {{ docker_tag}}
```

- Delete the container once you're done
```
$ docker rm --force {{ container_name }}
```