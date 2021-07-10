# Quick install
The image is now available in [Docker Hub](https://hub.docker.com/r/supabase/postgres) under the name `supabase/postgres`. 

You can use the [docker-compose file](https://github.com/supabase/postgres/blob/develop/docker/docker-compose.yml) available in this repository as your starting point. You can then run:
```
$ docker-compose up
```
As the image is based on the [postgreSQL 13 image](https://hub.docker.com/_/postgres), environment variables from the postgreSQL 13 image are applicable to this image.

# Build from scratch
- Build the image via Ansible
```
$ ansible-playbook ansible/playbook-docker.yml
```
- This will produce an image locally called `supabase/postgres`
- Run the image
```
$ docker run --detach --publish 5432:5432 -env POSTGRES_PASSWORD=postgres --name {{ container_name }} supabase/postgres
```

- Delete the container once you're done
```
$ docker rm --force {{ container_name }}
```