# Network scanning with NMAP

[port scanner](https://www.varonis.com/blog/port-scanning-techniques/)

[ports](https://www.professormesser.com/network-plus/n10-008/n10-008-video/common-ports-n10-008/)

What is a port?
-A port is a communication endpoint that allows programs on a computer to communicate with other programs on the network.

What does a port scanner send to a port to check the current status?
-A port scanner sends packets to a range of ports on a target device to check which ports are open and accepting connections.

When a port scanner sends a connection request, the possible responses are: 
-open (port is accepting connections), closed (port is not accepting connections), or filtered (port is firewalled or device is offline).

What is the difference between TCP and UDP?
-TCP is a connection-oriented protocol that provides reliable data transmission, while UDP is a connectionless protocol that is faster but less reliable.

# List and describe the ports used for the following:

Telnet: 
-Telnet uses port 23 to establish a connection between a client and a server for remote terminal access.

SSH: 
-Secure Shell (SSH) uses port 22 to establish a secure, encrypted connection between a client and a server for remote terminal access.

DNS: 
-Domain Name System (DNS) uses port 53 to allow clients to query DNS servers to resolve domain names into IP addresses.

SMTP: 
-Simple Mail Transfer Protocol (SMTP) uses port 25 or 587 to transmit email messages between mail servers or clients.

HTTP: 
-Hypertext Transfer Protocol (HTTP) uses port 80 to allow clients to access web servers and retrieve web pages.

HTTPS: 
-Hypertext Transfer Protocol Secure (HTTPS) uses port 443 to allow clients to access web servers using an encrypted SSL/TLS connection.

RDP: 
-Remote Desktop Protocol (RDP) uses port 3389 to allow clients to connect to a remote Windows computer and access its desktop and applications.

Ping: 
-Ping is not a protocol that uses a specific port number, but rather a network troubleshooting tool that sends Internet Control Message Protocol (ICMP) packets to test network connectivity and measure round-trip time.

