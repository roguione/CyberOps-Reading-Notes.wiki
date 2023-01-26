# Readings: Network Connectivity

https://www.ssh.com/ssh/protocol/

(1) What is the Secure Shell (SSH) Protocol?
-The SSH protocol (also referred to as Secure Shell) is a method for secure remote login from one computer to another.

(2) What are the typical uses of the SSH protocol?
-The protocol is used in corporate networks for:

   -providing secure access for users and automated processes

   -interactive and automated file transfers

   -issuing remote commands

   -managing network infrastructure and other mission-critical system components.

 (3) How does the SSH protocol work?
-The protocol works in the client-server model, which means that the connection is established by the SSH client connecting to the SSH server. The SSH client drives the connection setup process and uses public key cryptography to verify the identity of the SSH server. After the setup phase the SSH protocol uses strong symmetric encryption and hashing algorithms to ensure the privacy and integrity of the data that is exchanged between the client and server.

(4) How is the data kept safe when transmitted between the SSH client and server?
-The most common ones are passwords and public key authentication.

(5) What is SFTP?
-SFTP (SSH File Transfer Protocol) is a secure file transfer protocol. It runs over the SSH protocol. It supports the full security and authentication functionality of SSH.

https://www.comparitech.com/net-admin/what-is-rdp/

(1) What is Windows Remote Desktop Connection?
-The Windows Remote Desktop Connection tool gives users the ability to connect to a remote Windows PC or server over the internet or on a local network, giving them full access to the tools and software installed on it.

(2) What is RDP?
-The Remote Desktop Protocol allows remote users to see and use Windows on a device in another location.

(3) What is the RDP port number?
-To allow for RDP connections over the internet, you’ll typically need to allow incoming and outgoing connections to TCP/UDP port 3389 on your network, unless port forwarding is in effect.