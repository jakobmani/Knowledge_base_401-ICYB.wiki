# Structure and Components
A computer network is a collection of interconnected devices that communicate and exchange information.

LAN (local area network) - connects devices within a limited geographical area.
ISP (internet service provider) - provides access to the internet
AS (autonomous system) - a collection of IP networks managed under a common routing policy
IX (internet exchange) - infrastructure that allows different networks to exchange traffic

# Layered Architecture
Network communication is divided into layers, where each layer performs specific tasks and provides services to the layer above it.

## Packet switching
Packet switching divides data into smaller packets that are transmitted independently across a network.
Packets may travel along different routes before reaching their destination. Where required, the receiving system reassembles the data.

# Problems and Their Solutions
## Identity and Addressing
MAC address - identifies a network interface on a local network
IP address - logical address used for network communication and routing
Domain Name - Human-readable name mapped to IP addresses through DNS
Port - identifies an application or service

Spoofing - falsifying identity or addressing information
ARP Poisoning - corrupting mappings between IP and MAC addresses
DNS Cache Poisoning - Corrupting mappings between domain names and IP addresses

## Finding the path
Layer 2 - switches use MAC address tables to determine where frames should be forwarded
Layer 3 - routers use routing tables to determine the next hop towards a destination
Default gateway - the router through which devices communicate with destination
BGP (Border Gateway Protocol) - exchanges routing information between autonomous systems
BGP Hijacking - incorrect or unauthorized routing announcements that can redirect network traffic.

## Application multiplexing
Ports allow multiple applications to communicate over the same network connection infrastructure.
port 22 - SSH
port 80 - HTTP
port 443 - HTTPS

Socket - a communication endpoint associated with an IP address, port and transport protocol
Attack surface - the collection of potential entry points into a system. Every exposed network service can increase the attack surface.
Nmap - a network discovery and port scanning tool

## What is a protocol?
A protocol defines the rules governing communication between entities
Syntax - the format of messages
Semantics - the meaning of messages
Timing - when messages should be transmitted
Expected behavior - how communicating entities should respond

Security vulnerabilities can arise when implementations incorrectly assume that other parties will follow protocol rules.

# Layer 2 Vulnerabilities
## ARP Poisoning
ARP (Address Resolution Protocol) resolves local IPv4 addresses into MAC addresses
ARP does not inherently authenticate address mappings. Incorrect mappings can cause traffic to be redirected through an unauthorized device.
This can result in Man-in-the-Middle attacks, threatening confidentiality and integrity.
Mitigation - Dynamic ARP Inspection (DAI) or static ARP entries for critical devices.

## MAC Flooding
Switches maintain MAC address tables to associate devices with physical switch ports.
MAC flooding causes the switch's address table to become overloaded
When the table is full, some switches may flood unknown unicast traffic to multiple ports instead of forwarding it exclusively to the intended destination.
This can undermine network isolation and expose traffic to unauthorized devices.
Fail open - a system responds to failure by allowing access or communication rather than denying it.
Mitigation - port security, which limits the number of MAC addresses a switch port may learn.

## Bluetooth vulnerabilities
Bluetooth design decisions can undermine several security principles.

## Rouge access points
A rouge access point is an unauthorized wireless access point.
An access point impersonating a legitimate network is commonly called an evil twin.
Connecting to an untrusted access point can expose unencrypted traffic and introduce risks such as traffic redirection, DNS spoofing and fraudulent login pages.

## Deauthentication
Deauthentication attacks exploit insufficient protection of wireless management frames to disrupt connections between clients and access points.
Security Impact - denial of service (DoS), affecting availability.

## BadUSB
BadUSB exploits the trust operating systems place in connected USB devices.
A device may identify itself as a different device type, such as keyboard, rather than its apparent function as a storage device.
Mitigation - restrict unauthorized USB devices, disable unnecessary ports and use trusted hardware.

# Defending Layer 2
MAC flooding - switch port security
APR poisoning - dynamic ARP inspection
ARP poisoning - static ARP entries
Unauthorized network devices - 802.1X authentication
BadUSB - USB device restrictions
Wireless eavesdropping - Encryption











