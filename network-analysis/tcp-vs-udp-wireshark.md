# TCP vs UDP in Wireshark

## Goal
Use a packet capture to see how TCP and UDP differ in practice.

## Tools
Wireshark

## What I did
* Opened a provided capture and separated TCP and UDP conversations with display filters.
* Looked at a DNS exchange running over UDP and read its header fields: source port, destination port, length and checksum.
* Compared that with a TCP session, including the handshake and acknowledgments.

## Key takeaways
| | TCP | UDP |
|---|---|---|
| Connection | Connection oriented, handshake first | Connectionless |
| Reliability | Ordered, retransmits lost data | Best effort |
| Overhead | Larger header, more state | 8 byte header, stateless |
| Typical use | Web, file transfer, email | DNS, streaming, voice |

Choosing between them is a trade-off between reliability and speed. Seeing the header fields in real packets made the difference concrete.

## How this applies in the real world
Knowing how TCP and UDP behave helps when troubleshooting slow or dropped connections and when writing firewall rules, since the two protocols fail in different ways.

## Screenshots
![UDP header fields](images/tcpudp-01-udp-header.png)
![TCP handshake](images/tcpudp-02-tcp-handshake.png)
