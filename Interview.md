![image](https://user-images.githubusercontent.com/32587640/164398371-47a042b1-7d64-4280-881a-bebb8614d0ef.png)

## Questions faced during interview

### General

#### What are the fundamental differences between DevOps & Agile?

DevOps is a culture that allows the development and the operations team to work together. This results in continuous development, testing, integration, deployment, and monitoring of the software throughout the lifecycle. 

Agile is a software development methodology that focuses on iterative, incremental, small, and rapid releases of software, along with customer feedback. It addresses gaps and conflicts between the customer and developers.

DevOps addresses gaps and conflicts between the Developers and IT Operations.

#### What is the difference between continuous delivery and continuous deployment?

Continuous Delivery:

- Ensures code can be safely deployed on to production
- Ensures business applications and services function as expected
- Delivers every change to a production-like environment through rigorous automated testing

Continuous Deployment:

- Every change that passes the automated tests is deployed to production automatically
- Makes software development and the release process faster and more robust
- There is no explicit approval from a developer and requires a developed culture of monitoring

![image](https://user-images.githubusercontent.com/32587640/167071667-9a602283-db56-4ea2-8fa4-5d465bd3ead7.png)

#### What is the role of configuration management in DevOps?

Configuration management (CM) is basically a practice of systematic handling of the changes in such a way that system does not lose its integrity over a period of time. This involves certain policies, techniques, procedures, and tools for evaluating change proposals, managing them, and tracking their progress along with maintaining appropriate documentation for the same.

CM helps in providing administrative and technical directions to the design and development of the appreciation.

Role:

- Enables management of and changes to multiple systems.
- Standardizes resource configurations, which in turn, manage IT infrastructure.
- It helps with the administration and management of multiple servers and maintains the integrity of the entire infrastructure.

---

### Network

#### What is a subnet mask?

A subnet mask is a 32-bit number created by setting host bits to all 0s and setting network bits to all 1s. In this way, the subnet mask separates the IP address into the network and host addresses.

The “255” address is always assigned to a broadcast address, and the “0” address is always assigned to a network address. Neither can be assigned to hosts, as they are reserved for these special purposes.

The IP address, subnet mask and gateway or router comprise an underlying structure—the Internet Protocol—that most networks use to facilitate inter-device communication.

#### What is DHCP & architecture?

Dynamic Host Configuration Protocol (DHCP) is a network management protocol used in TCP/IP networks to dynamically assign IP addresses and other related configuration information to network devices.

Dynamic Host Configuration Protocol(DHCP) is an application layer protocol which is used to provide: 
 
- Subnet Mask (Option 1 – e.g., 255.255.255.0)
- Router Address (Option 3 – e.g., 192.168.1.1)
- DNS Address (Option 6 – e.g., 8.8.8.8)
- Vendor Class Identifier (Option 43 – e.g., ‘unifi’ = 192.168.1.9 ##where unifi = controller)

DHCP is based on a client-server model and based on discovery, offer, request, and ACK. 

DHCP port number for server is 67 and for the client is 68. 
It is a Client server protocol which uses UDP services. 
IP address is assigned from a pool of addresses. 
In DHCP, the client and the server exchange mainly 4 DHCP messages in order to make a connection, also called DORA process, but there are 8 DHCP messages in the process. 

These messages are given as below:

1. DHCP discover message
2. DHCP offer message
3. DHCP request message
4. DHCP acknowledgement message
5. DHCP negative acknowledgement message
6. DHCP decline
7. DHCP release
8. DHCP inform

![image](https://user-images.githubusercontent.com/32587640/167075606-20179e79-a05d-4503-b499-a23f692317ac.png)

![image](https://user-images.githubusercontent.com/32587640/167075632-c704963e-04c2-414d-aac2-a65e52e83fef.png)

#### What is the main job of the ARP?

Address Resolution Protocol is one of the most important protocols of the network layer in the OSI model which helps in finding the MAC(Media Access Control) address given the IP address of the system i.e. the main duty of the ARP is to convert the 32-bit IP address(for IPv4) to 48-bit address i.e. the MAC address.

![image](https://user-images.githubusercontent.com/32587640/167077448-ca7167a5-e9a0-4a5c-ad35-f7771a24cf59.png)

It is useful to:

- detect IP conflicts
- update other machines' ARP tables
- troubleshoot connection issues

ARP:

- The Reverse Address Resolution Protocol - translates Layer 2 addresses to Layer 3 addresses. It is obsolete and replaced by BOOTP, which was later superseded by the Dynamic Host Configuration Protocol (DHCP).
- ARP is vulnerable - it does not authenticate ARP requests and ARP responses. And since the network interfaces on computers support gratuitous requests/responses an ARP spoofing attack is possible.
- In IPv6 Neighbor Discovery Protocol and Secure Neighbor Discovery protocols are used instead of ARP

#### What is TCP/IP?

The TCP/IP model is the conceptual model and set of communications protocols used in the Internet and computer networks. TCP/IP model describes communication between two points using TCP/IP protocols.

![image](https://user-images.githubusercontent.com/32587640/167078661-2bd7eba3-97fd-48b1-8317-024db82abf7a.png)

Data Encapsulation is adding a bit of additional information to the user data packet and preparing the information for being delivered in the network.
Each layer adds its own information to data and passes the result to the next layer.

![image](https://user-images.githubusercontent.com/32587640/167078925-6d526aeb-87f3-40d8-ad19-b372274488b9.png)

Application Layer

The Application layer includes the protocols used by most applications for providing user services or exchanging application data over the network connections established by the lower level protocols. The application layer in the TCP/IP model is often compared as equivalent to a combination of the Session, Presentation, and Application layers of the OSI model.

Protocols:
HTTP, HTTPS, FTP, DHCP, DNS and etc

Transport Layer

The Transport layer is analogous to the transport layer of the OSI model. It is responsible for end-to-end communication and error-free delivery of data.

Important functions:

- Division into segments and number them to make a sequence.
- Delivery to the correct process on the destination machine.
- Arrival without any error.

Protocols:
TCP, UDP

Internet layer

The Internet layer has the responsibility of sending packets across potentially multiple networks. Internetworking requires sending data from the source
network to the destination network.

Important functions:

- Host addressing and identification.
- Packet routing.

Protocols:
IP, ARP, ICMP, IGMP

Data-link layer

Data-link layer defines how the data should be sent physically through the network. This layer is also called a network access layer.

Important functions:

- Physical addressing
- Framing packets
- Preparing packets for transmission
- Transmit the frames to the physical layer and over a transmission medium

Protocols:
Ethernet, Wi-Fi, xDSL

![image](https://user-images.githubusercontent.com/32587640/167079404-1972b665-2c0d-4976-bf4c-9aff64e47336.png)

![image](https://user-images.githubusercontent.com/32587640/167079460-94b84c59-72e3-409c-a665-80217a86065e.png)

Difference between OSI and TCP/IP models

TCP/IP:

- TCP refers to Transmission Control Protocol.
- TCP/IP has 4 layers.
- TCP/IP follow a horizontal approach.
- TCP/IP uses both session and presentation 
- layer in the application layer itself
- TCP/IP developed protocols then model.

OSI:

- OSI refers to Open Systems Interconnection.
- OSI has 7 layers
- OSI follows a vertical approach.
- OSI uses different session and presentation layers
- OSI developed model then protocol.

![image](https://user-images.githubusercontent.com/32587640/167079919-73963bf2-e23d-482e-bcae-7e05e6673747.png)

#### What is DNS & DNS architecture?

A DNS, short for domain name system, is used to resolve a particular domain name to its IP equivalent.
Domain names (e.g. epam.com) are simply used to be more easily read and remembered by humans, however, all domain names are associated with a particular IP address. This can be compared to a phonebook where a person's name would correspond to the domain name (e.g. yourwebsite.com) and their phone number would correspond to the website's IP (e.g. 159.x.x.x).

![image](https://user-images.githubusercontent.com/32587640/167081118-c39b540f-5dcc-4cf6-8474-e7207becf394.png)

DNS resolving steps

- Website request
- Ask resolver
- Ask root server
- Ask TLD server
- Ask authoritative name servers
- Cache the IP and return it to the browser

![image](https://user-images.githubusercontent.com/32587640/167081375-960ee66b-5c8b-4af1-9f7f-0318b31d3a04.png)

DNS records

![image](https://user-images.githubusercontent.com/32587640/167082749-db07ec79-6fee-48a1-ae16-1429e942bb69.png)

#### What is multicast routing?
#### What is TCP Three-Way Handshake?
#### How to calculate subnets and hosts using a subnet mask
#### Difference between TCP and UDP
#### What happen when you enter google.com. 

---

### Version Control Systems

#### Explain the difference between a centralized and distributed version control system (VCS)

The main difference between centralized & decentralized is that a centralized version control system has only one master server, which stores a copy of the project with the necessary information: history of commits, git logs, etc on itself. But decentralized version control system has a lot of middle-points of server/hosts where copy of project can be store with necessary information, and actions of developers can be divided: on one host developer can only commit their code, on the next one developer can push or pull changes for remote repository. 

#### Explain the difference between git fetch and git pull

Git fetch command means that all changes detected in the remote repository can be fetched to the local repository but not merged into local files, but pull means that all changes that have been detected in the remote repository will be merged into local files by replacing information.  

#### What is Git stash? 

Git stash is a built-in command with the distributed version control tool in Git that locally stores all the most recent changes in a workspace and resets the state of the workspace to the prior commit state.

#### What is the difference between Git Merge and Git Rebase 

The main point is that merge is used for getting clear and understandable logs, we should use `merge` if we know that our git logs are important & other teammates will interact with them. But rebase command can be used when we totally sure that git logs are not so important and other people will not interact with them. All things in logs! 

---

### Docker things

#### Explain the architecture of Docker
 
Docker uses a client-server architecture. 
The Docker client talks to the Docker daemon, which does the heavy lifting of building, running, and distributing your Docker containers. 
The Docker client and daemon can run on the same system, or you can connect a Docker client to a remote Docker daemon. 
The Docker client and daemon communicate using a REST API, over UNIX sockets or a network interface. 
Another Docker client is Docker Compose, which lets you work with applications consisting of a set of containers.

![image](https://user-images.githubusercontent.com/32587640/171599310-dc2fbc65-1e5d-4c1d-96a6-c264590839b9.png)

The Docker daemon
The Docker daemon (dockerd) listens for Docker API requests and manages Docker objects such as images, containers, networks, and volumes. A daemon can also communicate with other daemons to manage Docker services.

The Docker client
The Docker client (docker) is the primary way that many Docker users interact with Docker. When you use commands such as docker run, the client sends these commands to dockerd, which carries them out. The docker command uses the Docker API. The Docker client can communicate with more than one daemon.

Docker registries
A Docker registry stores Docker images. Docker Hub is a public registry that anyone can use, and Docker is configured to look for images on Docker Hub by default. You can even run your own private registry.

When you use the docker pull or docker run commands, the required images are pulled from your configured registry. When you use the docker push command, your image is pushed to your configured registry.

#### What are containers?

A container is a runnable instance of an image. You can create, start, stop, move, or delete a container using the Docker API or CLI. You can connect a container to one or more networks, attach storage to it, or even create a new image based on its current state.

By default, a container is relatively well isolated from other containers and its host machine. You can control how isolated a container’s network, storage, or other underlying subsystems

#### What are the advantages of Docker over virtual machines?

Docker

- Docker containers are process-isolated and don’t require a hardware hypervisor. 
- Docker is fast. Very fast. While a VM can take at least a few minutes to boot and be dev-ready, it takes anywhere from a few milliseconds to (at most) a few seconds to start a Docker container from a container image.
- Containers can be shared across multiple team members, bringing much-needed portability across the development pipeline. 

#### How exactly is docker technology different from virtualization? What are the benefits?

VMware emulates machine hardware whereas Docker emulates the operating system in which your application runs. 
Docker is a much more lightweight virtualization technology since it does not have to emulate server hardware resources.

![image](https://user-images.githubusercontent.com/32587640/171596382-144325d7-150b-43a0-8bf3-596ef1be653b.png)

#### How do we share Docker containers with different nodes?

Step 1: Create Independent Docker Volumes
We will start by creating independent volumes that are not related to any Docker container. To achieve this, we have the command docker volume create that was introduced in Docker 1.9 version. Enter the following command to create a volume named Step1DataVolume

```
$ docker volume create --name Step1DataVolume
$ mkdir Step1DataVolume
$ docker run -ti --rm -v Step1DataVolume:/Step1DataVolume ubuntu
$ echo "Step One Sample Text" > /Step1DataVolume/StepOne.txt
$ exit
$ docker volume inspect Step1DataVolume
$ docker run -ti --rm -v Step1DataVolume:/Step1DataVolume ubuntu
$ cat /Step1DataVolume/StepOne.txt
```

[more info](https://www.cloudsigma.com/sharing-data-between-docker-containers/)

#### What is the difference between container virtualization and regular hypervisor virtualization?
#### Best security practices in docker, docker-compose, dockerfile and etc
#### What is the difference between CMD and ENTRYPOINT in Dockerfile?

You cannot override the ENTRYPOINT instruction by adding command-line parameters to the docker run command. By opting for this instruction, you imply that the container is specifically built for such use.

ENTRYPOINT 

```Dockerfile
FROM ubuntu
MAINTAINER DevOps
RUN apt-get update
ENTRYPOINT ["echo", "Hello World"]
```

Command:

```sh
$ sudo docker build .
$ sudo docker images
$ sudo docker run [container_name] 

---

Hello world

---

$ sudo docker run [container_name] DevOps

--- 

Hello world DevOps
```
CMD 

```
FROM ubuntu
MAINTAINER DevOps
RUN apt-get update
CMD ["echo", "Hello World"]
```

Command:

```sh
$ sudo docker build .
$ sudo docker images
$ sudo docker run [image_name] 

---

Hello world

---

$ sudo docker run [image_name] hostname

---

kali Linux
```

#### What is the difference between ADD and COPY in Dockerfile?

COPY and ADD are both Dockerfile instructions that serve similar purposes. They let you copy files from a specific location into a Docker image.

COPY takes in an src and destination. It only lets you copy in a local or directory from your host (the machine-building the Docker image) into the Docker image itself.

```
COPY <src> <dest>
```

ADD  lets you do that too, but it also supports 2 other sources. First, you can use a URL instead of a local file/directory. Secondly, you can extract tar from the source directory into the destination.

```
ADD <src> <dest>
```

#### Multi stages in Dockerfile 

With multi-stage builds, you use multiple FROM statements in your Dockerfile. Each FROM instruction can use a different base, and each of them begins a new stage of the build. You can selectively copy artifacts from one stage to another, leaving behind everything you don’t want in the final image. To show how this works, let’s adapt the Dockerfile from the previous section to use multi-stage builds.

Dockerfile:

```Dockerfile
# syntax=docker/dockerfile:1
FROM golang:1.16
WORKDIR /go/src/github.com/alexellis/href-counter/
RUN go get -d -v golang.org/x/net/html  
COPY app.go ./
RUN CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o app .

FROM alpine:latest  
RUN apk --no-cache add ca-certificates
WORKDIR /root/
COPY --from=0 /go/src/github.com/alexellis/href-counter/app ./
CMD ["./app"]  
You only need the single Dockerfile. You don’t need a separate build script, either. Just run docker build.
```

```sh
 docker build -t alexellis2/href-counter:latest .
```

#### CI/CD

#### Can you explain the architecture of Jenkins? 

The architecture of Jenkins is divided into a few components: 

- End users/Browsers
- Agents
- Command-line CLI
- Web user interface 
- HTTP endpoints 
- Remoting 
- Stapler: security, routing, requests processing 
- Business layer: models, processing, scheduling 
- Storage layer: XML files on JENKINS_HOME  

Architecture diagram 

  ┌─────────────────────────────────────────┐   ┌─────────────────────┐   ┌─────────────┐
  │    Automation, machine to machine       │   │ End users/Browsers  │   │    Agents   │
  │    command line prompt (curl, wget..)   │   │                     │   │             │
  └─────────▲─────────────────────▲─────────┘   └───────────▲─────────┘   └───────▲─────┘
            │                     │                         │                     │
            │                     │                         │                     │
            │                     │                         │                     │
┌───────────▼───────────┬─────────▼───────────┬─────────────▼───────────┬─────────▼──────┐
│   Command line CLI    │   HTTP Endpoints    │  Web user interface     │    Remoting    │
├───────┬───────────────│                     │                         │                │
│  SSH  │   websocket   │                     │  (Jelly /Groovy views)  │                │
│       │   or HTTP     │                     │                         │                │
│       ├───────────────┴─────────────────────┴─────────────────────────┤                │
│       │                                                               │                │
│       │       Stapler: security, routing, requests processing         │                │
│       │                                                               │                │
├───────┴───────────────────────────────────────────────────────────────┴────────────────┤
│                                                                                        │
│                       Business layer: models, processing, scheduling                   │
│                                                                                        │
├────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                        │
│                      Storage layer: XML files on JENKINS_HOME                          │
│                                                                                        │
└────────────────────────────────────────────────────────────────────────────────────────┘

#### Tell me about different strategies for deploying to a different environment   

There are many different approaches to branching, but we can set upping different branches in Code Version Control System with many triggers: create branch for QA, Testing group, DevOps, Developers and etc after triggering some action it will pull our code for example into Jenkins or Github Action, where we can manipulate them in future, deploy code to the necessary environment, run tests, and etc

---

### Clouds

#### What is the difference between AWS regions and availability zones?

AWS regions mean that EC2 or host or server will be geographically located in chosen AWS region/Datacenter, but an availability zone means some kind of isolation from different networks and located in the AWS region.

---

### SysOps
 
#### Linux system administration commands
#### What is load average in Linux top command?

---

### Kubernetes 

#### What is Kubernetes?
#### How are Kubernetes and Docker related?
#### What are the main components of Kubernetes architecture?
#### What is a cluster of containers in Kubernetes? 
#### What is a node in Kubernetes?
#### Explain the working of the master node in Kubernetes?
#### What is a pod in Kubernetes?

---

### Resources

- [Top 85+ DevOps Interview Questions and Answers for 2022](https://www.simplilearn.com/tutorials/devops-tutorial/devops-interview-questions)
- [Top DevOps Interview Questions You Must Prepare In 2022](https://www.edureka.co/blog/interview-questions/top-devops-interview-questions-2016/)
- [DevOps Interview Questions](https://www.interviewbit.com/devops-interview-questions/#infrastructure-as-code-concept)
- [Ультимативный гайд по собеседованию DevOps-инженеров — что спрашивать и к чему готовиться](https://habr.com/ru/company/rebrainme/blog/527782/)
- [Load Average в Linux: разгадка тайны](https://habr.com/ru/company/vk/blog/335326/)
- [Understanding Kubernetes Architecture](https://www.simplilearn.com/tutorials/kubernetes-tutorial/kubernetes-architecture)