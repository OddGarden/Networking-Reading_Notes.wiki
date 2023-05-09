# [Network Address Translation (NAT)](https://www.geeksforgeeks.org/network-address-translation-nat/)

- What is the main purpose for implementing NAT on a network?
  - NAT allows multiple devices to access the internet through a single public address
  - NAT is a process in which local IP address is translated into a global IP address and vice versa in order to provide internet access to 
    local host
  - NAT translates port numbers, i.e masking the port number of the host with another port number in a packet that will be routed to the 
    destination
  - NAT make the correspoding entries of IP address and port numbers in the NAT table.

- At what layer of the OSI model does NAT happen?
  - The physical. The router has one interface for locate network and one interface for global network. The NAT converts IP address from local    
    to global and vice versa at the router level. 

- What happens to packets when NAT runs out of addresses in the pool of available IPs?
  - Any packets will be dropped and an ICMP host unreacheable packt to the destination is sent.

- What disadvantage does using NAT pose for routers?
  - Translation results in switchin path delays
  - Certain applications will not function while NAT is enables
  - Complicates tunneling protocols such as IPSec
  - Because of NAT, the router tampers with port numbers (tranport layer)


- NAT inside and outside addresses:
  - Inside local address > host id 
  - Inside global address > host IP address 
  - Outside local address > Destination host IP address 
  - Outside global address > public IP address

- NAT Types:
  - Static: Private IP address registed as ublic ID address. 
  - Dynamic: Random public IP address assigned from a pool
  - Port Address Translation: Also known as NAT overload. local private IP address translated to a single IP address. 

# Notes on Videos

## [Network Address Translation (NAT)](https://www.professormesser.com/network-plus/n10-007/network-address-translation-3/)

## [Common Network Types](https://www.professormesser.com/network-plus/n10-007/common-network-types/)

## [IPv4 and IPv6 Addressing](https://www.professormesser.com/network-plus/n10-007/ipv4-and-ipv6-addressing/)