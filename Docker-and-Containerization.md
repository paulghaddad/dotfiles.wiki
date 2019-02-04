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
