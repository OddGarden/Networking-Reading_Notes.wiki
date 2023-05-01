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