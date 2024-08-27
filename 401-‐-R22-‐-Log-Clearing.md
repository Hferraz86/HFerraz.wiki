# **Explanation of Why Logs are Cleared**


Think about this situation: you take your dad’s car for a drive on a muddy dirt road, even though you know you shouldn’t. When you get back home, the car is covered in mud and the fuel tank is lower. To avoid any trouble and prevent your dad from noticing what you did, the first thing you do is wash the car and fill up the fuel tank, leaving it just like it was before.

Similarly, a hacker clears log files to erase any evidence of their presence or actions within a system. By doing this, they try to ensure that administrators or security teams don’t realize that they "borrowed the car," meaning that they broke into the system and made changes. This makes it harder to figure out what happened and who was responsible.

# **Three Methods to Clear Logs in a Windows System**

**Clearlogs.exe:** One method is to use the clearlogs.exe file. Once you have access to the target Windows system, you just need to install and run this file to clear security logs. However, it’s important to delete clearlogs.exe after using it; otherwise, it can itself be evidence of log tampering.

**Meterpreter:** This is a powerful tool used with Metasploit. Using the clearev command in the Meterpreter prompt, you can clear all security, application, and system logs on a Windows system. It’s an effective way to erase traces.

**Windows Event Viewer:** Another method is to use the Windows Event Viewer. Navigate to the logs in the Event Viewer, select the type of log you want to clear, and choose the "Clear All Events" option. Even if auditing is disabled, this helps remove any signs of suspicious activity.


**With administrator privileges, the event logs can be cleared with the following utility commands:**

wevtutil cl system

wevtutil cl application

wevtutil cl security

# **Four Steps in the Process of Covering Your Tracks**

**Disable Auditing:** The first step is to turn off auditing because, without logs, there is no evidence of the actions taken.

**Clearing Logs:** Next, it’s necessary to clear the existing logs in the system, deleting records of the actions that were performed.

**Modifying Logs:** Instead of simply deleting logs, it can be helpful to modify them so that malicious activities appear to be normal and harmless actions.

**Deleting Command History: **Finally, in systems where the command history is kept (like in Linux), it’s crucial to delete this history so that no one can see that specific commands were executed, such as those used to delete the logs themselves.

By following these steps, a hacker can make it difficult to identify and track their actions within a system. It’s like coming back with the car washed and the tank full, pretending nothing happened.

**Resources:**

[Ethical hacking: Log tampering 101](https://www.infosecinstitute.com/resources/hacking/ethical-hacking-log-tampering-101/)

[Guide to Data-Centric System 3 4 Threat Modeling](https://csrc.nist.gov/files/pubs/sp/800/154/ipd/docs/sp800_154_draft.pdf)

[Indicator Removal: Clear Windows Event Logs](https://attack.mitre.org/techniques/T1070/001/)


