# [What is NGINX?](https://www.nginx.com/resources/glossary/nginx/)

- What are some common use cases for NGINX?
  - function as a web server
  - function as a proxy  and reverse proxy server for email
  - function as a load balancer for HTTP, TCP, and UDP servers.

- How does NGINX handle tasks that could slow down the web server?
  - It uses load balancing to manage incoming traffic and distribute it to slower upstream servers

- Describe, as if to a non-technical friend how to actually pronounce “NGINX”, and why an org might chooose to use it.
  - Pronounced as "Engine X" it changes the limitation on how may processes a server can manage at time. It uses even-driven meaning there is 
    a sequence of events that have to occur for a process and/or task to be triggered. It is also designed in a manner where multiple tasks 
    can run as the same time without the need to wait for each other to complete. 