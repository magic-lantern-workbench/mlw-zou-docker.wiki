This page provices detailed information on how to bring up Zou using Docker Compose.

# Docker Compose Instructions

## Build and Execute Docker Containers

To build the Docker images and run the service containers, use

`````
cd mlw-zou-docker/Linux
docker compose up -d --build
`````

If successful, you should see the following

`````
$ docker compose up -d --build
WARN[0000] No services to build                         
[+] up 5/5
 ✔ Network linux_default     Created                                                                                           0.1s 
 ✔ Container zou-meilisearch Created                                                                                           0.1s 
 ✔ Container zou-redis       Created                                                                                           0.1s 
 ✔ Container zou-postgres    Healthy                                                                                          10.8s 
 ✔ Container zou             Created                                                                                           0.0s 
`````

## Initialize the Database Schema

>[!Note]
> You only need to do this once.

`````
docker compose exec zou zou init-db
`````

## Initialize some Data

>[!Note]
> You only need to do this once.

`````
docker compose exec zou zou init-data
`````

### Add an Administrator

>[!Note]
> You only need to do this once.

`````
docker compose exec zou zou create-admin <email> --password <password>
`````

## Start Services

To start the Docker containers, use

`````
docker compose up -d
`````

## Stop Services

To stop the Docker containers, use

`````
docker compose down
`````

Use the '-v' option to also remove the volumes. Note that removing volumes is not recoverable, so use at your own risk.