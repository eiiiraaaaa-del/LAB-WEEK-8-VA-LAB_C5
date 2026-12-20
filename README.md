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


**Challenge 1 — NetBIOS Enumeration**

NetBIOS enumeration is used to collect basic information about a computer on a local network, such as its hostname, workgroup, and active file-sharing services. On Windows 10, nbtstat -A 192.168.150.128 was run against the Metasploitable 2 target (uppercase -A is required for IP addresses).
Finding: The target returned its NetBIOS table on both Ethernet adapters, revealing the hostname METASPLOITABLE (<00>, <03>, and <20> file sharing active), the workgroup WORKGROUP (<00>, <1D>, <1E>), and MSBROWSE <01>. The MAC address appeared as 00-00-00-00-00-00, which is normal for Samba on Linux.
Security Note: Exposing NetBIOS names reveals useful system details on a local network. Disable NetBIOS over TCP/IP if unused and block ports 137–139 with a firewall.
Evidence:
<img width="1222" height="752" alt="C1" src="https://github.com/user-attachments/assets/5906fb7a-841e-4479-aaff-10e5023dd572" />
Figure 1. NetBIOS remote machine name table returned by nbtstat -A on Windows 10.

**Challenge 2 — Fast Nmap Scan**

A fast Nmap scan checks the 100 most common TCP ports (instead of the usual 1,000) to quickly discover running services. In Windows 10 Zenmap (Nmap 7.993), nmap -F 192.168.150.128 completed in 2.84 seconds.
Finding: 18 TCP ports were open and 82 were closed (reset), with VMware MAC address 00:0C:29:E7:DC:D3. Open services included file sharing (21, 139, 445, 2049, 2121), remote access and GUI (22, 23, 513, 514, 5900, 6000), web/mail/DNS (25, 53, 80, 8009), and databases/RPC (111, 3306, 5432).
Security Note: Running 18 open services—especially unencrypted ones like Telnet (23), rlogin/rsh (513–514), and exposed databases (3306, 5432)—increases the attack surface. Close unused services and replace Telnet with SSH.
Evidence:
<img width="1216" height="692" alt="C2" src="https://github.com/user-attachments/assets/1d1d56f3-9f4d-4185-88df-8b757ea53e45" />
Figure 2. Zenmap fast TCP scan (-F) showing 18 open ports and 82 closed ports on Metasploitable 2.

**Challenge 3 — DNS Records**

