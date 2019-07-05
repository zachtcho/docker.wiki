
https://docs.docker.com/storage/storagedriver/

Docker Image
A Docker image is built up from a series of layers. Each layer represents an instruction in the image’s Dockerfile. Each layer except the very last one is read-only. 

Layer
This Dockerfile contains four commands, each of which creates a layer.

docker container
When you create a new container, you add a new writable layer on top of the underlying layers. This layer is often called the “container layer”. 

Dockerfile

Docker Hub vs. customer registry

Docker client

Docker daemon (= Docker Engine ?) (refer to https://docs.docker.com/develop/sdk/)

==> no, Docker Engine contains, daemon, Restful API, and CLI

daemon configuration file (JSON)

task: a single container running in a service.

swarm: Multi-container, multi-machine applications are made possible by joining multiple machines into a “Dockerized” cluster called a swarm.

node: The machines in a swarm can be physical or virtual. After joining a swarm, they are referred to as nodes.

swarm manager, (swarm) worker

docker-compose YAML file

stack:  stack is a group of interrelated services that share dependencies, and can be orchestrated and scaled together. A single stack is capable of defining and coordinating the functionality of an entire application (though very complex applications may want to use multiple stacks).

Docker Machine: Docker Machine is a tool that lets you install Docker Engine on virtual hosts, and manage the hosts with docker-machine commands. You can use Machine to create Docker hosts on your local Mac or Windows box, on your company network, in your data center, or on cloud providers like Azure, AWS, or Digital Ocean.

