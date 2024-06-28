# **What is one of the major advantages of PowerShell Empire?**

One of the major advantages of PowerShell Empire is its ability to execute powerful post-exploitation tasks in memory, which makes it difficult for traditional antivirus and endpoint protection solutions to detect. It provides a wide range of modules that can be used to gather information, maintain persistence, escalate privileges, and pivot within a network without touching the disk, thereby reducing the likelihood of detection.

# **What are some of the APT groups that have been known to use PS Empire and into which step of the Cyber Kill Chain does the use of PS Empire fall?**

Some of the APT groups known to have used PowerShell Empire include:

APT29 (Cozy Bear)

APT32 (OceanLotus)

APT33

FIN7

The use of PowerShell Empire typically falls into the "Actions on Objectives" step of the Cyber Kill Chain. This step involves achieving the attackers’ goals, which could include data exfiltration, network persistence, or other malicious activities.

# **What are the four main components needed to pull off an attack using PS Empire?**


**Listener**: This is set up to receive connections from agents deployed on target systems.

**Stager**: This initial script is used to establish a connection between the target machine and the attacker's listener.

**Agent**: Once the stager executes, it deploys an agent that runs in memory on the target machine. The agent maintains a persistent connection to the attacker's listener.

**Modules**: These are the tools and scripts that can be executed through the agent to perform various tasks, such as information gathering, privilege escalation, and lateral movement within the network.

**Resources:**

[Hacking with Empire – PowerShell Post-Exploitation Agent](https://www.hackingarticles.in/hacking-with-empire-powershell-post-exploitation-agent/)

[PowerShell Empire Framework Is No Longer Maintained](https://www.bleepingcomputer.com/news/security/powershell-empire-framework-is-no-longer-maintained/)
