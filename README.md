# Common-Cyber-Threats.md
1. Core Cybersecurity Concepts
Threat: Any potential event, person, or circumstance that has the capability to cause harm, loss, or disruption to a system, network, or data. (Think of it as the danger waiting outside).
Vulnerability: A flaw, weakness, or gap in security procedures, software, hardware, or human behavior that can be exploited by a threat. (Think of it as an unlocked door).
Attack: The actual action taken by a threat actor to exploit a vulnerability in order to gain unauthorized access, cause damage, or steal assets. (Think of it as someone walking through the unlocked door).
2–4. Common Cyber Attacks: Explanation, Examples, and Protection
Phishing
Explanation: A form of social engineering where attackers impersonate trustworthy entities (like banks, employers, or popular services) via email, SMS, or fake websites to trick individuals into revealing sensitive credentials, financial details, or personal data.
Real-Life Example: The 2016 US DNC Email Leak, where attackers sent spear-phishing emails to campaign staff with malicious links pointing to fake Google login pages to capture passwords.
How to Protect Yourself:
Carefully inspect the sender's full email address and watch for slight typos.
Never click unsolicited links or download unexpected email attachments; navigate directly to official websites.
Enable Multi-Factor Authentication (MFA) on all critical accounts.
Malware (Malicious Software)
Explanation: An umbrella term for any software intentionally designed to cause disruption, compromise privacy, gain unauthorized access, or cause harm to a device or network (includes viruses, trojans, worms, and spyware).
Real-Life Example: The Stuxnet Worm (2010), a sophisticated piece of malware engineered to physically damage centrifuges used in Iran's nuclear enrichment facilities.
How to Protect Yourself:
Keep your operating system, browser, and software updated with the latest security patches.
Use trusted antivirus/anti-malware solutions and keep real-time scanning enabled.
Download files and application installers exclusively from official, verified platforms.
Ransomware
Explanation: A specific, destructive type of malware that encrypts a victim’s files or locks them out of their device, demanding a financial payment (ransom) in exchange for the decryption key.
Real-Life Example: The WannaCry outbreak (2017), which infected over 200,000 computers across 150 countries by exploiting a Windows vulnerability, severely crippling healthcare operations in the UK's NHS.
How to Protect Yourself:
Maintain regular, automated backups of important data following the 3-2-1 rule (3 copies, 2 different media types, 1 offsite/cloud backup).
Patch vulnerabilities immediately to block automatic worm-like propagation.
Ensure system macro execution and autorun options are disabled by default.
Social Engineering
Explanation: The psychological manipulation of people into performing actions or divulging confidential information. Rather than exploiting technical bugs, it exploits human traits like trust, urgency, fear, or helpfulness.
Real-Life Example: The 2020 Twitter Account Hijack, where attackers used phone-based social engineering to trick Twitter employees into giving up credentials for internal administrative tools, leading to high-profile account takeovers.
How to Protect Yourself:
Establish a healthy sense of skepticism toward unexpected high-urgency requests (e.g., "Your account will be terminated in 1 hour unless...").
Verify identity through an independent, trusted communication channel before sharing sensitive data or transferring funds.
Avoid oversharing personal information on public social media accounts.
Password Attacks
Explanation: Techniques used to illegally obtain, guess, or crack user passwords. Common methods include Brute Force (trying every possible combination), Dictionary Attacks (using lists of common words/phrases), and Credential Stuffing (using leaked credentials from one site to gain access to others).
Real-Life Example: The 2019 Collection #1–5 Data Leaks, where billions of leaked username/password pairs were aggregated and used in automated credential stuffing attacks against consumer services worldwide.
How to Protect Yourself:
Use long, unique passphrases for every individual account (never reuse passwords).
Utilize a dedicated Password Manager (like Bitwarden, 1Password, or KeePass) to generate and store complex passwords securely.
Mandate Multi-Factor Authentication (MFA) so a stolen password alone isn't enough to compromise the account.
DoS / DDoS (Denial of Service / Distributed Denial of Service)
Explanation: An attack aimed at making a server, service, or network resource unavailable to its intended users. A DoS attack originates from a single source, whereas a DDoS attack uses a botnet (a distributed network of compromised machines) to overwhelm the target with a flood of traffic.
Real-Life Example: The 2016 Dyn Cyberattack, where a massive botnet composed mainly of compromised IoT devices (cameras, routers) launched a DDoS attack against the DNS provider Dyn, taking down major sites like Netflix, Twitter, and Reddit across Europe and North America.
How to Protect Yourself:
Deploy Web Application Firewalls (WAF) and specialized DDoS mitigation services (such as Cloudflare or AWS Shield) that filter malicious traffic before it reaches your server.
Secure smart/IoT devices by changing default factory passwords and disabling unnecessary remote access options.
Implement rate-limiting and redundant infrastructure to absorb unexpected traffic surges.
