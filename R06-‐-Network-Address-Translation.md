**What is the main purpose for implementing NAT on a network?**

The main purpose of NAT is to allow multiple devices on a private network to share the same public IP address to connect to the internet. It acts as an intermediary between the local network and the internet, hiding the internal IP addresses of devices from the local network.

**At what layer of the OSI model does NAT happen?**

NAT occurs at the network layer (Layer 3) of the OSI model.

**What happens to packets when NAT runs out of addresses in the pool of available IPs?**

When NAT runs out of available addresses in the IP pool, packets are either dropped or the connection is refused. This may prevent new devices from the local network from connecting to the internet until more addresses become available.

**What disadvantage does using NAT pose for routers?**

One disadvantage of using NAT for routers is that it can make it difficult to track network packets and identify specific devices on the local network from the internet. This is because all internal devices share the same public IP address, which can complicate the analysis and management of network traffic.