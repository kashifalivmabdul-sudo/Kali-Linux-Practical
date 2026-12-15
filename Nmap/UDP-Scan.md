UDP Port Scan

Objective

To identify UDP ports and their states on the target system using Nmap.

Lab Environment

- Scanner: Kali Linux
- Target: Metasploitable 2
- Scanner IP: 192.168.199.128
- Target IP: 192.168.199.129

Command Used

sudo nmap -sU --top-ports 20 192.168.199.129

Command Explanation

- "sudo" – Runs the command with elevated privileges.
- "nmap" – Network scanning tool.
- "-sU" – Performs a UDP scan.
- "--top-ports 20" – Scans the 20 most common UDP ports.
- "192.168.199.129" – Target IP address.

Results

The scan identified different UDP port states, including:

- 53 – Open (DNS)
- 68 – Open|Filtered
- 69 – Open|Filtered
- 137 – Open (NetBIOS Name Service)

Other scanned ports were reported as closed.

Note: Open|Filtered means Nmap could not determine whether the port was open or filtered.

Observation

The UDP scan helped identify UDP services and their port states. The results provide useful information for further network security assessment.

Screenshot Evidence

Refer to "Screenshots/02_UDP_Scan.png" in the repository.

Conclusion

The UDP scan successfully examined the selected common UDP ports and identified services requiring further review.

Disclaimer: This scan was performed in an authorized, isolated virtual lab environment.
