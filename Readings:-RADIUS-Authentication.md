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
- What is RADIUS and what does it stand for?
- Research: What encryption algorithms does RADIUS use?
