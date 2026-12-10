# The problem: Attack Surface
Definition:
"The sum of all potential vulnerabilities in a system where an attacker could try to subvert the intended purpose of the system and organisation or person who is using it."

## There are 3 types of Attack Surfaces
1. Digital Surface (Software & Network):
   - Public-facing websites / APIs, open network ports, unpatched OS vulnerabilities, software supply chain (third-party libraries)

2. Physical Surface (Hardware & Access):
   - Laptops, mobile devices, removable media (USB drives), IoT sensors, open ports, physical access to servers (open doors)

3. Human Surface (People & Procedures):
   - Susceptibility to phishing, weak password habits, insider threats, and third-party vendor access.

## Where we could expect attacks
   - Email (can contain viruses, malware, links to bad sites)
   - All network points of access (wired, wifi, bluetooth)
   - USB, CDROM, hard drives (floppy drives)
   - Downloaded viruses and malware
   - SMS messages
   - Software distributions, external software, bios, chips
   - Any form of input or control over software or machine


# The history of Attacks

## The creeper (1971)
An eerie message, equivalent to "Hello World" in cybersecurity history
Bob Thomas, engineer at BBN technologies in Cambridge. Developed the first computer worm.
It was written for the TENEX operation system, and traversed the ARPANET. It jumped from computer to computer and announced itself with the message "I'm the creeper, catch me if you can". Before printing could take place, it would jump to another machine on the ARPANET. It did not erase any files or extract any personal information.

## North Korea's first "cyber-warriors" (1986)
In 1986, North Korea hired 25 Russian instructors to train "cyber-warriors". The training became legendary for its shadowy activity. The Korea computer center was established in 1990, and has since branched out to offices and commercial dealing around the world.

## Morris Worm (1988)
The "Worm" program was created by Robert T. Morris a suspended Cornell University student. It paralyzed an estimate of 6000 computers linked to the internet network. It disabled computers nationwide, was simply intended to enter computers, there was an error in the program that caused it to go haywire. Morris designed the software program to break into the Internet. The program gathered passwords from universities, without permission decoded them to ensure that the worm would spread widely, and it took steps to make the worm harmless and protect it from easy eradication. Once he released it, he had no control over it. Morris faced up to 5 years in prison and a $250.000 fine.

## 10.000.000 Citibank Attack - Vladimir Levin (1994)
In 1994, Russian hackers broke into Citibank electronic money transfer and stole more than $10.000.000 by wiring it to accounts around the world. The first successful penetration by a hacker into the system. At least 6 people were arrested in the scheme. The criminals gained access by exploiting the telecommunications network and compromising valid user IDs and passwords.

## Melissa Email Worm (1999)
Melissa was a computer worm that spread through email attachments and caused major disruptions to email systems around the world. The worm arrived as an email containing an infected Microsoft Word document. Because the email often appeared to come from someone the recipients knew, people were likely to trust it and open the attachment. When the document was opened with macros enabled, malicious macro code executed. It used Microsoft Outlook to send copies of the infected document to the first 50 contacts in the victim's address book. As more people opened the attachments, the worm spread rapidly and overwhelmed email servers. Some large organizations had to temporarily disable their email systems to prevent further infections.

## Aurora Generator Test (2007)
The Aurora Generator Test was a cybersecurity experiment conducted by the US Department of Homeland Security at Idaho National Laboratory. Researchers wanted to demonstrate that a cyberattack could cause actual physical damage to industrial equipment. During the experiment, a relatively small amount of malicious control code manipulated the equipment responsible for connecting a generator to the electrical grid. By repeatedly opening and closing the circuit breakers at inappropriate times, the attack caused the generator to fall out of synchronization with the electrical system. This created extreme mechanical stress, eventually damaging the generator. Unlike traditional malware that steals information or disrupts computers, this experiment demonstrated that cyberattacks could physically destroy equipment.

