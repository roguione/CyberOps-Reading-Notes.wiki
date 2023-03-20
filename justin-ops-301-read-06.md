## Network Address Translation


What is the main purpose for implementing NAT on a network?
- NAT (Network Address Translation) is used to allow multiple devices on a private network to share a single public IP address to access the internet. The main purpose of implementing NAT is to conserve the limited pool of available public IP addresses and to improve network security by hiding the private IP addresses of devices on the network from the internet.

At what layer of the OSI model does NAT happen?
- NAT operates at the Network Layer (Layer 3) of the OSI model. Specifically, NAT modifies the source or destination IP address of IP packets as they traverse the router or firewall, changing them from private addresses to a single public address, and vice versa.

What happens to packets when NAT runs out of addresses in the pool of available IPs?
- If NAT runs out of available IP addresses in the pool, it will either drop incoming connection requests or assign a private IP address from a different range, which can cause connectivity issues.

What disadvantage does using NAT pose for routers?
- One disadvantage of using NAT is that it can create issues with certain network protocols that require specific IP addresses or port numbers to function correctly. NAT also introduces additional latency and processing overhead on routers, which can affect network performance. Additionally, NAT can make it more difficult to manage and troubleshoot network connections, as multiple devices share a single public IP address.

