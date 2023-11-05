Ping: A ping (Packet Internet or Inter-Network Groper) is a basic Internet program that allows a user to test and verify if a particular destination IP address exists and can accept requests in computer network administration. The acronym was contrived to match the submariners' term for the sound of a returned sonar pulse. Ping works by sending an Internet Control Message Protocol (ICMP) Echo Request to a specified interface on the network and waiting for a reply. When a ping command is issued, a ping signal is sent to a specified address. When the target host receives the echo request, it responds by sending an echo reply packet. [1](https://www.techtarget.com/searchnetworking/definition/ping) [2: How to Add Route in Linux](https://www.thegeekstuff.com/2012/04/route-examples/)  

[Root Namespace](https://medium.com/@abhishek.amjeet/container-networking-using-namespaces-part1-859d317ca1b8)    
  &emsp; [Network namespace configuration](https://lwn.net/Articles/580893/)  
  &emsp; New network namespaces will have a loopback device but no other network devices. Aside from the loopback device, each network device (physical or virtual interfaces, bridges, etc.) can only be present in a single network namespace. In addition, physical devices (those connected to real hardware) cannot be assigned to namespaces other than the root. Instead, virtual network devices (e.g. virtual ethernet or veth) can be created and assigned to a namespace. These virtual devices allow processes inside the namespace to communicate over the network; it is the configuration, routing, and so on that determine who they can communicate with. 

Switch address has a format of 10.<switch_id>.0.1  
Network address has a format of 10.<switch_id>.0.0  
Host address has a format of 10.<switch_id>.<switch_port_id>.<host_id>  
[Special-Use IPv4 Addresses RFC3330](https://datatracker.ietf.org/doc/html/rfc3330)  
  &emsp; 10.0.0.0/8 - This block is set aside for use in private networks (non bounding address - no Internet access)

Router and Switch  
  &emsp; Router is normally L3 in Open Systems Interconnection model  
  &emsp; Switch could be L2 or L3. For the L2, it is called MAC Bridge (L2 addressing is MAC address, and L3 is IP address)
  
Socket  
  &emsp; Tuple made up of Source IP, Port, Dest IP and Port. ([Socket Data structures 
and 
How the TCP protocol works](https://www.cs.colostate.edu/~gersch/cs457/CS457_tutorial2.pdf), [soket pair at 9.3](https://edshare.gcu.ac.uk/2149/2/index.html#) 
  <ul> A port is part of the address in the TCP and UDP protocols. It is used to help the OS identify which application should get the data that is received. An OS has to support ports to support TCP and UDP because ports are an intrinsic part of TCP and UDP. A socket is part of the interface the OS presents to applications to allow them to send and receive network data. Most socket implementations support many protocols beyond TCP and UDP, some of which have no concept of port. </ul>
  
  
### Acronym  

  ARP: Address Resolution Protocol  
  CSR: Certificate Signing Request  
  CRT: Certificate  
  DHCP: Dynamic Hosting Configuration Protocol  
  DNS: Domain Name System    
  enp: Device names incorporate the physical location of the connector of the hardware. [ref](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/configuring_and_managing_networking/consistent-network-interface-device-naming_configuring-and-managing-networking)  
  enp0s25: en = ethernet, p# = PCI bus number, s# = slot number, f# = function index [ref](https://askubuntu.com/a/1149331/789450)  
  ens: Device names incorporate firmware or BIOS-provided PCI Express (PCIe) hot plug slot index numbers. [ref](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/configuring_and_managing_networking/consistent-network-interface-device-naming_configuring-and-managing-networking)  
  eth0: Classic, unpredictable kernel-native ethX naming [ref](https://unix.stackexchange.com/a/134485/275019)    
  LLDP: Link Layer Discovery Protocol    
  MAC: Message Authentication Code or Media Access Control  
  HMAC: a MAC, which is based on a Hash function  
  NAT: Network Address Translation - Mininet host could ping to outside of Virtual Machine (but not Internet due to 10.0.0.x IP)  
  SRL: Signed Certificate Serial  
  SSL: Secure Socket Layer  
