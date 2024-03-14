**Network Traffic Analysis with Wireshark****

***

**Short statement:**

Understanding how data is processed until it reaches my eyes, or how it travels from my eyes to someone else's, is not only obvious but also fundamental for anyone looking to enter the field. However, above all, it's incredibly challenging. I would be lying if I said that all this "sudden" information didn't leave me with more doubts than certainties, but that's part of the process

**1. What does “OSI” stand for?**

The OSI (Open Systems Interconnection) model is a framework that describes network communication functions and how data flows in a computer network. It was developed by ISO (International Organization for Standardization) to facilitate interoperability between different computer systems and consists of seven distinct layers, as we will analyze in point 2.

**2. List the 7 layers of the OSI model and what each one is responsible for.**

1. Physical Layer: BITS

This layer deals with the transmission of raw bits through physical mediums such as copper cables, optical fiber, or radio waves. It defines the electrical, mechanical, and functional characteristics of network devices.

Exep: Ethernet Cable

2. Data Link Layer: FRAMES

Responsible for the reliable transfer of data between adjacent devices on the same Local Area Network (LAN). It provides error detection and correction, medium access control, and physical addressing of devices.

Exep: MAC Address / DLC

This is where the first TCP rules begin to exist.

3. Network Layer: PACKETS

This layer manages the route of data through the network, including routing, switching, and forwarding of packets. It also deals with issues such as logical addressing and data encapsulation.

Exep: IP Address

4. Transport Layer: SEGMENTS

Responsible for delivering data reliably and orderly between end hosts. It segments the data into smaller units, controls data flow, and provides error control and recovery. "Post Office"

Exep: TCP / UDP 

5. Session Layer: DATA

This layer establishes, maintains, and terminates communication sessions between applications on different devices. It deals with synchronization, dialogue management, and fault recovery.

Exep: Control Protocols

6. Presentation Layer: DATA

Responsible for translating, encrypting, and compressing data to ensure they are presented properly to the receiving application. It handles issues such as character encoding, data formatting, and encryption.

Exep: Character encoding

*Combined with Application Layer.

7. Application Layer: DATA

This is the layer closest to the end user and provides interfaces to network applications such as email, web browsing, and file transfer. It includes high-level protocols for application communication.

Exep: Http


 
<img width="688" alt="Captura de Tela 2024-03-12 às 5 30 11 PM" src="https://github.com/Hferraz86/HFerraz/assets/162431273/93dd52bb-4456-46a2-a0a9-843c02778eed">

**3. Distinguish which layers are the “hardware layers”, and which layers are the “software layers”. What does that even mean?**

Hardware Layers: 1 Physical / 2 Data Link Layer / 3 Network Layer.

Software Layers: 4 Transport (The heart of OSI) / 5 Session / 6 Presentation / 7 Application.

Hardware Layers: These layers involve the physical components of the network, such as cables, connectors, network interface cards (NICs), switches, routers, etc. Hardware layers deal with the transmission and reception of signals over the physical medium.

Software Layers: These layers involve the logical processes and protocols that manage data communication between devices.

**What Is Wireshark and How Is It Used?**


**What is Wireshark?**

In simple terms, Wireshark analyzes network protocols. It allows you to capture and interactively browse the traffic running on a computer network in real time. It can capture data from a live network connection and color-codes it or read data from a file, and then display detailed information about network packets in a format readable to us mere mortals. It's used for network troubleshooting, analysis, software and protocol development, finding threats, irregular traffic, or "non-normal" activity.

What is a packet?

In computer networking, data is divided into packets for efficient and reliable transmission over a network. Each packet contains a portion of the data being transmitted, along with the necessary information for routing and delivery to its destination. When data is sent from one device to another on a network, it's broken down into packets, which are then transmitted individually and reassembled at the receiving end.

Let's imagine that we're sending a physical letter to a friend. Before sending it, we put the recipient's address (destination) and our own address, in case delivery is not possible (origin). The letter is a packet that contains data. It can be a single packet or several. For example, if we make a large order on Amazon, such as a new PC and a gaming chair, the order may be divided into two or more packets to facilitate transportation. This is what we call "fragmentation" of the data. We may also have a tracking code on the order to track its journey, which represents a clear case of "control information."

In summary, network packets are like parcels containing parts of your message (data), along with address information (destination and origin), and control information (such as sequencing and error detection), allowing them to be sent over the network efficiently and reliably.


What 3 high-level things does Wireshark accomplish? 

Packet capture / Packet Analysis / Packet Filtering

How could these be used for nefarious purposes? 

Denial of Service (DoS) Attacks / Network Reconnaissance / Network Eavesdropping

And for benevolent purposes?

Troubleshooting / Security Analysis / Protocol Development

