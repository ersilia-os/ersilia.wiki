# Containers and runtime environments

Requisites:

* 
* Swagger
* Docker

## Upload image to the Ersilia Hub

### Prepare machine

```
docker login --username=$USER --password=$PWD
```

### Write dockerfile

```
FROM ersilia/basic

WORKDIR /app
ADD . /app
EXPOSE 80

```

### Build image
```
docker build -t $DOCKER_ACC/$DOCKER_REPO:$IMG_TAG .
```

### Push image

```
sudo docker push $DOCKER_ACC/$DOCKER_REPO:$IMG_TAG
```

### 