# [CIDR Block Notation Explained in 2 Minutes](https://medium.com/@acropoiesis/cidr-block-notation-explained-in-2-minutes-1010ec0dbc15)

- What is CIDR Notation
  - It is a way of representing a CIDR block (simply a range of IP addresses
  - The aim is to make sure there are enough available IP addresses without having too many IP addresses that would be wasted.
  - In an IPv4 address there are for 8-bit decimals divided by dots
    - Remember in each slot there can only be 2 bits per group; this means each section of 4 can hold up to 2^8 values = 256 0r 4 * 8 = 32 
      bits
    - This means for an IPv4 address the range of numbers is from 0.0.0.0 to 255.255.255.255
    - There is an addtional number /0 which represents how many bits make up the mask. A mask is used to divide the address into 2 parts. 
      the first part will represent the host and the second part respresents the network
   
# [What Is Network Segmentation and Why It Matters?](https://www.comptia.org/blog/security-awareness-training-network-segmentation)

- What is Network Segmentation
  - It is where parts of a computer network are separated by devices like bridge, switches and routers. 
  - Benefits include:
    - Limiting access privileges
    - Protect the network from widespead attacks
    - Boost network performance
- Why is network segmentation important?
  - Network segmentation will protect the assests. In the event of a breach, having services isolated from one another makes it more 
    challenging for the hacker to get away with all the data at once
- Types of Network Segmentation
  - This would require considering who the users are, what type of data is stored and who needs access to what data
  - Examples of network zones:
    - Users: Each user should ahve the correct access control. Users should have the least amount of priviledge needed to perform their job
    - Screened Subnet: Separate things that the public can access from your LAN and the internal data that needs to be protected
    - Guest Network: Guest networks should be separate from corporate networks
    - IT Workstations: This for IT dev work to only be accessed and used by IT staff
    - Servers by Department: Create public and private drive and segment private drive to those on each department
    - VoIP/Communications: Place in it's own zone to boost performance but contain common attacks to this zon
    - Traditional Physical Security: Place anything with physical connections in it's own zone. This will make sure attacks will be limited
      to this zone
    - Industrial Control Systems: Setup 2 factor authentication and segment these devices in a separate zone
    - Customer Databases: Depending on the data, some databases will need to be secured more intently than others. 
- Who needs network segmentation
   - Everyone
-Benefits of network segmentation
   - Damage control and limitation in case of an incident
   - Improved access control for external and internal security
   - Reducing the attack plane and scope of compliance requirements related auditing
   - Improved performance with less congestion on network traffic
   - Better analytics around the network monitoring, network access and network devices
   - Endpoint device protection


