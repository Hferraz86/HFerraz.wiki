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

read more at the link:

https://docs.google.com/document/d/1hX8QeqGo95r-hQX2Bj716Svn-j8EYi6zmoKvB7hD_Bo/edit?usp=sharing


