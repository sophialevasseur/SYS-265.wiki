# Has been around for a while... A brief history of Unix Containerization 
* 1979 Chroot (Unix V7) 
  * Restricted File Access
* 2000: FreBBelk Jails
  * Process and network isolation
* 2004: Solaris Zones
  * Resource and OS level virtualization
* 2008: LXC (Linux Containers)
  * Cgroups and Namespaces in Kernel
* Docker
  * User-friendly packaging and CLI

***
<img width="1086" height="211" alt="{04606089-873E-4709-9D42-861910381553}" src="https://github.com/user-attachments/assets/29c74959-a4a9-40d1-a393-c29dcb548cef" />

***

# The Problem: "It works on my machine"
* **Concept**: Software dependencies carry across environments (Dev, QA, Prod)
* **Context**: A developer hands a laptop to a server admin because the code works locally but fails in production
* **Solution**: Containerization packages code + dependencies (libs, binaries, config) together into a single unit.

# VMs vs Containers (Architecture)

***
<img width="1076" height="407" alt="{E8EE8C88-5C29-444B-A6D2-B218919D25BE}" src="https://github.com/user-attachments/assets/8f60a34c-2e63-4db0-bdb9-b50c620491e2" />

***

* **Key Point**: Containers share the Host OS kernel; VMs require a full Operating System stack for every instance

# The power of Containers: Real World Applications

* **Microservices**: Breaking monoliths into independent services 
* **Orchestrations**: Managing thousands of contaianers automatically
* **CI/CD Pipelines**: Ephermeral build environments that vanish after testing
* **AI/ML**: Packaging complex Python/CUDA dependencies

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











