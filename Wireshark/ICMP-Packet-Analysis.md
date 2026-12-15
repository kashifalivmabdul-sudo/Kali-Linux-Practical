ICMP Packet Analysis Using Wireshark

Objective

To capture and analyze ICMP packets exchanged between Kali Linux and the Metasploitable 2 target system.

Lab Environment

- Scanner: Kali Linux
- Target: Metasploitable 2
- Scanner IP: 192.168.199.128
- Target IP: 192.168.199.129
- Network Interface: eth0

Command Used

ping -c 5 192.168.199.129

Wireshark Display Filter

icmp

Procedure

1. Open Wireshark in Kali Linux.
2. Select the "eth0" network interface.
3. Start packet capture.
4. Execute the ping command in the terminal.
5. Apply the "icmp" display filter.
6. Inspect the captured ICMP packets.

Observation

ICMP Echo Request and Echo Reply packets were captured during communication between Kali Linux and the target machine.

This analysis demonstrated how Wireshark can be used to inspect network connectivity and packet-level communication.

Screenshot Evidence

Refer to "Screenshots/05_Wireshark_ICMP.png" in the repository.

Conclusion

Wireshark successfully captured and displayed ICMP traffic, providing practical experience in network packet analysis.

Disclaimer: Packet capture was performed in an authorized, isolated virtual lab environment.
