# Virtual Environments

In a virtual environment, the host machine has its own hardware and OS, and on top of this sits a Hypervisor. The Hypervisor allows us to create virtual machines with virtual hardware and software. A virtual machine will run its own guest OS separate from the host OS. A virtual machine is a software-based environment that simulates a hardware-based environment.

# Docker

* In a Docker environment, the Docker Engine creates and manages containers via a set of daemons connected to the host machine's kernal.
* A container is ephemeral in nature. In production, many of the same containers will coexist and be removed or replaced without noticeable disturbance on the service.
* When designing containers, strive to create containers with a specific process so they can be reused in different contexts. You don't want to have a container house both a web server and database; they should be separate. A container should handle one process in the wider system.
* After creating a container, anything you add, any configuration changes you make or any data generated won't be persisted to new containers. You should commit these changes to the image or use Docker volumes.
* A Docker volume is a file store that can be shared among containers.
* Containers should be treated like generic placeholders for application services, and therefore not be tailored to specific configuration setups. Instead, the configuration should be injected into the container via environmental variables. We can also use Docker secrets to store data such as passwords and other sensitive information.
* In summary, a Docker container should be:
  * small and generic
  * single purpose
  * should not hold a system together
  * immutable
  * concern itself with one service or process

## Docker CLI


```
# List Docker CLI commands
docker
docker container --help

# Display Docker version and info
docker --version
docker version
docker info

# Docker images
List Docker images: docker images
Remove Docker image: docker rmi image_name

# Docker containers
Run a container in the background: docker run -d -p 8081:80 nginx
List all running containers: docker container ls
List all containers: docker container ls --all
List all container in quiet mode: docker container ls -aq
Stop a running container: docker container stop container_id
```

## Docker Engine

This is the lightweight containerization technology that has three components:

* Server: The server is a long-running daemon called dockerd. Its job is to create and manage Docker objects such as – but not limited to –containers, images, networks, swarms, and volumes. The server listens to requests that are sent to the Docker socket. This can be mapped to another port or another Unix socket.
* Client: The client is a command-line interface called docker, which sends commands to the server via the API.
* API: The glue behind the client and server; it exposes the functionality of the server. Issuing a simple client command such as `docker run` will cause the API in turn create, start and then attach the container. 

The Docker Engine has many capabilities:

* Container: A container houses all the required libraries and dependencies for it to run in isolation. In doing so, the container isolates its contents from its surroundings, which allows us to manage the container on multiple platforms. A container shares the host operating system's kernel, allowing it to start instantly and use less RAM.
* Hub: cloud-based registry service that offers public and private code repositories, workflows, pipelines, and collaboration tools. You can get images from it as well as store your own.
* Compose: Configuration management to configure multiple services making up your application.
* Image: a set of layers that create instances of containers. These are immutable and isolated.
* Log: standard output and standard error streams for a container can be accessed.
* Networking: By default, Docker will create a network between running containers. This network is configured to behave like a bridge between the host and the containers. New containers are automatically connected to this default bridge when they are ran. The default bridge supports port mapping to allow communication between Docker containers.
* Volume: A data volume is a means of sharing and storing persistent storage.
* Swarm: A cluster of Docker Engines that are configured on remote Docker machines. This allows us to manage multiple Docker Engines and therefore control multiple services that have been deployed. Features include Replication, load balancing, rolling image, and configuration updates, multi-host networking, and cluster management.
* Registry: application for storing and distributing Docker images. 
* Machine: a virtual host that is set up to run the Docker Engine. If you think of it like a virtual machine in which you have an isolated machine which has its own Docker Engine, and therefore its own set of Docker containers. 
