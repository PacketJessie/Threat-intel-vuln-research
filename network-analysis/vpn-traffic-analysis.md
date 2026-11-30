# Testing VPN traffic

## Goal
Compare what an observer can see on the network with and without a VPN.

## Tools
Wireshark, traceroute, a commercial VPN client

## What I did
1. With the VPN off, I loaded a plain HTTP test site while capturing. The HTTP packets and the TCP stream bytes were readable text.
2. I looked at the layers in the packet details: Ethernet at layer 2, IP at layer 3, TCP at layer 4, HTTP above.
3. With the VPN on, I repeated the capture. The payload was unreadable, and I did not find any leaks to the internet in three attempts. The only clear-text packets left were local network traffic.
4. I used traceroute to map the hops, round-trip times and timeouts on the path to the destination.

## Key takeaways
* Without encryption, anything in the payload is visible to anyone on the path.
* A VPN protects the payload and hides the real destination from the local network, but it does not make the user anonymous to the VPN provider.
* Timeouts in traceroute are not always a failure. Many routers simply do not answer probes.

## How this applies in the real world
The same capture method is used to verify that a VPN or TLS deployment really hides sensitive data, and to prove to stakeholders that traffic is encrypted in transit.

## Screenshots
![Unencrypted HTTP stream](images/vpn-01-http-plaintext.png)
![Encrypted traffic with VPN on](images/vpn-02-encrypted.png)
