This page provides detailed information on how to bring up Zou for a studio configuration.

# Docker Compose Instructions

## Build and Execute Docker Containers

To build the Docker images and run the service containers, use

`````
$ cd mlw-zou-docker/Linux
$ docker compose -f docker-compose-studio.yml up -d --build
`````

If successful, you should see the following

`````
$ docker compose -f docker-compose-studio.yml up -d --build
[+] up 10/10
 ✔ Image redis:7-alpine Pulled                                                                                                 2.6s 
   ✔ db197c512a33       Pull complete                                                                                          0.3s 
   ✔ 63e63047b377       Pull complete                                                                                          0.4s 
   ✔ 897d797d2723       Pull complete                                                                                          0.7s 
   ✔ 93ebed1aef27       Pull complete                                                                                          0.3s 
   ✔ 4f4fb700ef54       Pull complete                                                                                          0.0s 
   ✔ 627d9d06d3d0       Pull complete                                                                                          1.1s 
   ✔ f5a655897537       Pull complete                                                                                          0.8s 
   ✔ 22b5e73fc01c       Download complete                                                                                      0.0s 
   ✔ cac39341ecaa       Download complete                                                                                      0.0s 
[+] Building 165.7s (14/14) FINISHED                                                                                                
 => [internal] load local bake definitions                                                                                     0.0s
 => => reading from stdin 565B                                                                                                 0.0s
 => [internal] load build definition from Dockerfile-studio                                                                    0.0s
 => => transferring dockerfile: 561B                                                                                           0.0s
 => [internal] load metadata for docker.io/library/python:3.12-slim                                                            0.6s
 => [internal] load .dockerignore                                                                                              0.0s
 => => transferring context: 2B                                                                                                0.0s
 => CACHED [1/7] FROM docker.io/library/python:3.12-slim@sha256:646fb0bca3dd3ea1bcc6feb72c17ed16eed6e10cffc732fcc1478bd3e7f02  0.0s
 => => resolve docker.io/library/python:3.12-slim@sha256:646fb0bca3dd3ea1bcc6feb72c17ed16eed6e10cffc732fcc1478bd3e7f02d7b      0.0s
 => [internal] load build context                                                                                              0.0s
 => => transferring context: 317B                                                                                              0.0s
 => [2/7] RUN apt-get update &&     apt-get install -y --no-install-recommends       build-essential       ffmpeg       git   50.2s
 => [3/7] WORKDIR /app                                                                                                         0.1s 
 => [4/7] RUN git clone https://github.com/cgwire/zou.git .                                                                    8.8s 
 => [5/7] RUN pip install --upgrade pip &&     pip install .                                                                  58.4s 
[+] up 21/21PY docker-entrypoint.sh /docker-entrypoint.sh                                                                      0.2s 
 ✔ Image redis:7-alpine       Pulled                                                                                           2.6s 
   ✔ db197c512a33             Pull complete                                                                                    0.3s 
   ✔ 63e63047b377             Pull complete                                                                                    0.4s 
   ✔ 897d797d2723             Pull complete                                                                                    0.7s 
   ✔ 93ebed1aef27             Pull complete                                                                                    0.3s 
   ✔ 4f4fb700ef54             Pull complete                                                                                    0.0s 
   ✔ 627d9d06d3d0             Pull complete                                                                                    1.1s 
   ✔ f5a655897537             Pull complete                                                                                    0.8s 
   ✔ 22b5e73fc01c             Download complete                                                                                0.0s 
   ✔ cac39341ecaa             Download complete                                                                                0.0s 
 ✔ Image linux-zou            Built                                                                                          165.7s 
 ✔ Network linux_default      Created                                                                                          0.0s 
 ✔ Volume linux_thumbnails    Created                                                                                          0.0s 
 ✔ Volume linux_postgres_data Created                                                                                          0.0s 
 ✔ Volume linux_redis_data    Created                                                                                          0.0s 
 ✔ Volume linux_meili_data    Created                                                                                          0.0s 
 ✔ Volume linux_studio_data   Created                                                                                          0.0s 
 ✔ Container zou-redis        Created                                                                                          0.8s 
 ✔ Container zou-meilisearch  Created                                                                                          0.8s 
 ✔ Container zou-postgres     Healthy                                                                                         11.5s 
 ✔ Container zou              Created                                                                                          0.0s 
`````

## Verify Docker Containers

You can verify that the containers are running with:

`````
$ docker container ls
CONTAINER ID   IMAGE                       COMMAND                  CREATED          STATUS                    PORTS                                         NAMES
36e2af498222   linux-zou                   "/docker-entrypoint.…"   13 minutes ago   Up 13 minutes             0.0.0.0:5000->5000/tcp, [::]:5000->5000/tcp   zou
fe16655acc40   postgres:16                 "docker-entrypoint.s…"   23 minutes ago   Up 23 minutes (healthy)   5432/tcp                                      zou-postgres
bf93786e6e28   redis:7-alpine              "docker-entrypoint.s…"   23 minutes ago   Up 23 minutes             6379/tcp                                      zou-redis
709c98d7d892   getmeili/meilisearch:v1.8   "tini -- /bin/sh -c …"   23 minutes ago   Up 23 minutes             7700/tcp                                      zou-meilisearch
`````

## Initialize the Database Schema

You do not need to explicitly initialize the DB since this is done by the ENTRYPOINT shell script, _docker-entrypoint.sh_.

## Initialize some Data

You do not need to explicitly initialize the Data since this is done by the ENTRYPOINT shell script, _docker-entrypoint.sh_.

# Zou Administration

## Add an Administrator

>[!Note]
> You only need to do this once.

`````
$ docker compose exec zou zou create-admin <email> --password <password>
`````

## Start Services

To start the Docker containers, use

`````
$ docker compose up -d
`````

## Stop Services

To stop the Docker containers, use

`````
$ docker compose down
`````

Use the '-v' option to also remove the volumes. Note that removing volumes is not recoverable, so use at your own risk.

# Troubleshooting

## Retrieve Service Logs

To get the logs for all the Docker services, use

`````
docker compose logs
`````

To get the logs for a specific Docker service, use

`````
docker compose logs <service-name>
`````

To stream the logs live, use

`````
docker compose logs -f
`````

>[!Note]
> Useful Options
> * Add time: Add -t to see timestamps.
> * Limit lines: Add --tail 50 to see only the last 50 lines.
> * Recent logs: Add --since 10m to see logs from the last 10 minutes.