DNS (Domain Name System) enumeration looks up public records to see how a domain maps to IP addresses, mail servers, and name servers. On Kali Linux, nslookup google.com, dig ANY google.com (20 ms, TCP), and dig MX google.com (11 ms, UDP) were run via the NAT DNS forwarder (192.168.176.2#53).
Finding: The lookups returned 6 IPv4 (A) addresses, 4 IPv6 (AAAA) addresses, 4 authoritative name servers (ns1–ns4.google.com), 1 mail server (10 smtp.google.com.), plus SOA and HTTPS records. Multiple A/AAAA and NS records help spread traffic and keep the site reliable.
Note: Public DNS records are meant to be visible, but internal hostnames should never be published publicly and unauthorized zone transfers should be blocked.
Evidence:
<img width="1908" height="1018" alt="C3 v1" src="https://github.com/user-attachments/assets/f5b44e29-6dbc-4b60-8170-7c102e409f32" />
<img width="2006" height="1288" alt="C3 v2" src="https://github.com/user-attachments/assets/e04fd3d2-40b4-4785-8b94-73bfcb3e7be4" />
<img width="1550" height="766" alt="C3 v3" src="https://github.com/user-attachments/assets/cbd4992b-9de4-4b87-9117-547ab7d4b4f1" />
Figure 3. DNS lookup outputs from nslookup, dig ANY, and dig MX for google.com on Kali Linux.

**Challenge 4 — SNMPwalk**

SNMP (Simple Network Management Protocol) helps admins monitor network devices on UDP port 161. On Kali Linux, sudo nmap -sU -p 161 192.168.150.128 checked if the port was open, followed by snmpwalk -v1 -c public 192.168.150.128 using the default read-only string public.
Finding: Nmap confirmed 161/udp closed snmp, and snmpwalk timed out with no response. No system, interface, or process details were leaked.
Limitation: Because SNMP is closed by default on Metasploitable 2, no data could be collected. If enabled in production, SNMPv1 with public should be replaced with encrypted SNMPv3.
Evidence:
<img width="1664" height="554" alt="C4" src="https://github.com/user-attachments/assets/0dd31ab5-d483-4db4-858d-a88f2eb0a2ca" />
Figure 4. UDP port 161 scan confirming SNMP is closed, followed by snmpwalk timing out.

**Challenge 5 — TTL OS Fingerprinting**

TTL (Time to Live) OS fingerprinting estimates a target's operating system family using the TTL countdown value returned in ping replies. From Windows 10, ping 192.168.150.128 sent four 32-byte ICMP echo requests across the Host-only network.
Finding: All 4 replies succeeded (0% loss, average time 2 ms) with TTL=64. Because both VMs sit directly on the same subnet with no routers between them, a TTL of 64 points to Linux/Unix (matching Metasploitable 2's Ubuntu OS; Windows typically uses ~128 and Cisco/BSD ~255).
Limitation: TTL only suggests a rough OS family, as firewalls or custom configurations can change it. Blocking unnecessary ICMP traffic can reduce passive fingerprinting.
Evidence:
<img width="1212" height="688" alt="C5" src="https://github.com/user-attachments/assets/ad4dc2aa-9fb6-48cd-856c-ce024685cf7e" />
Figure 5. Windows ping replies showing TTL=64 across all four ICMP echo responses.

**Challenge 6 — Anonymous LDAP Query**

LDAP (Lightweight Directory Access Protocol) acts like a digital directory for user accounts, groups, and computers on TCP port 389. On Kali Linux, ldapsearch -x -H ldap://192.168.150.128 -b "dc=example,dc=com" attempted an anonymous (no-password) query.
Finding: The command failed with ldap_sasl_bind(SIMPLE): Can't contact LDAP server (-1), returning no directory entries or usernames. This matches Challenge 2, where port 389 was not open.
Limitation: No LDAP service is running on Metasploitable 2. On servers that do run LDAP, anonymous binds should be disabled and encrypted LDAPS (port 636) should be used.
Evidence:
<img width="1408" height="418" alt="C6" src="https://github.com/user-attachments/assets/2791bd47-2378-42cf-b082-61dfdc95141c" />
Figure 6. Anonymous ldapsearch attempt failing to reach an LDAP server on port 389.

**Challenge 7 — SMTP VRFY / EXPN**

SMTP enumeration checks whether an email server on port 25 lets attackers verify valid usernames (VRFY) or expand mailing lists (EXPN). Using Netcat on Kali Linux (nc -nv 192.168.150.128 25), raw SMTP commands were sent directly to the server.
Finding: The banner revealed 220 metasploitable.localdomain ESMTP Postfix (Ubuntu). VRFY root and VRFY msfadmin returned 252 (accepted), while VRFY fakeuser123 returned 550 (unknown user). EXPN admin was not supported (502).
Security Note: Different responses for real vs. fake usernames let attackers guess valid accounts. Disable VRFY/EXPN in Postfix (disable_vrfy_command = yes) and hide unnecessary banner details.
Evidence:
<img width="1586" height="488" alt="C7" src="https://github.com/user-attachments/assets/22015e28-dff2-40d3-975d-2a8fbf4971d9" />
Figure 7. Manual Netcat SMTP session testing VRFY, EXPN, and QUIT on port 25.

**Challenge 8 — NTP Enumeration**

NTP (Network Time Protocol) synchronizes system clocks over UDP port 123 and can sometimes reveal connected time peers. On Kali Linux, sudo nmap -sU -p 123 192.168.150.128 checked port 123, followed by ntpq -p 192.168.150.128 to query peers.
Finding: Nmap reported 123/udp closed ntp, and ntpq -p returned ***Socket error; probably ntpd is not running. No peer list or clock information was exposed.
Limitation: Because no NTP daemon is running on Metasploitable 2, no time-server details could be retrieved. If enabled, restrict NTP queries to trusted networks.
Evidence:
<img width="1316" height="596" alt="C8" src="https://github.com/user-attachments/assets/eb96842e-2626-4736-8110-90678d4cfc4c" />
Figure 8. UDP port 123 scan showing NTP closed, followed by ntpq reporting a socket error.

**Challenge 9 — FTP Banner**

FTP banner grabbing connects to port 21/tcp to read the server's welcome message and identify its software version without logging in. On Kali Linux, nc -nv 192.168.150.128 21 was used to connect directly to the FTP service.
Finding: Port 21 was open and immediately exposed the banner 220 (vsFTPd 2.3.4). This outdated version is publicly known for a backdoor vulnerability (CVE-2011-2523).
Security Note: Exposing exact outdated version numbers makes it easy for attackers to find matching exploits. Replace plain FTP with encrypted SFTP and minimize version info in banners.
Evidence:
<img width="866" height="246" alt="C9" src="https://github.com/user-attachments/assets/9d7bb715-7daf-4c4f-89d5-ee9fb6731041" />
Figure 9. Netcat connecting to port 21 and capturing the vsFTPd 2.3.4 banner.

**Challenge 10 — Anonymous FTP Login**

Anonymous FTP allows anyone to log in as a guest using the username anonymous without a personal account. Using the built-in FTP client on Windows 10, ftp 192.168.150.128 was run to test guest login and list files.
Finding: Guest login succeeded (230 Login successful.) on vsFTPd 2.3.4. Running ls and dir both succeeded (226 Directory send OK.), and pwd showed the root directory (/) was currently empty.
Security Note: Allowing anonymous login creates unnecessary exposure, and standard FTP sends data in plain text. Disable anonymous access (anonymous_enable=NO) and switch to SFTP.
Evidence:
<img width="1234" height="686" alt="C10" src="https://github.com/user-attachments/assets/e994e5d0-26e7-44c6-bb8b-d7ae64f8e481" />
Figure 10. Successful anonymous FTP login from Windows 10 showing an empty root directory.

