**What is a network?** 
  - Network is a group of two or more devices that share resources.

**The Local Area Network (LAN)**
  - Devices withing a particular geographic location
  - Big LAN networks should be divided into smaller workgroups
    - Workgroup in a LAN is defined as a set of devices with no security association with one another
  - Routers are used to connect multiple LANs together so that resources can be shared easily

**Common Network Components**

_Workstations_
  - Defines as systems that end users use on a daily basis

_Servers_
  - Provide service to a network using network operating system to maintain and control the network
  - Generally good practice to have a server dedicated to a one labour intensive job at a time. 
  - Must have superior CPU, hard drive space and storage because they provide resources to multiple client machines.

_Hosts_
  - Defines as network devices with IP addresses
 
**Metropolitan Area Network (MAN)**

  - A network covering a metropolitan area used to interconnect various building and facilities
  - Offeres high speed interconnections using in-ground fiber optics 

**Wide Area Network (WAN)**

  - Network that span a wide geographic area and can link disparate locations
  - Need router port or ports
  - Usually slower
  - Flexible on how long a device can be connected to a WAN
  - Utilize either public or private data transport.

**Personal Area Network (PAN)**

  - local connections are used to send data to close proximity devices
  - Often used to communicate over short distances

**Campus Area Network (CAN)**

  - Offers network connections over a limited geographic location
  - Offers wireless connections for roaming users
  - Network span over multiple buidings (i.e a college)
  - Larger than a LAN but smaller than a MAN or WAN

**Storage Area Network (SAN)**

  - Exclusive to storage systems
  - Used to interconnect servers to rack of hard drives or storage media
  - Only found in data centers and do not mix traffic with LAN

**Software-Defined Wide Area Network (SDWAN)**

  - A virtual WAN architecture
  - Uses software to manage connectivity, devices and services
  - Uses software to make changes in the network based on the current operations
  - Can intergrate any transport architecture to connect users to applications
  - Can simplify WAN networking management and operations by decoupling network hardware from network control mechanism

**Multiprotocol Label Switching (MPLS)**
  
  - Imposes lables (numbers) to data and uses those labels to forward data when it arrives at teh MPLS network
  - It offers physical layout flexibility
  - Prioritizes data
  - Has redundancy in case of link failure
  - Has one-to many connection

**Multipoint Generic Routing Encapsulation (mGRE)**

  - A protocol that refers to a service provider that dynamically creates or terminates connections to nodes on a network
  - It enables dynamic connections meaning there is no need to pre-configure static tunnel endpoints
  - The protocol encapsulates the user data, creates a VPN connection to and from one or many nodes. When completed, tears down the 
    connection

**Network Architecture**

_Peer-to-Peer Networks_

  - All computers are equals. None have special authority
  - The computer with the desired resource is responsible for security check
  - Requires there isn't a huge number of users, users back things up locally and the network doesn't require security in order to work 
    perfectly


_Client-Server Networks_

  - Single server manages the whole network
    - A client will reach out to main server for resource
    - Server handle security and direct client to desired resource
 
**Physical Network Topologies**

  - It is a type of map that identifies location and arrangment of physical devices. Simply put this provides the lay of the land.

_Bus Topology_
  
  - One main cable with two distinct and terminated ends
  - Devices are attached to the main cable with wire taps
  - All devices can see all the data flowing through but only one gets the data specifically addressed to it. 
  - Hard to troubleshoot, change or move.
  - No fault tolerance because everything is on one cable. Any fault in the cable means the whole network is down.

_Star Topology_

  - Computers connect to a central point with their own individual cables
  - Central point is usually occupied by a device (hub, switch or access point etc)
  - Each computer or network is segmented. This means if its cable fails, only impacted devices will drop from the network
  - It is scalable as all that is needed is to run a new cable to the central point.
  - It is easier to troubleshoot
  - It makes the network more fault tolerant


