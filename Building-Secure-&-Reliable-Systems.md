![image](https://user-images.githubusercontent.com/32587640/164628513-7e6e6b37-e8ca-4fad-ad6a-abf0ac98c675.png)

# Part - 1. 

The first part of the book explains why it is important to build reliable and secure systems and the various threats that information systems can face. Individuals or groups seeking to exploit vulnerabilities in information systems are called adversaries, and of course they can take many forms. From hackers to hacktivists to insiders, it is important to understand that there is no single version of a "hacker" or "criminal" who is trying to attack a system. Their backgrounds and motives will vary, so keeping an open mind is essential when building reliable and secure systems.

## Chapter - 3. Safe Proxies

Safe proxies are a framework that allows authorized persons to access or modify the state of physical servers, virtual machines, or particular applications. 

Benefits to using proxies:

- A central point to enforce multi-party authorization (MPA),2 where we make the access decisions for requests that interact with sensitive data
- Administrative usage auditing, where we can track when a given request was performed and by whom
- Rate limiting, where changes like a system restart take effect gradually, and we can potentially restrict the blast radius of a mistake
- Compatibility with closed-source third-party target systems, where we control the behavior of components (that we cannot modify) through additional functionality in the proxy
- Continuous improvement integration, where we add security and reliability enhancements to the central proxy point

Downsides and potential pitfalls:

- Increased cost, in terms of maintenance and operational overhead.
- A single point of failure, if either the system itself or one of its dependencies is unavailable.
- A policy configuration for access control, which can be a source of errors itself.
- A central machine that an adversary could take control of. 
- Resistance to change, as users may wish to connect directly to production systems.

![image](https://user-images.githubusercontent.com/32587640/164645077-5e30433a-bd37-4a4c-9b2d-208285f098d3.png)

Using safe proxies is one way to add logging and multi-party authorization to a system. Proxies can thus help make your systems more secure and more reliable. This approach can be a cost-effective option for an existing system, but will be much more resilient. if you’re starting a new project, you should ideally build your system architecture using frameworks that integrate with logging and access control modules