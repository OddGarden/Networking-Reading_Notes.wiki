# [Computer Network - AAA (Authentication, Authorization and Accounting)](https://www.geeksforgeeks.org/computer-network-aaa-authentication-authorization-and-accounting/)

> AAA (Authentication, Authorization and Accounting): This is a framework used to provide extra security to ensure that only authorized authenicated persons can have access to a device. It also ensures that packets in the network are encrypted so that other persons are unable to capture sensitive information.

- Explain each of the three A’s as you would to a non-technical family member. Use an analogy or a story.
  - Authentication:
    - Who is permitted to use the network resources
    - Takes all identifying information on who tried to access a resource regardless of valid or not request
    - A default or customized authetication method is used to authenicate users.

  - Authorization:
    - What is a user permitted to to.
    - Enforces policies on the network resources after a user has been granted access. 
    - The idea is to access only the data needed to sucessfully complete the job description.

  - Accounting: 
    - Captures the actions performed while accessing the network.
    - Monitor the events performed by a user such as how long the user has access to the network.

- AAA implementation types:
  - Local database:
    - Use the local running configuration of the router or switch to implement AAA.
    - Create a list of users for authentication then provide privilege levels for authorization.

  - ACS server
    - Use an external ACS server where AAA configuration is required for the router and ACS server
    - Configure user and separate method list for authentication, authorization and accounting.
    - The client or Network Access Server (NAS) sents authentication request to ACS server. The ACS server makes the decision on user access 
      based on their credentials.
  
- What should the administrator do if the ACS server fails to authenticate a user during AAA implementation?
  - Adminstrators should configure the ACS sever to use local database as a backup incase of failure.

- What is the role of the NAS in the AAA implementation using an ACS server? Use a diagram.

![](https://github.com/OddGarden/Networking-Reading_Notes/blob/main/Screenshot%202023-05-16%20at%205.26.39%20PM.png)

# [RADIUS Concepts](https://archive.is/27Y19)

- What are the benefits of using RADIUS for authentication and authorization?
  - User profiles are maintained in a central database that all remote servers can share
  - A central access point allows for better security and enable easily policy application at this access point
  - A central database also means easy tracking


- What is RADIUS and what does it stand for?
  - RADIUS: Remote Authentication Dial-In User Service
  - It is a client-server protocol and software that allows remote access servers to communicate with central servers to authenticate dial-in 
    users and authorize their access to the requested system or service. 

- Research: What encryption algorithms does RADIUS use?
  - Password Authentication Protocol (PAP)
    - RADIUS client forwards remote user’s user id + password to the RADIUS authentication server
    - If credentials pass. RADIUS client enables remote user to connect to the network
  - Challenge Handshake Authentication Protocol (CHAP)
    - This is a 3-way handshake
    - CHAP relies on client-server using an encrypted shared secret
    - CHAP encrypts authentication exchanges, making it more secure. 
    - CHAP can also be configured to do repeated mid-session authentications.

- How does RADIUS work?
  - Remote users connect to network through NAS.
  - NAS queries authentication server to confirm authentication, authorization and configuration information for the user
  - The client is the NAS system and the authentication server is the RADIUS server
  - Types of remote user access authentication servers can include:
    - Dial-In servers: mediate access to corporate or ISP networks through modem pools
    - Virtual private Network servers: accepts requests from remote users to setup connections to a private network
    - Wireless access point: Accepts wireless clients to connect to the network
    - Manages network access switches: implements 802.1x authenticated access protocol to mediate access to networks by remote users

## Things I want to know more about:
What is 802.1x authentication?