## Ukrainian Power Grid Attack (2015)
On December 23, 2015, a cyberattack targeted Ukraine's electricity distribution infrastructure, causing power outages that affected approximately 225.000 consumers. The attack widely attributed to the Sandworm group, which has been linked to Russian intelligence. The attackers initially used phishing emails to compromise employees and gain access to company networks. They used malware known as BlackEnergy and obtained credentials that helped them access critical systems. After gaining control of parts of the electricity distribution network, the attackers remotely opened circuit breakers at substations, interrupting electricity supplies. They also used KillDisk malware to damage computer systems and interfere recovery. Additionally, a telephone denial-of-service (TDoS) attack overwhelmed customer support phone lines, preventing customers from reporting outages. The power outage lasted 1-6 hours.

## Mirai Botnet (2016)
Mirai was malware that infected Internet of Things (IoT) devices, such as security cameras, routers, and other internet-connected equipment. The malware scanned the internet looking for devices with weak security, particularly devices still using factory-default usernames and passwords. When Mirai successfully logged into a vulnerable device, it infected the device and added it to a botnet. A botnet is a collection of compromised devices that attackers can control remotely. The attackers could then instruct thousands of infected devices to send enormous amounts of traffic toward a particular target. Mirai became famous for launching massive Distributed Denial-of-Service (DDoS) attacks. In October 2016, a major attack against the DNS provider Dyn disrupted access to websites and services including Twitter, Netflix, Github, Spotify, and Reddit.

## Malware Mechanisms
Worm: Self-propagates across machines and networks. 
Trojan: Hides inside apparently legitimate software.
Ransomware: Encrypts data and demands payment.
Persistence: Survives reboot via services, tasks, or rootkits. 
Command and Control: Remote control of compromised machines.
Detection: Signatures catch known samples; behavior catches new ones.

# Cyber Defense
Definition:
   "Acting in anticipation to oppose an attack through cyber and cognitive domains"

## Computer Security
Anticipating the attacks and do something to prevent them or recover quickly. It prevents and detects: unwanted access, unwanted use of computers, theft of data, unauthorized modification, unauthorized injection of data, computers, etc.
Computer professionals are expected to maintain a reliable computer system - the same way civil engineers are expected to build bridges that don't fall. We need to get information in and out of the system, so there must be holes on the firewall, so the firewall is never 100% secure.

## Security Goals: The CIA Triad
Confidentiality - preventing unauthorized disclosure
Integrity - preventing unauthorized modification or forgery
Availability - keeping systems and data usable when needed

Most attacks violate at least one of these.
   - CIA is a simplified model
   - Misses: Authenticity, Non-repudiation, Accountability, Privacy, ...
   - Alternative Models: Parkerian Hexad, STRIDE, IAAA

## Design Principles
Least privilege - give each user or process only the access it needs, for only as long as it needs it.
Fail-safe defaults - deny by default; explicitly allow what is required.
Defense in depth - layer controls, because any single one can fail.

## Computer Security Threat Categories
   - Unauthorized access
   - Unauthorized modification
   - Unauthorized disclosure
   - Denial of Authorized Access
   - Forgery
   - Repudiation - where the integrity of an asset can be disputed
   - Spoofing - masquerading as a legitimate entity
Other forms
Denial of Service (hindering work for companies)
Modify information (for example grades at a school or medical information)
Physical destruction
Infrastructure attack
Ransomware
Masquarade as victim

## The bugged Embassy case
The Nixon administration signed an agreement with the Soviet Union. New embassy complexes in Washington and Moscow, a testament to American wealth and power. Today the American embassy in Moscow stands useless. Infested with spying systems planted by Soviet construction workers, one of the most embarrassing failures of American diplomacy. US spent $23.000.000 on the building, more than twice that amount trying to figure out how the Soviets eavesdropped. Used eavesdropping devices to transform it into a giant antenna, which was capable of transmitting written and verbal communications to the outside.

## Computer Security Evolution
To prevent attacks, we should program with security in mind. Testing is important. Manufacturers offer small sums of money to report bugs, Bug Bounties. Nation states offer large sums of money to buy attacks for future use, zero-day bugs. So instead of telling the manufacturers that they can fix it, you tell the nation state, and they use it to attack later. To use vulnerabilities before they become known and patched. And the consequences was, market based pricing providing a guide to relative security. Basically, the market prices ended up showing which systems were more or less secure.