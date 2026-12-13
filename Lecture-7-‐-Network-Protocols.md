# Internet / Network Layer (Layer 3)
The network layer is responsible for delivering packets between devices across different networks.
Its main functionalities are:
 - addressing - identifying devices using IP addresses.
 - packetization - dividing data into manageable packets.
 - routing - directing packets from source to destination.

## IP (Internet Protocol)
IP provides a best-effort delivery service, meaning that it attempts to deliver packets but does not provide any guarantees.
IP does not guarantee:
 - successful packet delivery
 - in-order packet delivery
 - delivery within a specified time
 - guaranteed bandwidth
 - confidentiality, integrity or protection against traffic redirection

## IP Datagram
An IP datagram consists of a header followed by a payload.
The IPv4 header contains information such as source address, destination address, Time to Live (TTL), protocol, total length and header checksum.
The payload typically contains data from the transport layer.

## IPv4 Addresses
IPv4 addresses consist of 32 bits, represented as four decimal octets between 0 and 255.
Example:
 10.137.0.18
The higher bits identify the network, while the lower bits identify the host. The boundary between these is variable.

## CIDR (Classless Inter-Domain Routing)
CIDR specifies how many bits of an IP address represent the network.
Example:
 10.137.0.18/28
  - Network bits = 28
  - Host bits = 32 - 28 = 4
  - Total addresses = 2^4 = 16
  - Usable host addresses = 16 - 2 = 14

## IPv4 Reserved Addresses
127.0.0.0/8 - loopback / localhost
10.0.0.0/8 - private network
172.16.0.0/12 - private network
192.168.0.0/16 - private network
224.0.0.0/4 - multicast
255.255.255.255 - limited local broadcast

Private and loopback addresses are not publicly routable on the internet.

# NAT (Network Address Translation)
NAT allows multiple devices with private IP addresses to share a single public IP address.
The router translates internal IP addresses and port numbers into external IP addresses and port number. These mappings are stored in a NAT table.

## How NAT works
When a response arrives, the router uses the NAT table to determine which internal device should receive it.

## Advantages and disadvantages
Advantages:
 - conserves public IPv4 addresses
 - multiple devices one address
 - normally prevents unsolicited inbound connections

Disadvantages:
 - breaks direct end-to-end connectivity
 - complicates P2P and VoIP
 - makes individual device attribution difficult
 - NAT mappings can be lost after a reboot

## Why NAT is not a firewall
Nat normally prevents unsolicited incoming connections because no corresponding mapping exists in the NAT table.
However, it does not determine whether solicited traffic is malicious.
If a user initiates a connection to a malicious website, NAT allows the response through.
NAT is therefore an address translation mechanism rather than a dedicated security mechanism.

## Routing Routers use forwarding tables to determine the next hop for a packet based on its destination IP address.
Each router forwards the packet to the next router, which repeats the process.
Routing tables can be populated automatically through routing protocols or manually through static routes.

## BGP (Border Gateway Protocol)
BGP exchanges routing information between autonomous systems on the internet.
Routing decisions are influenced by policies, commercial agreements and network relationships rather than only efficiency.

## BGP Hijacking
BGP does not inherently verify  whether an autonomous system is authorized to originate a particular IP prefix.
Incorrect or unauthorized routing announcements can redirect legitimate traffic, potentially resulting in traffic interception or denial of service.

# Transport Layer (Layer 4)
The transport layer provides end-to-end communication between applications and processes identified by port numbers.

## TCP Three-way handshake
TCP establishes a connection before normal data transmission.
 1. SYN - client requests a connection
 2. SYN-ACK - server acknowledges the request
 3. ACK - client acknowledges the server

## Transport Layer vulnerabilities
### SYN Flooding (TCP)
SYN flooding is a Denial of Service attack that exploits the connection state maintained during the TCP handshake
Incomplete connections consume server resources. If the connection table becomes overloaded, legitimate clients may be unable to connect.
Mitigation - SYN cookies, which reduce the need to allocate connection state before the handshake is completed.

### Source spoofing and Amplification (UDP)
UDP does not establish a connection through a handshake and does not inherently authenticate the sender.
Spoofed source addresses and disproportionately large responses can be abused in amplification attacks, threatening availability.
Mitigation - ingress filtering (BCP 38) and restricting open DNS resolvers.

# Application Layer
The application layer provides communication protocols used by applications and network services.

