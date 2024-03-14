**## **What is a Port Scanner and How Does it Work?****

**What is a port? Describe it with an analogy that would help a family member understand.**

Let's think of a computer networking port as docks in a harbor for boats.

In a harbor, there are different docks (ports) designated for different types of ships (data). Each dock has its own number or name, for example: Dock 1 for cargo ships, Dock 2 for fishing boats, and Dock 3 for cruise ships.

Similarly, in computer networks, a port is like a dock designated for data. Different ports are used for different types of data or services. For example, Port 80 might be used for web traffic, Port 20/21 for FTP (File Transfer Protocol), and Port 443 for secure HTTPS traffic.

Just as ships need to dock at the appropriate dock to unload and load cargo, or for embarkation and disembarkation of passengers, data needs to arrive at the correct port to reach its intended destination or service on a computer or network device. Therefore, ports serve as specific entry points or channels for the flow of data in and out of a computer or network service, much like docks serve as designated locations for ships to load and unload cargo or for embarkation and disembarkation of passengers in a harbor.

## # **    What does a port scanner send to a port to check the current status?**

When we talk about the TCP protocol, a port scanner can send a SYN packet to check if a port is open, while a UDP port scanner can send a UDP packet for the same purpose. The goal is to analyze the received response (if any) to determine if the port is open, closed, or filtered.

**    When a port scanner sends a request to connect, what are the three possible responses? Describe them.**

A port scanner has three possible outcomes: open, closed, or filtered.

If it's open, the computer asks (SYN) and responds if it can help with something (ACK).
If it's closed, it will inform that the port is unavailable or in use at that moment.
If it's filtered, the computer will simply ignore the request.

**    What is the difference between TCP and UDP?**

Let's imagine a YouTube video that has been uploaded. When I click play, I will receive the data via TCP, but if I join a live stream on YouTube, it will arrive via UDP. This means that TCP is slower but orders the data, while UDP is faster, which can sometimes lead to data loss or packet alteration.

**List and describe the ports used for the following:**

  Telnet: Telnet uses port 23, and it essentially performs the same function as port 22, with the significant difference that the data is not encrypted.

SSH: Secure Shell uses port 22, just like Telnet uses port 23, allowing us to remotely connect via CLI to a machine. The significant difference is that data is encrypted, unlike Telnet on port 23.

DNS: Domain Name System uses port 53. DNS 53 preferably uses the UDP protocol, but if the data becomes too large, it will use TCP. Essentially, DNS exists so that instead of having to write the destination using, for example, IPs, we can write the name.

SMTP: It uses port 25. SMTP 25 or TCP 25 essentially serves for message exchange, such as emails. If we are using encryption, then we have TLS, which uses TCP port 587.

HTTP: It uses port 80. If we are communicating with a web server, we are using the Hypertext Transfer Protocol TCP 80, which sends information between the client and the server through an unencrypted communication channel.

HTTPS: Hypertext Transfer Protocol Secure uses TCP 443. The communication is encrypted.

RDP: Remote Desktop Protocol uses TCP 3389. Like Telnet 23 and SSH 22, it allows us to remotely connect to a machine, with the other two via CLI and RDP offering a GUI experience.

Ping: PING is ICMP type 8 (echo request/reply), so no ports are involved. We can make an analogy with POST when we turn on our PC, but here it checks if there is communication between us and the other IPs.


