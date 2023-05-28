# [What is a Virtual Private Cloud(VPC)](https://www.cloudflare.com/learning/cloud/what-is-a-virtual-private-cloud/)

> *  VPC is a secure, isolated private cloud hosted within a public cloud. 
> *  VPC combine the scalability and convenience of public cloud computing with the data isolation of private cloud computing. 
> *  Public cloud is shared cloud infrastructure where multiple customers access the same infrastructure although their data is not shared.
> *  Private cloud is used by a single customer exclusively. 
> * Key technologies for isolating VPC from public cloud are:
> 1. Subnets:
> - A range of IP addresses are reserved for private use. 
> - These IP addresses are no accessible via the public internet. 
> - VPC customer will  be the only one to have access to their dedicated subnet. 
> 2. VLAN:
> - Using VLAN to partition the network at level 3 (Network) of the OSI model 
> - Devices are connected to each other virtually without the use of the internet
> - VPC customer will  be the only one to have access to their dedicated VLAN.
> 3. VPN:
> - Creating a private network over the top of a public network by use of encryption.
> - VPN traffic passes through publicly shared internet infrastructure (routers, switches etc) but the traffic is scrambles and not visible.
## How can one host within a VPC any services that need to be public?
> 1. Network Address Translation:
> - Matches private IP addresses to public IP addresses for connection with public internet.
> 2. BGP Route Configuration:
> - VPC custoemrs can customize BGP routing tables for connecting their VPC with their other infrastructure.
## What are examples of services that would live in the publicly-accessible part of the VPC? The privately-accessible part?
> 1. Publicly-accessible services:
> - public facing web servers
> - load balancers
> - public APIs
> - public DNS servers
> 2. Privately-accessible services:
> - Applicaiton servers
> - databases
> - internal APIs
> - processing servers
> - internal DNS servers
## What are the trade-offs of using a VPC vs traditional infrastructure
> - VPC offers allows customers to quickly provision or adjust resources. Traditional infrastructre can have limited scalability due to the hardware and reconfiguration needs.
> - VPC offers additional security measures that traditional infrastructure such as data encrytption at rest adn in transit as well as the ability to create private subnets with restricted access
> - VPC operates on a pay-as-you-go pricing while traditional infrastructure involves upfront capital expenditure.
> - VPC offers greater flexibility of the network configurations and resource allocation where as traditional infrastructure may be more rigid in their design.