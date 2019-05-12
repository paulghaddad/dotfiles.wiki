# Virtual Environments

In a virtual environment, the host machine has its own hardware and OS, and on top of this sits a Hypervisor. The Hypervisor allows us to create virtual machines with virtual hardware and software. A virtual machine will run its own guest OS separate from the host OS. A virtual machine is a software-based environment that simulates a hardware-based environment.

There are two approaches to virtualization:

* Hypervisors: Controls host system hardware in some way, providing each guest OS the resources it needs. Guest machines are run as system processes, but with virtualized access to hardware resources.

![Hypervisors](https://github.com/paulghaddad/dotfiles/blob/master/images/linux/hypervisor.png)

* Containers: Share the underlying kernel of their host OS. 

![LXC](https://github.com/paulghaddad/dotfiles/blob/master/images/linux/lxc.png)

# LXC

[Documentation](https://linuxcontainers.org/lxc/getting-started)

* Create a container (and choose a image template): `sudo lxc-create -n container_name -t download`
* Check status of containers: `sudo lxc-ls --fancy`
* Start a container in detached mode: `sudo lxc-start -d -n container_name`
* Attach to the container as root: `sudo lxc-attach -n container_name`

If you're logged into the container, you can reboot or halt:

* Halt container: shutdown -h now
* Reload container: shutdown -r now

You can even access the container's filesystem on the root machine, even if it's not running:

As root:

```
ls /var/lib/lxc

=> container_name

cd /var/lib/lxc/container_name

ls rootfs # this directory contain's the container's root

```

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
Inspect Docker objects, such as images and container: docker inspect NAME|ID
docker container --help

# Display Docker version and info
docker --version
docker version
docker info

# General commands
* Rename an object: docker rename old new
* Copy files: docker cp

# Docker images
List Docker images: docker images 
- use the -a flag to show all images, including intermediates
- use the -q flag to only show the IDs
Remove Docker image: docker rmi image_name or docker image rm image_id
Prune Docker images: docker image prune -a
Pull an image: docker pull image_name
Pull a specific images: docker pull image_name:tag
Image history: docker history image_name
Build an image: docker build ./Dockerfile
Build an image and tag: docker build -t name:tag .
List the image history: docker history image_id
Tag an image: docker tag source target_repo_name:target_repo_tag
Login to a remote repository: docker login
Push an image: docker push image_id

# Docker containers
Run a container in the background: docker run [options] image [command to run in container] [Image arguments]
  Ex. docker run -d -p 8081:80 nginx
  Useful options:
    * -i: run in interactive mode (keep STDIN open even if not attached)
    * -d: run in detached mode (in the background)
    * -t: run an interactive shell (must be run in conjunction with -i)
# Note that docker run is equivalent to docker pull + docker run
List all running containers: docker container ls
List all containers: docker container ls --all
List all container in quiet mode: docker container ls -aq
Create a container in stopped mode: docker create nginx
Stop a running container: docker container stop container_id
Rename/name a container: docker rename or add --name to the run command
Restart a container: docker restart container_id
Start a container: docker start container_id (takes the -i and -a flags)
Display logs: docker logs container_name -f
See what processes are running inside a container: docker top container_name
Run a command inside a running container: docker exec -it name bash
  Useful options:
    * -i: run in interactive mode (keep STDIN open even if not attached)
    * -t: run an interactive shell (must be run in conjunction with -i)
    * -u: execute as a particular user
    * -e: supply environment variables
    * -p: publish ports, for example, `80:80` means the host port is 80 and we're listening on the container port 80.

# Docker registries
Log into the registry: docker login -u username -p password server_address

# Docker Networks
Create a network: docker network create -d bridge name
List networks: docker network ls
Connect a container to a network: docker network connect network_name container_name
Inspect a network: docker network inspect

## Storage options
Bind mount a local folder to a container: docker run --name bind-test -v ~/learning:/var/www/project -d web-test
Create a Docker Volume: docker volume create name
and then mount it with a container: docker run --name vol-test -v test-vol:/var/www/test-vol -d image_name

## Docker Compose
Bring all services up in detached mode: docker-compose up
Bring all services down: docker-compose down
Update all images: docker-compose build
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

## Images

* Every Docker container is built from a Docker image.
* A Docker image is made from one or more layers. Each layer creates a container that includes everything built from that layer. Once the layer is created, the next layer is built. Each layer results in a container, which is the difference between the previous layer and the layer being built. This process continues until all the layers have been created. The end result is the complete image, and the final container is what is used when required.
* The containerization technology is what builds up the layers.
* In addition, an image can extend other images, including the configuration and contents of its parent image.
* Images have tags associated with them, which function like source control tags.
* `docker pull` first checks for the image locally, and then searches the registry you're currently logged into.
* An image consists of one or more layers, similar to an onion. Each layer has a unique SHA, which are used to determine which layers already exist on a system. Each layer except the very last one is read-only. And, as they build up, each layer is the difference of the one before it. This keeps the layers nice and light and simple, and reduces unnecessary layer downloads.
* The contents of an image are defined in a `Dockerfile`. It consists of instructions on how to build each layer, and thus, the entire image.
* Consider removing "dangling" images, an intermediate image which is no longer used or referenced by another image, with `prune` command.

## Registries and Image Management

* Images are stored and distributed in public or private registries.
* A private registry can use client- and server-based certificates to ensure who can access your images.
* When you download the `latest` tag, you're not actually getting the latest version of that image. It's really the "default" tag. This doesn't mean it's the latest version of the image.

## Creating Images

* A `Dockerfile` describes how an image should be built.
* There are three main commands in a `Dockerfile`: `FROM`, `LABEL` and `RUN`. The `FROM` and `RUN` commands create new intermediate layers for this image.
* Best practices:
  * Try to merge commands into a single `RUN` declaration. This reduces the intermediate layers and prevent caching issues (each layer is cached independently).
  * Consider pinning packages to certain versions. If you don't a package may unexpectedly update.
  * If the image gets large, it may be because of the app's cache that gets built when updating packages. Some distros automatically clear the cache (ie Ubuntu), and others don't. You can do this by adding `rm -rf /var/lib/apt/lists/*` to the end of our `RUN` declaration.
  * Each container should have _one_ concern, so the image it's built from should only have packages necessary for that concern.
* The `COPY` command will copy files to the image's filesystem.
* The `ADD` command does the same thing as the `COPY` command, but also have a URL as a source and extract compressed files.
* The `ENV` command allows you to pass in environment variables.
* The `WORKDIR` command allows you to specify the working directory
* The `USER` command runs subsequent commands as that user
* You can also pass in environment variables with the `ARG` instruction.
* The `EXPOSE` command exposes ports on the container. For example, if we use `EXPOSE 80 443`, we're telling Docker to listen on ports 80 and 443.
* The `CMD` command tells Docker to run a command when the container is running.

## Docker Containers

* To create a container, you first have to specify the command that will be run from within it, using the `docker run` command.

## Docker storage

* Storing data within a container is not recommended. Even if you do, it is difficult to share this data with other containers. Instead, there are three ways to mount data within a container:
  * Docker Volumes: the data is stored in the Docker area of the host machine's filesystem
  * Bind mount: the data is stored in the host machine's filesystem (can't be shared across containers)
  * tmpfs: stored in the host machine's memory
* All three methods decouple the storage from a container.

## Docker Compose

* Allows you to define all your services in a single file.
