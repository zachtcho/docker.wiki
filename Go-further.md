
https://ithelp.ithome.com.tw/users/20103456/ironman/1320

### 2019/06/16 (Day1 ~ Day3)

Namespace, Cgroup of Linux kernel

### 2019/06/17 (Day4)

docker search, pull, images, run, ps

### 2019/06/19 (Day5 ~ Day6)

Dockerfile, push (docker.io)

(in RedHat RHEL 7.6, it access "registry.access.redhat.com" rather than "docker hub"; with the help from Stack Overflow...)

(to solve "denied: requested access to the resource is denied")

(added zachtcho as Collaborators, not sure if it matters)

docker tag image-id docker.io/dockerhubusername/dockerhubreponame:mytag

docker login **docker.io**

docker push docker.io/dockerhubusername/dockerhubreponame:mytag

### 2019/06/20 (Day7 ~ Day10)

Change:

$ docker run -d -p 5000:5000 -v /home/user1/storage:/var/lib/registry --name registry registry:2

To:

$ docker run -d -p 5000:5000 -v /home/user1/storage:/tmp/registry --name registry registry:2

(Day10: the sample Dockerfile to build Docker image from Docker Cloud doesn't work.)

### 2019/06/21 (Day11 ~ Day12)

### Reference
There are several categories under Docker docs (https://docs.docker.com):
* Guides
* Produce manuals
* Glossary
* Reference
* Samples

Guides // Get started // Get started with Docker // Part 2: Containers

(Only read, but didn't practice all commands)

### 2019/06/24 (Day13 ~ Day14)
(w/ curl)
* Docker Restful API (Docker Engine API)
* 3rd party jar to call Docker Restful API
* (Docker Doc) Docker Engine SDKs (Go, Python)
* Unofficial libraries (for C, C++, ...)

### 2019/06/25

Guides // Get started // Get started with Docker // Part 2: Containers

(follow the document)

### 2019/06/26

Guides // Get started // Get started with Docker // Part 3: Services

docker swarm init --advertise-addr 10.162.247.143 (/etc/docker/daemon.json "ive-restore":false)

### 2019/06/27, 28

Guides // Get started // Get started with Docker // Part 4: Swarms

start docker w/o sudo: add user to dockerroot, rather than docker group

(try: http://ip-addr:4000 as docker-compose.yml specified 4000:80)

### 2019/07/04

Guides // Get started // Get started with Docker // Part 5: Stacks

### 2019/07/05

Guides // Get started // Docker Overview

review Guides // Get started

problem of persist data of myvm1

