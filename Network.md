```
Note: These are questions I faced during the interview process!
```

#### What is a subnet mask?

A subnet mask is a 32-bit number created by setting host bits to all 0s and setting network bits to all 1s. In this way, the subnet mask separates the IP address into the network and host addresses.

The “255” address is always assigned to a broadcast address, and the “0” address is always assigned to a network address. Neither can be assigned to hosts, as they are reserved for these special purposes.

The IP address, subnet mask, and gateway or router comprise an underlying structure—the Internet Protocol—that most networks use to facilitate inter-device communication.

#### What is DHCP & architecture?

Dynamic Host Configuration Protocol (DHCP) is a network management protocol used in TCP/IP networks to dynamically assign IP addresses and other related configuration information to network devices.

Dynamic Host Configuration Protocol(DHCP) is an application layer protocol which is used to provide: 
 
- Subnet Mask (Option 1 – e.g., 255.255.255.0)
- Router Address (Option 3 – e.g., 192.168.1.1)
- DNS Address (Option 6 – e.g., 8.8.8.8)
- Vendor Class Identifier (Option 43 – e.g., ‘unifi’ = 192.168.1.9 ##where unifi = controller)

DHCP is based on a client-server model and based on discovery, offer, request, and ACK. 

DHCP port number for the server is 67 and for the client is 68. 
It is a Client-server protocol that uses UDP services. 
An IP address is assigned from a pool of addresses. 
In DHCP, the client and the server exchange mainly 4 DHCP messages in order to make a connection, also called the DORA process, but there are 8 DHCP messages in the process. 

These messages are given as below:

1. DHCP discovers the message
2. DHCP offers a message
3. DHCP request message
4. DHCP acknowledgment message
5. DHCP negative acknowledgment message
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

The TCP/IP model is the conceptual model and set of communications protocols used in the Internet and computer networks. The TCP/IP model describes communication between two points using TCP/IP protocols.

![image](https://user-images.githubusercontent.com/32587640/167078661-2bd7eba3-97fd-48b1-8317-024db82abf7a.png)

Data Encapsulation is adding a bit of additional information to the user data packet and preparing the information for being delivered in the network.
Each layer adds its own information to the data and passes the result to the next layer.

![image](https://user-images.githubusercontent.com/32587640/167078925-6d526aeb-87f3-40d8-ad19-b372274488b9.png)

Application Layer

The Application layer includes the protocols used by most applications for providing user services or exchanging application data over the network connections established by the lower-level protocols. The application layer in the TCP/IP model is often compared as equivalent to a combination of the Session, Presentation, and Application layers of the OSI model.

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
- TCP/IP follows a horizontal approach.
- TCP/IP uses both session and presentation 
- layer in the application layer itself
- TCP/IP developed protocols then model.

OSI:

- OSI refers to Open Systems Interconnection.
- OSI has 7 layers
- OSI follows a vertical approach.
- OSI uses different session and presentation layers
- OSI developed a model and then a protocol.

![image](https://user-images.githubusercontent.com/32587640/167079919-73963bf2-e23d-482e-bcae-7e05e6673747.png)

#### What is DNS & DNS architecture?

A DNS, short for a domain name system, is used to resolve a particular domain name to its IP equivalent.
Domain names (e.g. epam.com) are simply used to be more easily read and remembered by humans, however, all domain names are associated with a particular IP address. This can be compared to a phonebook where a person's name would correspond to the domain name (e.g. yourwebsite.com) and their phone number would correspond to the website's IP (e.g. 159.x.x.x).

![image](https://user-images.githubusercontent.com/32587640/167081118-c39b540f-5dcc-4cf6-8474-e7207becf394.png)

DNS resolving steps

- Website request
- Ask resolver
- Ask the root server
- Ask the TLD server
- Ask authoritative name servers
- Cache the IP and return it to the browser

![image](https://user-images.githubusercontent.com/32587640/167081375-960ee66b-5c8b-4af1-9f7f-0318b31d3a04.png)

DNS records

![image](https://user-images.githubusercontent.com/32587640/167082749-db07ec79-6fee-48a1-ae16-1429e942bb69.png)

#### What is multicast routing?
#### What is TCP Three-Way Handshake?
#### How to calculate subnets and hosts using a subnet mask
#### Difference between TCP and UDP
#### What happens when you enter google.com. 

---

### Version Control Systems

#### Explain the difference between a centralized and distributed version control system (VCS)

The main difference between centralized & decentralized is that a centralized version control system has only one master server, which stores a copy of the project with the necessary information: history of commits, git logs, etc on itself. But decentralized version control system has a lot of middle-points of server/hosts where a copy of the project can be stored with the necessary information, and the actions of developers can be divided: on one host developers can only commit their code, on the next one developer can push or pull changes for the remote repository. 

#### Explain the difference between git fetch and git pull

Git fetch command means that all changes detected in the remote repository can be fetched to the local repository but not merged into local files, but pull means that all changes that have been detected in the remote repository will be merged into local files by replacing information.  

#### What is Git stash? 

Git stash is a built-in command with the distributed version control tool in Git that locally stores all the most recent changes in a workspace and resets the state of the workspace to the prior commit state.

#### What is the difference between Git Merge and Git Rebase 

The main point is that merge is used for getting clear and understandable logs, we should use `merge` if we know that our git logs are important & other teammates will interact with them. But rebase command can be used when we totally sure that git logs are not so important and other people will not interact with them. All things in logs! 