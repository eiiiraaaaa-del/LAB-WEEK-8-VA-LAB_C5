# LAB-WEEK-8-VA-LAB_C5
NAME: NUR SYAHIDATUL UMAIRAH BINTI ZULNORDIN

STUDENT ID: 52215125975

CLASS: L01-B03

# INTRODUCTION
This report outlines the procedures and findings obtained from the Lab C5 Enumeration exercise for IKB21403 – Vulnerability Analysis. The laboratory session focused on exploring how much information can be collected from a target system through various enumeration techniques. This process is an important step in vulnerability assessment because it helps identify available services, system details and potential areas that may require further investigation. The exercises covered different activities, including detecting active hosts, identifying open ports, examining running services, determining the operating system and gathering information from FTP, SMB, DNS, LDAP, NFS, SNMP, RPC, SMTP and NTP protocols.

For the practical session, a virtual environment was prepared using Oracle VirtualBox, where Kali Linux served as the attacking system and Metasploitable 2 acted as the target. These two machines were connected through a virtual network to allow communication and testing to be performed safely without affecting external systems. Throughout the laboratory exercises, the target machine was identified by the IP address `10.0.2.4`, while the attacking machine used `10.0.2.15`.

The laboratory worksheet contains a total of 30 enumeration tasks designed to provide hands-on experience with different information-gathering methods. Students are expected to attempt at least 10 tasks to fulfil the minimum requirement, while all 30 tasks must be completed to obtain full marks. The report presents the commands used, obTo identify whether the target host was reachable on the lab network.
Not every enumeration attempt successfully returned the expected information. Some results indicated that certain ports or services were unavailable, while other commands produced limited or no relevant output. These findings are also included because they help explain the behaviour of the target system and demonstrate the effectiveness and limitations of the enumeration techniques applied.

# OBJECTIVE
-  Discover open ports and identify the services running on the target.
-  Estimate the target operating system using network responses.
-  Collect information from exposed network services.
-  Identify possible information disclosure and insecure service configurations.
-  Compare results from different enumeration tools.
-  Record evidence, explain the findings and state the limitations of each test.servations made and outcomes recorded during the practical session. 

<img width="2560" height="1600" alt="Screenshot 2026-12-19 091445" src="https://github.com/user-attachments/assets/8ac9a6b6-6b98-4648-b8de-0b3994f24d5f" />
