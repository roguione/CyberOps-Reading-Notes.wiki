https://www.upguard.com/blog/smb-port

https://gcit.enschool.org/ourpages/auto/2017/8/2/56105037/220%20901%20Cheat%20Sheet%202017.pdf



The Server Message Block Protocol (SMB Protocol) is a client-server communication protocol used for sharing access to files, printers, serial ports, and data on a network. It can also carry transaction protocols for authenticated inter-process communication.

In short, the SMB protocol is a way for computers to talk to each other.

SMB works through a client-server approach, where a client makes specific requests and the server responds accordingly. This is known as a response-request protocol. This protocol facilitates file shares between networked computers.

What are Ports 139 and 445?
SMB is a network file sharing protocol that requires an [open port](https://www.upguard.com/blog/open-port) on a computer or server to communicate with other systems. SMB ports are generally port numbers 139 and  445.

While port 139 and 445 aren't inherently dangerous, there are known issues with exposing these ports to the Internet. You can check if a port is open by using the netstat command.

There is a common misconception that an [open port is dangerous](https://www.upguard.com/blog/open-port). This is largely driven by a lack of understanding of how open ports work, why they are open, and which ones shouldn't be open.


Port 139 is used by SMB dialects that communicate over NetBIOS. It operates as an application layer network protocol for device communication in Windows operating systems over a network. For example, printers and serials ports communicate via Port 139.

Port 445 is used by newer versions of SMB (after Windows 2000) on top of a TCP stack, allowing SMB to communicate over the Internet.

UpGuard Can Secure Your Open Ports
UpGuard can[ protect your business from data breaches](https://www.upguard.com/product/breachsight), identify all of your [data leaks](https://www.upguard.com/product/cyberresearch), and help you continuously monitor the[ security posture of all your vendors](https://www.upguard.com/product/vendorrisk).