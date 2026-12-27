> <br /> **Table of Contents** :
>
> *[1. What is Docker?](#what_is_docker)* <br />
> *[2. Difference Between Docker and Virtual Machine](#docker_vs_vm)* <br />
> *[3. How Does Docker Work?](#how_docker_works)* <br />
> *[4. Docker Architecture](#docker_architecture)* <br />
> *[5. Advanced Docker Components](#advanced_docker_components)* <br />
> *[6. Additional Notes (Docker by Mosh)](#docker_by_mosh)* <br />
> <br />

<br />
<br />

# 1. What is Docker? <a id="what_is_docker"></a>

**Docker** is a software platform based on **OS-level virtualization** that allows IT organizations to easily create, deploy, and run applications in **Docker containers**, which have all the dependencies within them.

The **container** itself is really just a very lightweight package that has all the instructions and dependencies such as frameworks, libraries, and bins within it. The container itself can be moved from one environment to another very easily.

You can use Docker in multiple stages of your DevOps cycle, but it is especially valuable in the **deployment stage** because when you deploy your solution, you want a guarantee that the code that has been tested will actually work in the production environment. In addition to that, having a container running the solution during building and testing is also beneficial because you can validate your work in the same environment used for production.

<br />
<br />

# 2. Difference Between Docker and Virtual Machine <a id="docker_vs_vm"></a>

![Docker vs Virtual Machine](./images/docker_img_0.jpeg "Docker vs Virtual Machine")

<br />

Unlike **Hypervisors**, which are used for creating VMs (Virtual Machines), virtualization in Docker is performed at the **operating system level**, using **Docker containers**.

Docker containers run on top of the host's Operating System. This helps improve efficiency. Containers are isolated from each other, but because they share the host's kernel, Virtual Machines generally provide **stronger isolation**. Moreover, we can run more containers on the same infrastructure than we can run Virtual Machines because containers use fewer resources.

<br />
<br />

# 3. How Does Docker Work? <a id="how_docker_works"></a>

Docker works via a **Docker Engine** that is composed of two key elements: a **server** and a **client**, and they communicate via **REST API**.

<br />
<br />

# 4. Docker Architecture <a id="docker_architecture"></a>

Now let's talk about the main components in the Docker Architecture:

<br />

![Docker Architecture](./images/docker_img_1.png "Docker Architecture")

<br />

## Docker Engine

Docker is a **client-server** type of application, which means we have clients who relay requests to the server. The **Docker daemon** (a program that runs as a background process) called `dockerd` is the Docker Engine which represents the server. The Docker daemon and the clients can be run on the same or a remote host, and they communicate through command-line client binary instructions as well as a full RESTful API to interact with `dockerd`.

<br />

## Docker Image

A **Docker image** is a read-only template used to create a Docker container. The instructions to build an image are written in a text file called a **`Dockerfile`**, which has its own syntax (YAML is used for Docker Compose, not for images). Once built, the image can be stored in a Docker registry.

A Docker image has several key **layers**, and each layer depends on the layer below it. Image layers are created from the instructions in the `Dockerfile` and are **read-only**. Instructions that change files (`RUN`, `COPY`, `ADD`) create filesystem layers, while others such as `CMD` only add metadata. You start with your **base layer**, which typically has your base image and base operating system, and then you have layers of dependencies above that.

<br />

![Docker Image Layers](./images/docker_img_2.jpeg "Docker Image Layers")

**Note** : The image above shows `PULL . /file`, but `PULL` is not a Dockerfile instruction. The correct instruction to add files is `COPY . /file`. Also, `RUN` executes a command while building the **image**, not the container.

<br />

What's interesting is that if a layer changes, that layer and all the layers above it have to be **rebuilt**. An existing image itself cannot be modified: your changes go into new layers on top of it, which form a new image.

<br />

## Docker Registry

The **Docker registry** is where you host various types of images and distribute them from. One way to start managing a registry is to use the publicly accessible **Docker Hub** registry, which is available to anybody. You can also create your own internal registry that holds both public and private images. The commands used to interact with the registry are `push` and `pull`.

<br />

## Docker Container

The **Docker container** is an executable package of an application and its dependencies. It provides all the instructions for the solution you're looking to run. It is lightweight due to built-in structural efficiency and is inherently portable.

A running container is isolated from the unique setup of the host, unlike a non-containerized environment. However, it still shares the host's **kernel**, so the security of the host matters. Containers share the host's memory and use only what they need (limits can be set), whereas a Virtual Machine is typically allocated a defined amount of memory.

The container is built using Docker images, and the command to create and start a container from an image is `docker run`.

<br />

![Docker Container Run Flow](./images/docker_img_3.jpeg "Docker Container Run Flow")

**Note** : The folder in the image above is labelled "Read-only", but the container layer is **read-write**, as its text says. Also, the command is lowercase : `docker`.

<br />

Consider a basic example of the Docker `run` command for starting a single container from the `redis` image:

```bash
docker run redis
```

If you don't have the `redis` image installed locally, it will be pulled from the registry. After this, a new container is created and started, so you can start using it. Docker gives the container a random name unless you set one with `--name`.

<br />
<br />

# 5. Advanced Docker Components <a id="advanced_docker_components"></a>

## 1. Docker Compose

**Docker Compose** (`docker compose`, formerly `docker-compose`) is designed for running **multiple containers as a single service**. It does so by running each container in isolation while allowing the containers to interact with one another. Compose environments are written using **YAML**.

**Example use case:** If you are running an Apache server with a database and need to spin up additional containers for additional services without starting each one separately, you can define them together using Docker Compose.

<br />

## 2. Docker Swarm

**Docker Swarm** is a service for containers that allows IT administrators and developers to create and manage a **cluster of swarm nodes** within the Docker platform. Each node of a Docker Swarm is a Docker daemon, and all Docker daemons interact using the Docker API.

A swarm consists of two types of nodes:

- **Manager Node**: Maintains cluster management tasks.
- **Worker Node**: Receives and executes tasks from the manager node.

<br />
<br />

# 6. Additional Notes (Docker by Mosh) <a id="docker_by_mosh"></a>

**Simply Remember** : Docker is a platform for building, running, and shipping applications in a consistent manner — if your application works on your development machine, it will run and function the same way on other machines.

## Why Do We Need Docker?

If you have been developing software for a while, you've probably come across the situation where your application works on your development machine but doesn't work somewhere else. This usually happens because of:

- One or more files are missing from the deployment.
- Software version mismatch.
- Different configuration settings.

Docker solves this by packaging everything the application needs and running it anywhere on any machine with Docker. For example, if your application needs a specific version of **Node** and **MongoDB**, all of these are included in the application package. Docker packs all dependencies and runs the application in an isolated environment called a **Docker Container**.

<br />

## Containers vs Virtual Machines

A **Virtual Machine** is an abstraction of a machine (physical hardware).

**Problems with Virtual Machines:**

- Each VM needs a full-blown OS.
- Slow to start.
- Resource intensive.

**Containers, on the other hand:**

- Allow running multiple apps in isolation, just like VMs.
- Are much more lightweight.
- Use the OS of the host.
- Start quickly.
- Need fewer hardware resources.

<br />

## Docker Architecture & OS Kernel

Docker has a **Client-Server Architecture** where the client component talks to the server component (**Docker Engine**) through a **REST API**.

Unlike a Virtual Machine, a container does not have a full-blown operating system; instead, all containers on a host share the **kernel** of the host OS. A **kernel** is the core of an operating system that manages all hardware of the system, including memory, CPU, and other resources.

Every operating system has its own kernel with different APIs, which affects which containers can run on each OS:

- **Linux**: Can only run **Linux containers** natively.
- **Windows**: Can run both **Linux and Windows containers** (Linux containers run on a real Linux kernel provided by WSL 2 or a Hyper-V virtual machine).
- **macOS**: Has its own kernel that does not have native support for container applications, so Docker on Mac uses a **lightweight Linux Virtual Machine** to run Linux containers.

<br />

**Ref** : [*Simplilearn - What is Docker*](https://www.simplilearn.com/tutorials/docker-tutorial/what-is-docker) | [*Guru99 - Docker Tutorial*](https://www.guru99.com/docker-tutorial.html)

---
