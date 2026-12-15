FTP Packet Analysis Using Wireshark

Objective

To capture and analyze FTP communication between Kali Linux and the Metasploitable 2 target system using Wireshark.

Lab Environment

- Scanner: Kali Linux
- Target: Metasploitable 2
- Scanner IP: 192.168.199.128
- Target IP: 192.168.199.129
- Network Interface: eth0

Command Used

ftp 192.168.199.129

Wireshark Display Filter

ftp

Procedure

1. Open Wireshark in Kali Linux.
2. Select the "eth0" network interface.
3. Start packet capture.
4. Connect to the target using the FTP command.
5. Log in using the authorized lab account.
6. Execute basic FTP commands such as "ls" and "pwd".
7. Apply the "ftp" display filter.
8. Inspect the captured FTP communication.

Observation

FTP communication was successfully captured and inspected using Wireshark.

FTP does not encrypt communication by default. Therefore, login credentials and transferred data may be exposed to anyone able to capture the traffic.

Security Recommendation

Use secure alternatives such as SFTP instead of unencrypted FTP when transferring sensitive information.

Screenshot Evidence

Refer to "Screenshots/06_Wireshark_FTP.png" in the repository.

Conclusion

The exercise demonstrated how Wireshark can capture FTP communication and highlighted the security risks associated with unencrypted network protocols.

Disclaimer: This activity was performed using an authorized account in an isolated virtual lab environment.