## HTTP (Hypertext Transfer Protocol)
Default port: 80
HTTP is stateless, meaning that it does not inherently remember previous requests. Cookies are commonly used to maintain session information.
Unencrypted HTTP exposes URLs, headers, cookies and message bodies to parties able to observe network traffic.
Session cookies are particularly sensitive because they may represent an authenticated session.
Hidden URLs are not necessarily protected resources simply because no visible link exists.
Mitigation - HTTPS (port 443), which is HTTP protected by TLS

## TLS (Transport Layer Security)
TLS operates between the application and transport layers and protects protocols such as HTTP, SMTP and IMAP.
TLS provides confidentiality, integrity and authentication.
However, it does not hide connection metadata such as IP addresses, ports, traffic volume and timing.
A valid certificate verifies an identity but does not guarantee that a website is trustworthy.

### TLS Handshake
1. ClientHello - Supported versions, cipher suites, random value, server name (SNI) and key share.
2. Server response - Selected cipher suite, random value, key share and certificate chain.
3. secure connection - both parties establish shared cryptographic keys.

### Firewall blind spot
A normal packet-filtering firewall cannot inspect encrypted HTTPS payloads, although it can observe connection metadata.

# DNS (Domain Name System)
Default port: 53
DNS translates human-readable domain names into IP addresses.
A DNS resolver either returns a cached result or obtains the necessary information through the DNS hierarchy.
Traditional DNS communication is generally unencrypted and lacks cryptographic authentication.

## DNS Vulnerabilities
Cache poisoning - incorrect DNS information is inserted into a resolver's cache 
DNS tunnelling - using DNS communication to carry other data
DNS amplification - abusing large DNS responses in denial of service attacks
Typosquatting - using domain names that resemble legitimate domains

## DHCP (Dynamic Host Configuration Protocol)
Ports: 67/68
DHCP automatically provides devices with the network configuration required to join a network.
This includes an IP address, default gateway, DNS servers and subnet mask

### Rogue DHCP
DHCP does not inherently authenticate the server providing network configuration.
An unauthorized DHCP server may provide incorrect network settings, potentially redirecting traffic and enabling man-in-the-middle attacks.

# Email protocols
SMTP (simple mail transfer protocol) - used to send emails between clients and mail servers.
IMAP and POP3 - used to retrieve emails from mail servers.
TLS protects email communication in transit, but encryption alone does not authenticate the claimed sender.
The From: header is not reliable proof of sender identity.
Mitigation - SPF, DKIM and DMARC help receiving mail servers verify whether messages are legitimately associated with a domain.

# File sharing protocols
## FTP (File transfer protocol)
Ports: 20/21
FTP uses separate control and data channels. Traditional FTP does not encrypt credentials or transferred information
Mitigation - use SFTP or FTPS instead

## SMB (Server message Block)
Port: 445
SMB is a binary protocol used for network file sharing. 
Security risks include NTLM authentication relay and vulnerabilities in older SMB versions.
EternalBlue - An SMBv1 vulnerability exploitation technique associated with remote code execution and malware such as WannaCry and NotPetya.


# Network Security
## Packet filtering Firewalls
A packet filtering firewall compares packet information against an Access Control Lost (ACL) to determine whether traffic should be allowed or dropped.
Filtering criteria include source and destination IP addresses, port numbers, protocols and connection state.
The limitation of packet filtering is that allowing a port does not guarantee that the application traffic using that port is safe.
Application-layer firewalls provide deeper inspection of application requests.

## VPN (Virtual Private Network)
A VPN creates an encrypted tunnel between a device and a VPN gateway.
It protects traffic along the path to the gateway and changes the sources IP address visible to external services.
However, a VPN does not guarantee anonymity, protect a compromised device or eliminate the need to trust the VPN operator.
A VPN transfers trust rather than eliminating it.

## Tor
Tor routes network communication through multiple relays.
The destination normally sees the exit relay's IP address rather than the client's IP address.
Tor does not guarantee protection against observers monitoring both ends of the connection or against users revealing their own identities.

# Network commands and tools
## Connectivity and routing
ping - checks reachability
traceroute - displays network hops
ip route - displays routing table and default gateway
ip addr show - displays IP addresses, masks and MAC addresses

## Security and debugging tools
Wireshark - graphical packet capture and analysis
tcpdump - command-line packet capture
tshark - command-line packet analysis
nmap - network discovery and service identification

## Nmap options
-sn - host discovery without port scanning
-sV - service and version identification
-p- - includes all ports in the scan

## Interacting with services
curl - http requests from the command line
ftp - ftp file transfers
smbclient - interacting with smb file shares
telnet - communicating with text-based services
nc - communicating with network services




