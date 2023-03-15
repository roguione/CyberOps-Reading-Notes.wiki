# Network Segmentation

[block notation](https://medium.com/@acropoiesis/cidr-block-notation-explained-in-2-minutes-1010ec0dbc15)


## What is CIDR notation? a CIDR block?
   - Classless Inter-Domain Routing notation, method of representing IP addresses and their associated network prefixes in a compact format.
   - A CIDR block is a range of IP addresses that share the same network prefix
## How many octets are found in an IPv4 address?
   - 4, four octets, or groups of eight bits, separated by periods. Each octet can have a value between 0 and 255.
## Setting binary aside and using the decimal system, what is the range of numbers found in an octet?
   - the range of numbers found in an octet is from 0 to 255.
## What does the final digit after the “/” represent in an IPv4 address?
   -The final digit after the "/" in an IPv4 address represents the number of bits used for the network prefix. For example, in the CIDR notation 
    192.168.0.1/24, the final digit "24" represents that the first 24 bits of the IP address are used to identify the network, leaving the 
    remaining 8 bits to identify the specific host within the network.
## How many IP addresses are in the CIDR block 10.0.0.0/24?[network seg](https://www.comptia.org/blog/security-awareness-training-network-segmentation)
   -There are 256 IP addresses in the CIDR block 10.0.0.0/24, which represents all the IP addresses from 10.0.0.0 to 10.0.0.255.


## In your own words, describe network segmentation.
   - Network segmentation means dividing a network into smaller parts to make it easier to manage and more secure. Each part can have its own rules 
     and policies for accessing data and resources.
## Network segmentation isn’t important as long as the network is using a well configured firewall. Do you agree? Why or why not?
   - A firewall is a security system that helps keep a network safe from hackers and other threats. However, it's not enough on its own. Network segmentation provides an extra layer of protection to keep sensitive data safe and prevent unauthorized access.
## What is a screened subnet?
   - A type of network security that uses two firewalls to create a secure zone between an organization's internal network and the external internet. This helps protect against external threats like viruses and hackers.
## Cameras, ID card scanners, locked doors and biometrics are just a few examples of what type of security?
   - Measures taken to protect physical spaces, assets, and data. Examples include cameras, ID card scanners, locked doors, and biometrics.


[subnet vid](https://www.professormesser.com/network-plus/n10-008/n10-008-video/classful-subnetting-n10-008/)

[vlans](https://www.professormesser.com/network-plus/n10-008/n10-008-video/vlans-and-trunking-n10-008/)