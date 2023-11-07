# Docker Commands

**Purging All Unused or Dangling Images, Containers, Volumes and Networks**
> Clean up any resources — images, containers, volumes, and networks — that are dangling 

```
docker system prune
```

> To additionally remove any stopped containers and all unused images (not just dangling images), 
add the -a flag to the command:
```
docker system prune -a
```

**Docker Current Process**
> Checking current docker state
```
docker ps
```

**Docker Images**
> List all images including id, name
```
docker images
```

**Docker Images**
> List all images including id, name
```
docker images
```

**Docker Tag**
> Example of tagging of an image using ECR naming convention
```
docker tag c3c086663e2c 256111890451.dkr.ecr.eu-west-1.amazonaws.com/pw_ecr_dsop_webapp:latest
```

**Docker Login for ECR**
> Example of login to AWS ECR with Docker integration
```
aws ecr get-login-password --region eu-west-1 | docker login --username AWS --password-stdin 256111890451.dkr.ecr.eu-west-1.amazonaws.com/pw_ecr_dsop_webapp
```

**Docker Login for AWS ECR**
> To push the images to AWS ECR after login
```
docker push 256111890451.dkr.ecr.eu-west-1.amazonaws.com/pw_ecr_dsop_webapp:latest
```