# Wireshark protocol analysis

## Goal
Capture and analyze traffic from three different packet captures (short, long and web) and learn which Wireshark views answer which questions.

## Tools
Wireshark, NetworkMiner

## What I did
* Applied display filters to find which protocols appear in each capture: ARP, TCP, UDP, HTTP, HTTPS, FTP, ICMP, DNS, DHCP, mail protocols, SSH and SMB. Some, like ICMP and DHCP, were absent from all three.
* Used **Follow TCP Stream** to rebuild a conversation. Unencrypted streams showed readable requests and responses. Encrypted streams did not.
* Used **Protocol Hierarchy** to see the share of packets and bytes per protocol, which gives a quick baseline of "normal".
* Used **Conversations** and **Endpoints** to find the busiest hosts and the largest transfers.
* Used **IO Graphs** and **Flow Graphs** to see traffic over time and the order of packets in a connection.

## Key takeaways
* Protocol hierarchy is a fast way to spot something that does not belong, for example SMB in a segment that should only carry web traffic.
* Conversation and endpoint statistics are useful for spotting unknown external addresses and unusually large transfers, which can point to exfiltration or command and control.
* Encrypted traffic hides payloads from analysts and attackers alike, so metadata such as timing and volume matters more.

## How this applies in the real world
A SOC analyst reviewing a suspicious segment would start with protocol hierarchy and conversation statistics to find unexpected protocols or unusually large transfers, then follow a stream to confirm.

## Screenshots
![Follow TCP stream](images/wireshark-01-follow-tcp-stream.png)
![Protocol hierarchy](images/wireshark-02-protocol-hierarchy.png)
![Conversations](images/wireshark-03-conversations.png)
