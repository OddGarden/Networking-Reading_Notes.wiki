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
> * **Sender side**: Received the formatted data from the upper layers. Performs segementation, flow & error control to ensure proper data 
> transmission. Adds source and destination ports in the header and forwards the segmented data to the network layer.
> * **Receiver side**: Reads the port number from the header and forwards the data to the respective application. Performs sequencing and reassembling of the segmented data
> * Functions:
> 1. Segmentation and reassembly: Accepts a message from the session layer. It breaks the message into smaller units. Each unit has a header associated with it. Once the message is a the destination, it reassembles the message.
> 2. Service point addressing: The message includes the address (service point address or port address) which ensures the message is delivered to the correct process.
>
> ## Layer 5: Session Layer
> * Responsible for establishing, maintaining, authenticating and securing a connection
> * Functions
> 1. Session establishiment, maintenance & termination: Allows 2 processes to establish, use and terminate a connection.
> 2. Synchroniztion: Add checkpoints which serve as synchronization points to ensure that messages are not cut prematurely and data loss is avoided.
>
> ## Layer 6: Presentation Layer (also called Translation Layer)
> *  Data is extracted here and manipulated as per the required format to transmit over the network.
> * Functions
> 1. Translation: For example, ASCII to EBCDIC.
> 2. Encryption/Decryption: Using a key value, the data is encrypted and decrypted into another form or code. Encrypted data is know as 
> ciphertext while decrypted data is known as plain text. 
> 
> ## Layer 7: Application Layer
> * Implemented by the network applications
> * Serves as a window for the application services to access the network and display the received information to the user. 
> * Function
> 1. Network Virtual Terminal
> 2. File transfer access and management
> 3. Mail services
> 4. Directory services
>
# [What Is Wireshark and How Is It Used?](https://www.comptia.org/content/articles/what-is-wireshark-and-how-to-use-it)
>
> Wireshark helps capture network packers and display them at a granular level. 
> Broken down packets can be used for real-time or offline analysis
> Functions:
> * Packet capture: Listen to a network connection in real time and then grabs entire streams of traffic at a time.
> * Filtering: Slice and dice packets of random data using filters in order to obtain ust the information needed.
> * Visualization: Dive right. into the middle of a network packt and in turn visualize entire conversations and network streams.
> Uses:
> * Troubleshoot networks that have performance issues
> * Track connections and view the contents of suspect network transactions
