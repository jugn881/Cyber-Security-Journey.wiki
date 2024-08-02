26/07/24
- Found another great resource where I can learn/train to become a cyber security specialist
- Starting the 'Introduction to Cyber Security Course'


<h3>Introduction to Offensive Security</h3>

What is Offensive Security?
- It is the process of breaking into a computer system, exploiting software bugs, and finding loopholes in applications to gain unauthorized access to them.
- We find out how hackers penetrate systems by behaving like one finding vulnerabilities and recommending patches before a cybercriminal does.
- Also known as the Red Team

What is Defensive Security
- Process of protecting an organizations network and computer systems by analyzing the system and securing any potential digital threats.

Brute Force
- Brute forcing through websites to find hidden directories and pages that should not be appearing.
- Pages on a website that are not made privately can be accessed/found that show/give access to/provide admin controls to sensitive data.
![image](https://github.com/user-attachments/assets/9ae96eee-b051-47c5-bac3-168917499a68)
- In this example here, scanning the website for hidden pages has given us two outputs (/images and /DIRECTORY_NAME_OUTPUT) which are two hidden pages that are public and can be accessed.

Types of Cyber Security Roles
- Penetration Tester (Pen Tester): Responsible for testing technology products and finding exploitable security vulnerabilities.
- Red Teamer: Plays the role of attacking an organizations systems and providing feedback from an enemy's perspective.
- Security Engineer: Design, monitor and maintain security controls, networks, and systems to help prevent any incoming cyber attacks.

29/07/24

<h3>Introduction to Defensive Security</h3>
- Prevent intrusions from concurring
- Detecting intrusions and responding to them properly
- Also known as the blue team

Common tasks that the defensive security team are tasked include
- User Cyber Security Awareness: promote cyber security awareness and train users about the subject to help protect against various attacks to their system
- Documenting and managing assets: Understanding the systems and devices that are on the network so that they can be protected accordingly
- Updating and patching systems: Ensuring network devices are updated accordingly and patched against any known vulnerability
- Setting up preventative security devices: Firewalls and IPS (Intrusion Prevention Systems) are some critical components of preventative security. Firewall controls what network traffic can enter and leave the network and IPS blocks any network traffic that matches present rules and attack signatures
- Setting up logging and monitoring devices: Without logging and monitoring network traffic it wont be possible to detect malicious activities and intrusions. If new unauthorized devices appear in the network. It should be known
- This module will cover
- Security Operations Centre (SOC)
- Threat Intelligence
- Digital Forensics and Incident Response (DFIR)
- Malware Analysis

<h3>Security Operations Centre (SOC)</h3>
- SOC: Cyber security team that monitors the network and its systems to detect malicious cyber security events. Main areas can include:

- Vulnerabilities: Whenever a weakness in the system is found. Essential to fix by patching/updating. Wherever not fixable, essential measures should be taken to prevent an attacker from exploiting the weakness. Remediating vulnerabilities is of vital interest to a SOC team but it is not necessarily assigned for this team to remedy it.

- Policy Violation: Security Policy are a set of rules enforced to protect the network system. E.g It might be policy violation for a user to upload sensitive company data to an online storage service.

- Unauthorized Activity: E.g Stolen login credentials: attacker uses them to log into the system. A SOC team needs to detect such an event and block it as soon as possible before further damage can be done.

- Network Intrusions: No matter the level of security, there are always chances for intrusions. Can occur simply from when a user clicks a link or when an attacker exploits a public server. When these intrusions do occur, they need to be detected as soon as possible to prevent further damage.

- Security operations are also tasked cover threat intelligence

Threat Intelligence
- Threat Intelligence: Gather information to help the company better prepare against potential threats. 
- Aim is to achieve a threat-informed defense.
- Different companies will have different potential threats. 
- Some might seek to steal customer data or halting production.
- e.g ransomware group putting a company to a halt until a ransom is paid.
- Intelligence requires data. Data that needs to be collected, processed and analyzed. Done by local sources such as network logs and public sources such as forums.
- Processing data is the arrangement in a format suitable for analysts. 
- Analysis phase is to find more information about the attacker and their motives and with the aim to create a recommended list of actionable steps.

<h3>Digital Forensics and Incident Response (DFIR)</h3>
- This section will include
- Digital Forensics
- Incident Response
- Malware Analysis

Digital Forensics
- Digital Forensics: Application of science to investigate crimes and establish facts. With the growth in devices involved within crimes computer forensics was a branch that was formed and later evolved to Digital Forensics 
- Within Defense Security: digital forensics focus is on analysis of attacks and its perpetrators and other areas such as intellectual property theft, cyber espionage and possession of unauthorized content. Focus areas include
- File Systems: Analyzing digital forensics image (low-level copy) of a system reveals much information such as installed programs, created files and partially overwritten/deleted files.
- System Memory: If attacker runs malicious program in memory without saving it to disk, taking a digital forensic image (low-level copy) of the system memory is the best way of analyzing its content and to learn more about the attack.
- System logs: Every client and server will have different log files on what happens within them. These provide lots of information about the activity which takes place in the system and some traces will be left even if the attacker tries to clear their traces.
- Network logs: Logs of the network packets that have traversed a network would help answer more questions about whether an attack is occurring and what it entails.

Incident Response 
- Incidents would include cyber attacks or data breaches and in some cases can be something less critical such as configuration error, an intrusion attempt or a policy violation.
- E.g of an attack would be overloading a company network by diverting lots of network traffic there rendering the company network useless.
- Incident response team specifies a methodology that should be followed in such events and the aim is to reduce damage and recover in the shortest time possible. 
- Four Major Phases for incident response
- 1. Preparation: Team trained and ready to handle incidents and counter measures
- 2. Detection and Analysis: Team having necessary resources to detect events and the data to be able to learn about the severity
- 3. Containment, Eradication and Recovery: Once the incident is detected, it is important that it will not affect other systems, eliminating it and recover the affected systems. E.g if there was a computer virus, we would like to stop(contain) the virus from spreading to other devices, clear (remove) the virus and ensure the system recovers properly
-4. Post-Incident Activity: After successful recovery, a report is produced and the learned lesson is shared to prevent similar future incidents.

Malware Analysis
- Software that is malicious (Malware)
- Can include but not limited to the following:
- Virus is code that attaches itself to a program, designed to spread from one computer to another and works by altering,overwriting and deleting files once it infects a computer which results from the computer becoming slow to unusable.
- Trojan Horse presents itself as a desirable function but hides malicious function underneath it. E.g victim might download a videoplayer off a dodgy website and that gives attacker complete control of their systems.
- Ransomware: Malicious program that encrypts the users files and data and renders it unusable without having the encryption key and the attacker will offer the victim the encryption key if they pay a ransom
- Aim for malware analysis is to learn it using various means
- Static analysis works by inspecting the malware without running it. Usually this requires knowledge of assembly language
- Dynamic analysis works by running the malware in a controlled environment and monitoring the activities. Lets you see how the malware behaves whilst it runs on the device.

Introduction to Cyber Security Complete!

Next Module: Network Fundamentals

- **Network:** Objects that are connected
- **Internet** A giant form of network that is connected by other networks that contain devices
- To communicate/maintain order devices must be both identifying and identifiable on a network. This is achieved by having both an IP address and a Media Access Control (MAC) Address (similar to serial number)

IP Addresses (Internet Protocol)
- IP Address: Method of identifying a host on a network for a period of time. This can be associated with other devices without the IP address changing.
![image](https://github.com/user-attachments/assets/1e9879c4-3207-4847-9980-ecfefd4c010d)

- IP address contains four octets
- Value of each octets makes the IP address of the device on the network
- Value is calculated by using 'IP addressing and subnetting"
- IP addresses can change from device to device but cannot be active simultaneously more than once within the same network.
- IP addresses follow a standard called 'protocols' which is the backbone of networking and ensures that devices on the network communicate in the same language
- Public addresses are used to identify devices on the internet.
- Private addresses are used to identify devices that belong only among other devices.

![image](https://github.com/user-attachments/assets/8d967e53-0495-49a1-a0ff-0c7aa1db24f1)

- Two different devices in this photo show their private IP addresses to communicate with each other and any data that is sent to the internet is displayed as the same public IP address that is provided by ISP (Internet Service Provider)

![image](https://github.com/user-attachments/assets/99340566-78e1-4497-91c2-9ed0ee066ae2)

- As the internet grows exponentially it becomes harder to provide public IP addresses that are not used as we are slowly using up all the possible IP addresses possible for IPv4 that is. IPv4 contains 2^32 possible IP addresses (4.29 billion) 
- IPv6 has been introduced to help tackle this issue
- Supports 2^128 (340 trillion +) resolving the limitations of IPv4

![image](https://github.com/user-attachments/assets/64a44913-18bf-45b8-a4b1-feae61bf7071)

MAC Addresses (Media Access Control)

- Devices on a network will contain a physical network interface (microchip on the motherboard) and contains a unique address from the factory it came from called a Media Access Control (MAC) address.
- MAC Address: 12 character hexadecimal number split into 2's and separated by a colon
- First 6 characters represent the company that made the network interface and the last 6 is a unique number

![image](https://github.com/user-attachments/assets/2533a5d8-3c9e-4bf3-b38d-4e3ea34171bb)

- MAC addresses can be faked (spoofed) in a process called spoofing. 
- When this happens it can break poorly implemented security designs that assume that devices talking on a network are trustworthy.
- e.g Firewall configured to allow communication to and from certain MAC address (Admin) if a device spoofed the MAC address of the Admin, the firewall could see the spoofed device as admin and allow access through to the network.

Ping (ICMP)

- ICMP (Internet Control Message Protocol) : Packets that are used to determine the performance of connection between devices (e.g if the connection is reliable or if it exists)
- Time taken for packets to travel between devices on a network is measured by ping which is done by sending a ICMP echo packet and then ICMP echo reply from the target device.
- Can be done between devices on a network such as home network or resources like websites. 

![image](https://github.com/user-attachments/assets/fd1051bb-5a2a-43a3-8eda-cba7c014c568)















