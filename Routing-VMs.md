# Routing


**Which network mode in VirtualBox can be used to emulate unplugging the Ethernet cable from the network?**

The network mode in VirtualBox that can be used to simulate unplugging the Ethernet cable from the network is the "Disconnected" mode. This mode essentially turns off the network connectivity of the virtual machine, making it completely isolated from the external network, as if the Ethernet cable were removed.

**_Analogy_** Imagine you're at a party and decide to isolate yourself in a private room. When you close the door, it cuts off any interaction with the rest of the party. The "Disconnected" mode is like closing that door, disconnecting your virtual machine from the external network.


**Which network mode would be best if you wanted to run a server on a VM that could be fully accessible from your physical local area network?**

The network mode that would be best if you wanted to run a server on a VM that could be fully accessible from your physical local area network is the "Bridged" mode. This mode makes the virtual machine appear to be directly connected to the same physical network as your host, obtaining an IP address from the same IP range as the physical devices on your network.

**_Analogy_** Imagine you're building a bridge between two islands. The cars passing over the bridge are able to freely access both islands. Similarly, in "Bridged" mode, your virtual machine and the physical devices on your local network can communicate freely.


**What are the three options of promiscuous mode and what does each do?**

Deny: In this mode, the virtual machine can only receive packets explicitly addressed to it.

Allow VMs: In this mode, the virtual machine can receive packets addressed to itself or to other virtual machines on the same network.

Allow All: In this mode, the virtual machine can receive all packets passing through the network interface, regardless of the destination.

**_Analogy_** Imagine a party where people are chatting in groups. In "Deny" mode, you can only hear conversations directed at you. In "Allow VMs" mode, you can hear conversations directed at you and your close friends. In "Allow All" mode, you can hear all conversations at the party, even those not directed at you.


**What is Port Forwarding?**

Port Forwarding is a technique used to redirect network traffic from a specific port on a router or firewall to another port on a specific device on the local network. This is commonly used to allow internal services, such as web servers or online games, to be accessible from the Internet.

**_Analogy_** Port Forwarding is like having a receptionist in an office building who receives packages intended for different departments. When a package arrives for a specific department, the receptionist forwards it to the right person. Similarly, Port Forwarding forwards external network traffic to specific services running on internal network devices.

