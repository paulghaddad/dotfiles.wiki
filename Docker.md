## List Docker CLI commands

```
docker
docker container --help
```

## Display Docker version and info

```
docker --version
docker version
docker info
```

## Docker images

```
# List Docker images
docker image ls

# Build image
docker build -t friendlyname .

# Execute Docker images
docker run hello-world
```

## Docker containers

```
# Run a container; use the -d flag to run the process in the background
docker run -p 4000:80 friendlyhello

# List all running containers
docker container ls

# List all containers
docker container ls --all

# List all container in quiet mode 
docker container ls -aq

# Stop a running container
docker container stop container_id
```