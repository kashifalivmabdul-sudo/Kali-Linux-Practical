Service Version Detection

Objective

To identify the services and their software versions running on the target system using Nmap.

Lab Environment

- Scanner: Kali Linux
- Target: Metasploitable 2
- Scanner IP: 192.168.199.128
- Target IP: 192.168.199.129

Command Used

nmap -sV 192.168.199.129

Command Explanation

- "nmap" – Network scanning tool.
- "-sV" – Detects service and version information.
- "192.168.199.129" – Target IP address.

Key Results

The scan identified several services and their versions:

Port| Service| Detected Version
21| FTP| vsftpd 2.3.4
22| SSH| OpenSSH 4.7p1
25| SMTP| Postfix
53| DNS| ISC BIND 9.4.2
80| HTTP| Apache 2.2.8
3306| MySQL| 5.0.51a
5432| PostgreSQL| 8.3.0–8.3.7
5900| VNC| Protocol 3.3
6667| IRC| UnrealIRCd
8180| HTTP| Apache Tomcat

Observation

The scan revealed multiple services running on the target system, including older software versions. These findings indicate potential security concerns that require further validation.

Screenshot Evidence

Refer to "Screenshots/03_Service_Version.png" in the repository.

Conclusion

Service version detection provided useful information about the software and services exposed by the target system.

Disclaimer: This scan was performed in an authorized, isolated virtual lab environment.
