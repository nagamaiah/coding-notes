# Docker

Build, run, inspect, and secure containerized applications.

## Quick reference
- Use small trusted images, multi-stage builds, and non-root runtime users.
- Keep secrets out of image layers; pass them at runtime.
- Use Compose for local multi-service development.

## Notes

### Common commands

```sh
docker build -t my-app:dev .
docker run --rm -p 8080:8080 my-app:dev
docker ps -a
docker logs -f my-app
docker exec -it my-app sh
docker compose up --build
docker compose down
```

Use named volumes for persistent data and bind mounts for local source. `docker compose down -v` deletes volumes; `docker system prune -a` removes unused data, so review before running.

### Container model and safety

On Linux, containers share the host kernel while isolating processes and filesystems; images include the application and its userspace dependencies. A container can run multiple processes, although one main service per container is a useful convention. Docker group membership grants root-equivalent access, so add only trusted users.

The older notes below contain some dated wording. In particular, `-v` requires a mount value, and the current Compose command is `docker compose` (with a space). Use the official installation guide for your distribution.

## Documentation
- [https://docs.docker.com/](https://docs.docker.com/)

> Check the linked documentation for the version used by your project; framework commands and behavior may change between releases.

## Original notes (retained)

> Consolidated from the original note. Existing details and examples are retained; some older commands may be version-specific. Credential values have been replaced with dummy placeholders.

### install docker on linux (ubuntu)
https://docs.docker.com/engine/install/ubuntu/


https://semaphoreci.com/community/tutorials/dockerizing-a-php-application


#### Install using the repository
sudo apt-get update
sudo apt-get install \
    ca-certificates \
    curl \
    gnupg \
    lsb-release


-- After the installation is complete, start the Docker service and enable it to start automatically on boot
	sudo systemctl start docker
	sudo systemctl enable docker

	sudo systemctl status docker


If you want to run docker as non-root user then you need to add it to the docker group.

Create the docker group if it does not exist
$ sudo groupadd docker
Add your user to the docker group.
$ sudo usermod -aG docker $USER
Log in to the new docker group (to avoid having to log out / log in again; but if not enough, try to reboot):
$ newgrp docker

https://docs.docker.com/engine/reference/builder/
https://docs.docker.com/compose/compose-file/compose-file-v3/

----------------------------------------------------------------------------------------------------------------------------
				Docker Concepts

#### Virtualization
-- Virtualization means to run multiple os on single physical system or computer
-- We can achieve virtualization using software like vmware and virtual box.
-- VMware Fusion, Parallels Desktop, Oracle VM Virtual Box and VMware Workstation are the top four software that is really good for virtualization
-- We can run multiple VM's on single computer or hardware using HYPERVISOR (vmware or virtual box etc)
-- Every vm is INDEPENDENT in virtualization. Each vm has different ip and credentials
-- We can run multiple applications(mysql, php, redis etc.,) on a single VM
-- In virtualization concept space is wasted and vm's are very slow
-- VM's takes time to boot and restart

	COMPUTER  --> HARDWARE  -->  System HOST OS  -->  HYPERVISOR  -->  MULTIPLE VM'S(GUEST OS)  --> APPS

#### Docker
-- To overcome virtualization concept we have containerazation system.
-- Docker is a container management system. Container management is a thin virtualization
-- Docker is an open source platform that enables developers to build, deploy, run, update and manage containers
-- Container has only one application. It contains only lib and binary files.  It will take the required files from host OS.
   Container has no OS. It will use kernel of host os.
-- In dockerization space is not wasted because contaners take only required files and container are very fast. Fast performing.
-- Container has a layered architecture. Docker Container is build up of docker images.
-- We can run only one application in a container
-- Containers take very less time to boot and restart

	COMPUTER --> HARDWARE --> System HOST OS --> DOCKER ENGINE  --> CONTAINERS --> APPS

-- Docker container is built using docker images
-- Docker image is a source of container. We can build docker image using Dockerfile or we can download from dockerhub repository
-- Docker is a tool that is used to automate the deployment of applications in lightweight containers so that applications can work
   efficiently in different environments in isolation
-- All the dependencies for an application are bundled in the container. This means they can be easily moved between development,
   test, and production environments.


#### Docker Engine
-- The software that hosts the containers is called Docker Engine.
--


#### Docker Compose
-- Docker Compose is a tool for defining and running multi-container Docker applications. It uses YAML files to configure
   the application's services and performs the creation and start-up process of all the containers with a single command.
-- The docker-compose CLI utility allows users to run commands on multiple containers at once, examples building images,
   scaling containers, running containers that were stopped, and more.
-- The docker-compose.yml file is used to define an application's services and includes various configuration options.


#### Docker Volume
-- Docker Volume facilitates the independent persistence of data, allowing data to remain even after the container is deleted or re-created


#### Docker Swarm
-- Docker Swarm provides native clustering functionality for Docker containers, which turns a group of Docker engines into a single virtual Docker engine


#### Volume Mapping (or) Bind Mounts


#### Port Forwarding (or) Port Mapping


### to check docker version
docker version

### to pull a image from docker hub registery
docker pull phpmyadmin/phpmyadmin

### we create our own image using Dockerfile
### Dockerfile is a text file which contains instructions to create or build a image
docker build -t image_name .

### to run a image to create container
docker run [image_name or image_id]

### To run a image in deamon with port forwarding
docker run -d -p 80:8080 your_image_name

### docker-compose is a tool to build a image from Dockerfile which contains instructions
docker-compose up --build

### docker-compose in detach mode
docker-compose up -d --build

### docker-compose down
docker-compose down

### docker-compose down with deleting volumes
### docker volumes location -> /var/lib/docker/volumes
docker-compose down -v

### to remove all images and containers
docker system prune -a

### to show all images
docker images -a

### to show all containers (exited and up)
docker ps -a

### docker ps (currently running containers)
docker ps

### to remove a container
docker rm [container_id or container_name]

### to remove a image
docker rmi [image_id or image_name]

### to inspect a docker running container
docker inspect [container_id or container_name]

### to login to docker container
docker exec -it (container_id) /bin/bash


### To dump a sql file from db docker container
docker exec -it db  mysqldump -ularavel5 -p laravel5 > laravel5.sql
