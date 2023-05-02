# [VirtualBox Network Settings Guide](https://www.nakivo.com/blog/virtualbox-network-setting-guide/)

> Each VM can use upto 8 virtual network adapters. Four can be configured via GUI. All eight can be configured via command line utility (VBoxManage)

## Network Modes

- Not attached:
  - Network adapter is installed but network connection is missing. Used to emulate unplugging ethernet cable.
  - Switching to another network mode disables Not Attached mode.

- NAT
  - VM default adapter.
  - External networks (eg internet) are accessible from a guest OS
  - Other machines can't access guest OS even devices inthe same NAT Network.
  - IP address can't be changed. Multiple VMs will share the same IP adress within their own network.
  - Command: VBoxManage modifyvm VM_name –nic1 nat
    - VM_name =>  virtual machine
    - nic1    =>  virtual network adapter
    - nat     =>  name if the virtualbox network mode

- NAT Network
  - Devices communicate with other devices in the network, can access external networks (i.e. internet)
  - Devices on external network or from the physical network connected to the host cannot reach machines in the NAT Network.
  - IP address of the gateway can not be changed.
  - Range of IP addresses issued by DHCP cannot be changed.
  - Port forwarding can be configured which would allow access from the host machine and other hosts on the same physical network
  - Command: VBoxManage natnetwork add –netname natnet1 –network “192.168.22.0/24” –enable
    - natnet1           => NAT network name
    - “192.168.22.0/24” => address of NAT network

- Bridged Adapter
  - Connects the virtual adapter of a VM to the physical network where a physical network adapter of the VirtualBox host machine is connected
  - Network packers are sent and received directly from/to the virtual network adapter without additional routing
  - The VM can be accessed from the host machine and other hosts connected to the physical network
  - The default gateway the same between guest and host machines

- Internal Network
  - Devices are connected to an isolated virtual network
  - Devices can only communicate with other devices in the isolated network

- Host-only Adapter
  - Devices can communicate with other devices in the host-only network adn with the host machine. 
  - The host machine can access all devices connected to the host-only network.

- Generic Adapter
  - Allows sharing the generic network interface using 2 sub-modes:
    - UDP Tunnel: Devices that run on different hosts can communicated transparently by using an exising network infrastructure
    - VDE (Virtual Distributed Ethernet) Networking: Devices can connected to a virtual distributed switc on Linux or FreeBSD. VirtualBox 
      will need to be complied from sources since the standard packages don't include this feature.

- Comparison of VirtualBox Network Modes

![](https://github.com/OddGarden/Networking-Reading_Notes/blob/main/Screenshot%202023-05-02%20at%203.39.46%20PM.png?raw=true)

- Port Forwarding
  - This is the processing of intercepting traffic addressed to the appropriate IP address and port in addition to redirecting that traffic 
     to a different IP address and/or port.
  - After configuring port forwarding rules, services can be accessed externally by connecting to the router's (hosts's) external IP adress 
    and specified port.
  - How does port forwarding work: 
    - Packets intercepted by application on router
    - Application reads the destination IP address and port number located in the header
    - If the header information matches the port forwarding rule, the application rewrites the IP address and/or port to the header 
    - Application send a packet/segment to another network interface according to the port forwarding rules.

- Promiscous mode
  - Network adapter allows all received traffic to pass.
  - Makes it possible to a physical network adapter to have multiple MAC addresses. This allows all traffic to pass through the physical 
    network adapter of host machine. All traffic will reach the virtual network adapter of a VM which has it's own MAC address represented on 
    the host adapter. 
  - Since most wireless adapters don't support promiscuous mode, it works as follows in VirtualBox:
    - VirtualBox replaces the appropriate MAC addresses in the headers of the Ethernet frames
    - The MAC address of the host Wi-Fi adapter is used to deliver traffic to the virtual network adapter of the VM
  - The three options of using this mode are:
    - Deny: Only traffic for the intended VM can reach the virtual network adapter
    - Allow VMs: Only to/from traffic from other VMs can reach the intended VM's virtual network adapter
    - Allow All: No restrictions. 

# Assignment Questions / Answers

- Which network mode in VirtualBox can be used to emulate unplugging the Ethernet cable from the network?
  - Not attached. 

- Which network mode would be best if you wanted to run a server on a VM that could be fully accessible from your physical local area 
   network?
  - Bridged Adapter

- What are the three options of promiscuous mode and what does each do?
  - Deny: Any traffic not for the virtual network adapter is hidden from the VM
  - Allow VMs: All traffic is hidden except traffic to and from other VMs
  - Allow All: No restrictions

- What is Port Forwarding?
  - This is the processing of intercepting traffic addressed to the appropriate IP address and port in addition to redirecting that traffic 
     to a different IP address and/or port.