# Network forensics: tracing a harassment email

## Goal
Investigate a public network forensics case study in which anonymous harassing emails were sent from a shared campus network, and narrow the traffic down to a single device.

## Tools
Wireshark, NetworkMiner

## What I did
1. Started from the facts in the case file: the sending times, the protocol used (SMTP) and the public IP from the email header.
2. Opened the capture in Wireshark and filtered on that IP. Because the network used NAT, the traffic pointed to a private address behind it.
3. Used the IPv4 statistics view to see which hosts talked to that address, then added a time column to line up activity with the email timestamps.
4. Filtered for the packets that carried the emails and confirmed that one internal host was the source.
5. Pulled the host's MAC address and vendor, then searched the traffic for webmail activity from that MAC, which exposed an account name.
6. Opened the same capture in NetworkMiner and cross-checked the Messages, Credentials and Hosts tabs. They confirmed the same host, the same account and visits to an anonymous email site.

## Key takeaways
* A public IP behind NAT is only the start. The private address, MAC and application data are what identify a device.
* Using two tools on the same capture gave an independent confirmation of the finding.
* Time correlation between packets and external events (the email timestamps) is what ties the evidence together.

## How this applies in the real world
Incident responders and forensic analysts use the same workflow to attribute activity to a device: pivot from a public IP to internal hosts, correlate timestamps, then confirm with a second tool before writing conclusions.

## Screenshots
![Filtered packet list showing the source host](images/forensics-01-filtered-packets.png)
![NetworkMiner hosts tab](images/forensics-02-networkminer-hosts.png)
