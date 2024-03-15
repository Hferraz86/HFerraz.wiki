# ## Network Segmentation


##     What is CIDR notation? a CIDR block?

Organizing the "Mess" of IPs

Let's imagine a mansion with numerous divisions and belongings. To keep everything organized, we decide to separate objects by categories and rooms: clothes in the closet, books on the library shelf, bicycles in the garage, etc.

With IP addresses on the internet, it works similarly. CIDR is like an organizational system that divides large blocks of IP addresses into smaller subnets, as if they were different rooms in the house.

Just as we can separate clothes by type (shorts, pants, etc.), CIDR divides IP addresses into parts:

    IP address: It's like the number of our mansion. It identifies a specific device on the network.
    Subnet mask: It's like the postal code of the city. It defines which part of the IP address identifies the network and which part identifies the individual device within the network.

Benefits of CIDR:

    Avoids wasting IP addresses: Let's imagine if we had to put all our clothes in one place in the closet. It would be a mess and we would be wasting drawers! CIDR allows dividing IP addresses into smaller subnets, like drawers, to optimize resource usage.

    Increases network security: Imagine if our belongings at work were kept in the same room as those of other employees. It would be easy for someone to take something that doesn't belong to them. CIDR allows creating separate virtual networks for different departments or user groups, increasing information security, such as having individual lockers for each employee to store their belongings.

In summary, CIDR is like an organizational system that helps manage IP addresses on the internet, making it more efficient and secure.



**    How many octets are found in an IPv4 address?**

126.34.23.34 = four octets separated by dots.


**    Setting binary aside and using the decimal system, what is the range of numbers found in an octet?**

Since each octet has 8 bits, the range of possible values in decimal is:

 0 (all bits are 0) To 255 (all bits are 1)


**    What does the final digit after the “/” represent in an IPv4 address?**

It tells us how many bits are allocated for the network and how many are left for IPs. For example, /24 tells us that 24 bits are for the network, leaving 8 for IPs. As we can have 0 or 1, we end up with 2^8 = 256 possibilite IP numbers. 


    **How many IP addresses are in the CIDR block 10.0.0.0/24?**

The answer above intentionally provides a wrong total of IPs because we have this question right after. The calculation is the same as we did above, but here we remind that there are two IPs reserved for the network and broadcast addresses, meaning 256-2=254.


# ## What Is Network Segmentation and Why It Matters?


![](https://ibb.co/xHd5Yxq)

The picture above is of an airport access card, where the letters refer to the areas the holder has access to. For example, a McDonald's employee will have only the letter 'L' on their card, as they only need access to the commercial area of ​​the airport, while a pilot will have access to the letters 'L', 'I' (international), and 'P' (placa (portuguese)), which refers to the area where the planes are parked. What does the airport achieve with this segmentation? The answer seems straightforward: each employee has access only to the areas necessary to perform their duties, resulting in greater organization and security.

Similarly, in a network, different types of devices and data require different levels of security.

Network segmentation divides the network into smaller, isolated subnets, much like different zones in the airport. This limits access to each zone and protects confidential data.

Just like the airport access card, network segmentation offers several benefits:

Greater security: If a hacker or malware manages to enter a subnet, they will be limited to that area. This protects the rest of the network from attacks and data breaches.

Better performance: By dividing the network into subnets, traffic is directed more efficiently, reducing congestion and optimizing performance for all users.

Easier management: Segmentation makes it easier to identify and resolve issues in a specific subnet without affecting the rest of the network.


 **   In your own words, describe network segmentation.**

Network segmentation is the process of dividing a computer network into smaller and isolated parts, thus creating distinct subnetworks. This is done to limit access to certain parts of the network, control data traffic, and protect confidential information. Each subnet can have its own access rules and security policies, allowing different types of devices and data to have different levels of protection. In summary, network segmentation is like dividing a large area into smaller and manageable zones, aiming to improve the security, performance, and control of the network as a whole.


    **Network segmentation isn’t important as long as the network is using a well configured firewall. Do you agree? Why or why not?**

I disagree. Although a well-configured firewall is an important part of network security, segmentation is even more crucial.

Let's look at this like an onion, where we want to defend its core. If we have only one layer of defense, no matter how good it is, it's easier to access its core than if we have multiple layers.

Let's go back to the airport analogy. Imagine the airport with only one access control for its entire area; we would easily see passengers casually walking on the runway, kitchen staff in aircraft maintenance areas, in short, a complete disaster. That's why we segment access, just like a network.

    **What is a screened subnet?**

A 'screened subnet' (filtered subnet) is a concept used in network security to protect an organization's internal network from unauthorized access from the internet.

This approach involves creating an intermediary subnet, between the internal network and the internet, which acts as an additional security barrier. This intermediary subnet is often called a 'demilitarized zone' (DMZ).

In the configuration of a 'screened subnet,' systems that need to be accessible from the internet (such as web servers, email servers, etc.) are placed in the DMZ, while the internal network is kept protected behind a second firewall.

This configuration allows systems in the DMZ to be accessed from the internet but limits direct access to the organization's internal network, providing an additional layer of protection against external attacks.

In other words, all people or staff have access to the public area of the airport, staff and passengers have access to the first access control, a common area like Lounge areasthat we can call our DMZ, after that, each one has access to specific areas they need.


    **Cameras, ID card scanners, locked doors and biometrics are just a few examples of what type of security?**

Here we have a clear example of the analogies we gave of the airport, these elements serve to control access and behaviors in restricted access areas.