# [Layers of OSI Model](https://www.geeksforgeeks.org/layers-of-osi-model/)
> Open Systems Interconnection (OSI) is a 7 later architecture each  having a specific functionality.
> Collaborately the 7 layers transmit data from one person to another. 
>
> ## Layer 1: Physical Layer
> * Responsible for actual physical connection between devices
> * Functions
> 1. Bit Synchronization: Provides a clock that controls the sender and receiver thus providing bit synchronization.
> 2. Bit rate control: Defines the transmission rate.
> 3. Physical topologies: Specifies how the different devices/nodes are attanded in a network.
> 4. Transmission mode: Defines how data flows between 2 connected devices. Modes possible are simplex, half-duplex & full duplex.
> 
> ## Layer 2: Data Link Layer (DLL)
> * Responsible for node-to-node delivery by ensuring that the transfer is error free and delivered to the host using its MAC address
> * Sublayers are: Logical Link Control (LLC) and Media Access Control (MAC)
> * Depending on the size of the NIC (Network interface card), the network layer can be divided into frames. DDL encapsulates the sender and receiver MAC address in the header. The Receiver MAC Address is obtained by placing and ARP (Address Resolution Protocol) onto the wire asking "who has that IP address) and the destination host will reply with its MAC address
> * Functions
> 1. Framing: A frame is a way for the sender to transmit a set of special bits that are meaningful to the receiver. 
> 2. Physical addressing: DLL adds the physcial address (MAC addresses) of the sender and/or receiver to each header
> 3. Error control: DLL has a mechanism to handle erros where it detects and retransmits damaged or lost frames
> 4. Access control: DLL has a MAC sub-layer that determins which device has control over the channel at a given time
>
> ## Layer 3: Network Layer
> * Works for the transmission or data from one host to another. 
> * It takes care of packet routing (selecting the shortest path from the number of available routes.
> * It places the sender and receiver IP addresses in the header
> * Functions
> 1. Routing: Determines the best possible route from source to destination. 
> 2. Logical addressing: Defines an addressing scheme that uniquely identifies devices in the internetwork.
>
> ## Layer 4: Transport Layer
> * Provides services to the application layer.
> * Takes services from the network layer.
> * The data in the transport layer is known as segments
> * Responsible for end to end delivery of a complete message
> * Provides successful data transmission acknowledgement and re-transmits if an error is found
> * **Sender side**: 
> * **Receiver side**
> ## Layer 5: Session Layer
> ## Layer 6: Presentation Layer
> ## Layer 7: Application Layer

# [What Is Wireshark and How Is It Used?](https://www.comptia.org/content/articles/what-is-wireshark-and-how-to-use-it)