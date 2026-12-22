# Docker

Full Docker notes in my own words, in the order of the [GeeksforGeeks Docker tutorial](https://www.geeksforgeeks.org/devops/docker-tutorial/). Examples were run on Docker 29; blocks starting with `# no-run` were only syntax-checked.

Short on time? Read [`notes.md`](notes.md), the whole of Docker on one page.

| # | Section | What you learn | Quick view |
|---|---|---|---|
| 01 | [Docker introduction](01-introduction/README.md) | What Docker is, how to install it, how it works inside | [notes](01-introduction/notes.md) |
| 02 | [Docker commands](02-docker-commands/README.md) | The commands you use every day | [notes](02-docker-commands/notes.md) |
| 03 | [Dockerfile and Images](03-dockerfile-and-images/README.md) | Build images, and make them small and safe | [notes](03-dockerfile-and-images/notes.md) |
| 04 | [Docker Hub](04-docker-hub/README.md) | Pull, push and publish images | [notes](04-docker-hub/notes.md) |
| 05 | [Docker Compose](05-docker-compose/README.md) | Run a whole app from one file | [notes](05-docker-compose/notes.md) |
| 06 | [Docker Engine and Storage](06-engine-and-storage/README.md) | Where data lives, and how to back it up | [notes](06-engine-and-storage/notes.md) |
| 07 | [Docker networking](07-networking/README.md) | Connect containers and publish ports | [notes](07-networking/notes.md) |
| 08 | [Docker Registry](08-docker-registry/README.md) | Run your own image registry | [notes](08-docker-registry/notes.md) |
| 09 | [Docker Volumes](09-docker-volumes/README.md) | Keep and share data | [notes](09-docker-volumes/notes.md) |
| 10 | [Docker Swarm and security](10-swarm-and-security/README.md) | Many hosts as one, and locking containers down | [notes](10-swarm-and-security/notes.md) |
| 11 | [Docker vs Kubernetes](11-docker-vs-kubernetes/README.md) | Comparison, troubleshooting and 30 interview questions | [notes](11-docker-vs-kubernetes/notes.md) |

## All topics

### 01. Docker introduction

- [Docker introduction](01-introduction/01-docker-introduction.md)
- [Installing Docker (Ubuntu, Mac, Windows)](01-introduction/02-installing-docker.md)
- [Docker architecture](01-introduction/03-docker-architecture.md)

### 02. Docker commands

- [Docker commands: the map and image commands](02-docker-commands/01-docker-commands.md)
- [Container lifecycle](02-docker-commands/02-container-lifecycle.md)
- [Inspect, logs, stats, copy and clean up](02-docker-commands/03-inspect-logs-copy-cleanup.md)
- [Running commands inside a container](02-docker-commands/04-running-commands-inside-a-container.md)

### 03. Dockerfile and Images

- [What is a Dockerfile?](03-dockerfile-and-images/01-what-is-a-dockerfile.md)
- [Dockerfile syntax](03-dockerfile-and-images/02-dockerfile-syntax.md)
- [What is a Docker image?](03-dockerfile-and-images/03-what-is-a-docker-image.md)
- [How to optimize a Docker image](03-dockerfile-and-images/04-optimize-an-image.md)
- [How to build a web server image](03-dockerfile-and-images/05-build-a-web-server-image.md)

### 04. Docker Hub

- [What is Docker Hub?](04-docker-hub/01-what-is-docker-hub.md)
- [Log in, pull and push](04-docker-hub/02-login-pull-and-push.md)
- [Publishing an image to Docker Hub](04-docker-hub/03-publishing-an-image.md)

### 05. Docker Compose

- [Introduction to Docker Compose](05-docker-compose/01-introduction-to-docker-compose.md)
- [Running a multi-container application](05-docker-compose/02-multi-container-application.md)
- [Compose for development and production (my addition)](05-docker-compose/03-compose-dev-and-production.md)

### 06. Docker Engine and Storage

- [Docker storage: the big picture](06-engine-and-storage/01-docker-storage-overview.md)
- [Backing up a container](06-engine-and-storage/02-backing-up-a-container.md)
- [Managing volumes with the CLI](06-engine-and-storage/03-managing-volumes-with-the-cli.md)

### 07. Docker networking

- [Docker networking overview](07-networking/01-docker-networking-overview.md)
- [Docker ports](07-networking/02-docker-ports.md)
- [Creating a network and connecting a container](07-networking/03-create-network-and-connect-container.md)
- [Connecting two containers over the same network](07-networking/04-connect-two-containers.md)
- [Default bridge networking](07-networking/05-default-bridge-networking.md)
- [Pi-hole home network with Docker](07-networking/06-pi-hole-home-network.md)

### 08. Docker Registry

- [What is a Docker registry?](08-docker-registry/01-what-is-a-registry.md)
- [Using public repositories](08-docker-registry/02-public-repositories.md)
- [Private registries](08-docker-registry/03-private-registries.md)
- [Create a private repository and push an image](08-docker-registry/04-create-a-private-registry.md)

### 09. Docker Volumes

- [What is a Docker volume?](09-docker-volumes/01-what-is-a-volume.md)
- [Mounting a volume in a container](09-docker-volumes/02-mounting-a-volume.md)
- [Sharing data between containers](09-docker-volumes/03-sharing-data-between-containers.md)
- [Bind mounts](09-docker-volumes/04-bind-mounts.md)
- [Volumes vs bind mounts](09-docker-volumes/05-volumes-vs-bind-mounts.md)

### 10. Docker Swarm and security

- [Docker Swarm](10-swarm-and-security/01-docker-swarm.md)
- [Docker security best practices](10-swarm-and-security/02-security-best-practices.md)
- [Docker security tools](10-swarm-and-security/03-security-tools.md)

### 11. Docker vs Kubernetes

- [Docker vs Kubernetes](11-docker-vs-kubernetes/01-docker-vs-kubernetes.md)
- [Troubleshooting guide (my addition)](11-docker-vs-kubernetes/02-troubleshooting-guide.md)
- [Docker interview questions (my addition)](11-docker-vs-kubernetes/03-interview-questions.md)
