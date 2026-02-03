# Containerization and Docker
## Has been around for a while... A brief history of Unix Containerization 
* 1979 Chroot (Unix V7) 
> Restricted File Access

* 2000: FreBBelk Jails
> Process and network isolation

* 2004: Solaris Zones
> Resource and OS level virtualization

* 2008: LXC (Linux Containers)
> Cgroups and Namespaces in Kernel

* Docker
> User-friendly packaging and CLI

## The Problem:
* **Concept**: Software dependencies carry across environments
* **Context**: A developer hands a laptop to a server admin because the code works locally but fails in production
* **Solution**: Containerization packages code + dependecies togethre into a single unit



## VMs vs Containers (Archetecture)

* VM: (Heavy)
> application that sits on an OS

> Comes through one piece of hardware

> Prox --> Enterprise based

> For persistence

* Containers: (Light)
> They are their own processes

> anything running on your box is an allocation to ram

> Docker resides inside containers

> launch containers off images

> Has problems but solves a lot of problems

* **Key Point**: Containers share host OS kernel; VMs require a full OPerating System for every instance

## The power of Containers

* Microservices: Breaking monoliths into independent services 
* Orchestrations: Managing thousands of contaianers automatically
* CI/CD Pipelines: Ephermeral build environments that vanish after testing
* AI/ML: Packaging complex Python/CUDA dependencies

## Key terminology: Image vs container
* Image (The class/ Cookie Cutter)
> Read only template

> Built from immutable layers

* Container (The Object/ Cookie)
> Runnable instance

> You can run multiple instances from one image

> If you delete a container, the image remains

> If there is a bad batch, bring down the bad ones and bring up the good ones

## Key Terminology: Dockerfile
* Dockerfile (Recipe)
> What you need in order to build an image

## Key Teminology: Networking And Isolation
* Networking (Port mapping) 

* Isolation (PID Namespace)

* You will have a port, inside there will also be a port(where your services are) They are isolated from the docker. To get in and out you use port mapping


## Docker installation
* post install and permission
* RUNS AT ROOT
* Add user to docker group
* command: sudo usermod -aG docker $USR

## Workflow
* Code: Write app and dockerfile
* Build: Compile into image
* Run: execute image as a container
* Push: Share images via registries

## Step 1: Writing a Dockerfile
## sTEP 2: Building the image
* Command: 
> docker build -t my-web-app
## Step 3: running the container

## Docker compose
* has multiple apps in one image
> Python, database, web --> Three images --> Can all go into one docker compose











