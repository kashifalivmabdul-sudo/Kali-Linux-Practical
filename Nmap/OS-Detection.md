Operating System Detection

Objective

To identify the operating system running on the target machine using Nmap OS detection.

Lab Environment

- Scanner: Kali Linux
- Target: Metasploitable 2
- Scanner IP: 192.168.199.128
- Target IP: 192.168.199.129

Command Used

sudo nmap -O 192.168.199.129

Command Explanation

- "sudo" – Runs Nmap with elevated privileges.
- "nmap" – Network scanning tool.
- "-O" – Enables operating system detection.
- "192.168.199.129" – Target IP address.

Results

The scan identified the following information:

- Device Type: General Purpose
- Operating System Family: Linux
- Running OS: Linux 2.6.X
- OS Details: Linux 2.6.9–2.6.33
- Network Distance: 1 Hop

Observation

The target system was identified as running a Linux 2.6 kernel. The detected operating system information can help administrators evaluate software support and security maintenance requirements.

Screenshot Evidence

Refer to "Screenshots/04_OS_Detection.png" in the repository.

Conclusion

Nmap OS detection provided useful information about the target system's operating system and network distance.

Disclaimer: This scan was performed in an authorized, isolated virtual lab environment.
