# [How to capture network traffic? SPAN vs TAP](https://accedian.com/blog/capture-network-traffic-span-vs-tap/)
- Two mechanisms to capture network traffic are: 
  - port mirroring (SPAN)
  - Terminal Access Point (TAP)

- What are the differences between SPAN and TAP?
  - ## Port mirroring: SPAN
    - Is a method of network monitoring that works by forwarding incoming/outgoing packets from port at the switch level to another port where 
      the analysis device is connected
    - Port mirroring can be managed locally or remotely
    - During configuration, the admin will select source port where packets will be copied and destination port where packets will be sent to
    - Depending on the configuration, if packets are copied multiple times there may be an impact on measures an perfomance by the analysis 
      device
    - Port mirroring is inexpensive and flexible in that there is control over how much traffic is captured and also remotely configured. 
    - Cons: 
      - Port mirroring does consume significant CPU resources
      - Port mirroring does come with risk of lost packets
      - Port mirroring will likely drop traffic if there is traffic congestion 
      - Port mirroring does fitler out physical errors
      - Port mirroring can alter timing of a frame which will impact response time analysis
      - Port mirroring has less priority than port to port data transfer
    - Pros:
      - Port mirroring has low cost as it is embedded in most switches
      - Port mirroring can be configure remotely
      - Port mirroring is the only way to capture intra-switch traffic
      - Port mirroring is a good way to capture traffic on serveral ports at once 


  - ## TAP
   - TAP is a hardware device which can passively captur traffic on a network.
   - Best case is to use TAP to capture network traffic is between two points of physical hardware connections.
   - There are thre ports setup to capture network traffice. Port A and Port B are connected to transmit traffic as usual. Port A & B are also 
     conncted to monitor port. The monitor port is where the analysis device is connected. 
   - Cons:
     - Device may require two listening interfaces on the analysis device
     - It is costly
     - No visibility on intra-switch traffic
     - Not appropriate for narrow traffic range observation
   - Pros: 
     - No risk of dropped packets
     - All packets are monitored
     - Full visibility incl. congestion situations

- What types of network devices can support network traffic mirroring?
  - Switches: some have port mirroring embedded
- How can network traffic mirroring be used for network security?
  - At optimum configuration, packets are copied from source port and sent to a destination port where an analysis device is able to monitor 
    and analyze the traffice
- Are there any legal or ethical considerations when using network traffic mirroring?
  - There is no way to differentiate packets on the network. It leaves the question, how to handle data that does not need to be visible.