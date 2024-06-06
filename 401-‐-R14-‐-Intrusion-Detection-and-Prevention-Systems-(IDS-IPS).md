# **List 2 differences between firewalls and an IDS?**

Purpose:

**Firewall:** A firewall's primary purpose is to block or allow traffic based on predefined security rules. It acts as a barrier between trusted and untrusted networks.

**IDS (Intrusion Detection System):** An IDS is designed to detect and alert on potential security breaches or suspicious activities within a network. It does not block traffic but rather monitors and analyzes it.

Action:

**Firewall:** Actively blocks or permits traffic based on security rules, providing immediate response to unauthorized access attempts.

**IDS:** Passively monitors traffic and generates alerts when it detects suspicious activities or potential threats, but does not take action to block traffic.

# **Under what circumstances would you choose a network-based IDS over a host-based IDS?**

You would choose a NIDS over a HIDS when you need to monitor traffic across an entire network rather than just individual hosts. NIDS is ideal for detecting malicious activities or anomalies in network traffic, providing a broader view of network security. It is particularly useful in environments where multiple devices and endpoints need to be monitored and where centralized network security monitoring is essential.

# **Name 3 major drawbacks of a NIDS?**

**High Volume of Alerts:** NIDS can generate a large number of alerts, including false positives, which can overwhelm security teams and make it challenging to identify genuine threats.

**Limited Visibility on Encrypted Traffic:** NIDS may struggle to analyze encrypted traffic, which can limit its ability to detect threats hidden within encrypted communications.

**Performance Impact:** Monitoring and analyzing large volumes of network traffic can impact network performance, especially in high-traffic environments. This can lead to delays and reduced efficiency in network operations.
