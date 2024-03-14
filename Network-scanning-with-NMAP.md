**## **What is a Port Scanner and How Does it Work?****

##     What is a port? Describe it with an analogy that would help a family member understand.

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

    Telnet: A Telenet utiliza o porto 23, ele efectua basicamente o mesmo que o porto 22 com a grande diferença de os dados não serem encriptados.

    SSH: O Secure Shell utiliza o porto 22, assim como o Telnet 23 permite-nos conectar remotamente por CLI a uma máquina, a grande diferença é que os dados são encriptados ao contrário do Telnet 23.

    DNS: Domain Name System utiliza o porto 53, o DNS 53 utiliza preferencialmente o protocolo UDP,mas se os dados se tornarem demasiado grandes ele utilizará o TCP, basicamente ele existe para em vez de termos que escrever o destino utilizando por exemplo IP's podemos escrever o nome.

    SMTP: Utiliza o porto 25, SMTP 25 ou TCP 25 serve essencialmente para troca de mensagens como por exemplo os emails, se tivermos a utilizar uma forma criptografada teremos então o TLS que utiliza o porto TCP 587. 

    HTTP: Utiliza o porto 80, se nos estamos a comunicar com servidor Web então estamos utilizando o protocolo de transferência de hipertexto TCP 80, ele envia informações entre o cliente e o servidor através de um canal de comunicação não criptografado. 

    HTTPS: Já o Hypertext Transfer Protocol Secure utiliza o TCP 443. A comunicação é criptografada. 

    RDP: O Remote Desktop Protocol utiliza TCP 3389, como o Telnet 23 e o SSH 22 permite-nos conectar remotamente a uma máquina, os ostros dois por CLI e o RDP oferece a experiência GUI.

    Ping: PING is ICMP type 8 (echo request/reply), so no ports. Podemos fazer uma analogia com o POST quando ligamos o nosso PC, só que aqui ele vê se existe comunicação entre nós e o outro IP's.
