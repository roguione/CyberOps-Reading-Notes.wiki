# Routing

## Which network mode in VirtualBox can be used to emulate unplugging the Ethernet cable from the network?
 - The network mode that can be used to emulate unplugging the Ethernet cable from the network is the "Disconnected" mode. In this mode, the VM is 
  completely isolated from the host and the network, and no network connections can be made.
## Which network mode would be best if you wanted to run a server on a VM that could be fully accessible from your physical local area network?
 - "Bridged" mode is best if you want to run a server on a VM that can be fully accessible from your local area network.
## What are the three options of promiscuous mode and what does each do?
 - The three options of promiscuous mode in VirtualBox are "Deny," "Allow All," and "Allow VMs."
   "Deny" is the default setting and restricts the VM's network access to only the packets that are explicitly addressed to it.
   "Allow All" allows the VM to see all the network traffic on the host's network interface, regardless of whether it is addressed to the VM or not.
   "Allow VMs" restricts the VM's access to the packets that are explicitly addressed to it, as well as any broadcast packets that are sent to the 
   entire network.
## What is Port Forwarding?
 - Port forwarding is a feature that allows a guest VM to access a specific port on the host or on another device on the network, enabling external 
   access to services running on the guest VM. This is often used to allow external access to services running on the guest VM, such as a web 
   server or SSH daemon.

[topology](https://www.professormesser.com/network-plus/n10-008/n10-008-video/network-topologies-5/)
[routing tech](https://www.professormesser.com/network-plus/n10-008/n10-008-video/routing-technologies-n10-008/)
[dynamic routing](https://www.professormesser.com/network-plus/n10-008/n10-008-video/n10-008-dynamic-routing/)
[vbox settings](https://www.nakivo.com/blog/virtualbox-network-setting-guide/)