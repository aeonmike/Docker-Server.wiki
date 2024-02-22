## Name of Container: nginx-server

```
docker exec CONTAINER_ID apt-get install -y openssh
docker exec CONTAINER_ID apt-get install -y wget curl
docker exec CONTAINER_ID service ssh start
docker exec CONTAINER_ID service ssh status
```

## Update Running Container to Add packages and services

```
docker exec nginx-server apt-get install -y openssh
docker exec nginx-server apt-get install -y wget curl
docker exec nginx-server service ssh start
docker exec nginx-server service ssh status
```

## Save Updated Running Container to an Image

```
docker commit nginx-server nginx-server-web-ssh
```

## Stop Running container and launch again with additional ports

```
docker stop nginx-server
docker rm nginx-server
```

## Show save docker images

```
docker images
```

## Run the new Image with additional ports

```
docker run -d -p 80:80 -p 443:443 -p 2223:22 --name nginx-server nginx-server-web-ssh
```