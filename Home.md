Welcome to the Magic Lantern Workbench mlw-zou-docker wiki!

This project is used to build a Docker Compose service for the Kitsu API, Zou.

# Docker Instructions

`````
cd mlw-zou-docker/Linux
docker compose up -d --build
`````

If successful, you should see the following

`````
$ docker compose up -d -- build
WARN[0000] No services to build                         
[+] up 5/5
 ✔ Network linux_default     Created                                                                                           0.1s 
 ✔ Container zou-meilisearch Created                                                                                           0.1s 
 ✔ Container zou-redis       Created                                                                                           0.1s 
 ✔ Container zou-postgres    Healthy                                                                                          10.8s 
 ✔ Container zou             Created                                                                                           0.0s 
`````

## Initialize the Database Schema

`````
docker compose exec zou zou init-db
`````

## Initialize some Data

`````
docker compose exec zou zou init-data
`````

### Add an Administrator

`````
docker compose exec zou zou create-admin <email> --password <password>
`````

# Stop Services

To stop the Docker containers, use

`````
docker compose down
`````
