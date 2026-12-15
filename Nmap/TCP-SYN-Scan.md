TCP SYN Scan

Objective

To identify open TCP ports on the target machine using Nmap's TCP SYN scanning technique.

Lab Environment

- Scanner: Kali Linux
- Target: Metasploitable 2
- Scanner IP: 192.168.199.128
- Target IP: 192.168.199.129

Command Used

nmap -sS 192.168.199.129

Command Explanation

- "nmap" – Network scanning tool.
- "-sS" – Performs a TCP SYN scan.
- "192.168.199.129" – Target IP address.

Results

The scan identified 23 open TCP ports on the target system.

Some identified services included:

- 21 – FTP
- 22 – SSH
- 23 – Telnet
- 25 – SMTP
- 53 – DNS
- 80 – HTTP
- 3306 – MySQL
- 5432 – PostgreSQL
- 5900 – VNC

Observation

The target system exposed multiple network services. These results help identify the system's network attack surface and areas requiring further security review.

Screenshot Evidence

Refer to "Screenshots/01_TCP_SYN_Scan.png" in the repository.

Conclusion

The TCP SYN scan successfully identified open TCP ports and provided an initial overview of the target system's exposed services.

Disclaimer: This scan was performed in an authorized, isolated virtual lab environment.
