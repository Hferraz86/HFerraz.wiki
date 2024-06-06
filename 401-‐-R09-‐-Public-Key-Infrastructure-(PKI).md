# **Name the three main components which make up PKI.**


**Digital Certificates:** These are like digital IDs containing information about who you are online. They ensure that you are who you say you are. They're issued by a trusted entity and used in online transactions to ensure authenticity and security.

**Certificate Authority (CA):** This is a trusted entity responsible for issuing and managing digital certificates. The CA verifies the identity of individuals or organizations requesting certificates and digitally signs them to ensure they're legitimate.

**Registration Authority (RA):** It assists the CA in verifying the identity of certificate applicants and forwarding their requests for issuance. It plays a vital role in verifying users' identities before issuing certificates.


# **How would you explain, to a non-technical friend, the role PKI plays in protecting traffic between your browser and a web server.**

Imagine you are a general sending important messages to your troops on the frontline during a battle. You need to ensure that these messages are not intercepted by the enemy and that only your troops can read them.

Here's how it works: you use an encryption system called PKI. It's like writing your message in a secret language that only your troops understand. You have a special key to encode the message, and your troops have another key to decode it.

When you send the message, it's sent through secure channels, where only your troops can access it using their keys. Even if the enemy tries to intercept the message, they won't be able to understand what's written because they don't have the right key to decipher it.

Just like it protects your messages during war, PKI protects the information you send over the internet, such as when accessing a secure website from your bank. It ensures that your personal information, like passwords and credit card numbers, is transmitted securely and can only be understood by the bank's server, keeping it safe from hackers and cybercriminals.

# **What is the main weakness of the PKI architecture?**

The main weakness of the PKI architecture lies in its dependence on Certificate Authorities (CAs) to issue digital certificates. For example, imagine a scenario in which a state adversary manages to compromise a CA's private key or invents a fake CA to issue fraudulent certificates. In these cases, the reliability of the entire PKI system can be severely compromised. Additionally, consider the implications if this rogue CA begins issuing certificates to unauthorized entities, allowing them to intercept and decrypt sensitive information transmitted over the Internet. This vulnerability highlights the risk associated with a centralized authority in the PKI, as any compromise or disruption could disrupt the authentication and encryption processes of all entities that rely on its certificates.
