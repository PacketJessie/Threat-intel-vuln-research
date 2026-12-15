# Threat Intelligence and Vulnerability Research Labs

Hands-on lab write-ups focused on threat intelligence and vulnerability research. They cover collecting attacker data with a cloud honeypot, researching CVEs and the weaknesses behind them, tracing activity in network captures, and testing common web application flaws. Each write-up explains the goal, the tools, what I did, what I learned and how it applies in practice.

All work was done in isolated virtual machines or intentionally vulnerable training applications, for educational purposes only.

Written by Jessie.

## Contents

### Threat intelligence and vulnerability research
| Write-up | Focus |
|---|---|
| [CVE and CWE research](linux-cloud-automation/cve-and-cwe-research.md) | NVD status and backlog, reading CVE records, mapping flaws to weakness types |
| [Network forensics: tracing a harassment email](network-analysis/network-forensics-email-harassment.md) | Attribution from packet captures with Wireshark and NetworkMiner |

### Network analysis
| Write-up | Focus |
|---|---|
| [Wireshark protocol analysis](network-analysis/wireshark-protocol-analysis.md) | Protocol hierarchy, conversations, endpoints, IO and flow graphs |
| [Testing VPN traffic](network-analysis/vpn-traffic-analysis.md) | Plaintext vs encrypted traffic, traceroute |
| [TCP vs UDP in Wireshark](network-analysis/tcp-vs-udp-wireshark.md) | Transport layer behavior and headers |

### Web application vulnerabilities
| Write-up | Focus |
|---|---|
| [Cross-site scripting: attack and defense](web-application-security/xss-attack-and-defense.md) | Stored XSS, cookie theft, session abuse, countermeasures |
| [SQL injection: attack and defense](web-application-security/sql-injection-attack-and-defense.md) | SELECT and UPDATE injection, prepared statements |
| [Error-based SQL injection on a training app](web-application-security/mutillidae-dvwa-sql-injection.md) | Database enumeration step by step |
| [Wapiti scanner walkthrough](web-application-security/wapiti-scanner-walkthrough.md) | Black-box vulnerability scanning |

### Automation
| Write-up | Focus |
|---|---|
| [Ansible automation](linux-cloud-automation/ansible-automation.md) | Playbooks, ansible-navigator, execution environments |

### TryHackMe rooms
| Write-up | Focus |
|---|---|
| [HTTP in Detail](tryhackme-rooms/http-in-detail.md) | URL structure, HTTP methods, status codes, headers, cookies |

## Skills and tools at a glance

| Skill or tool | Where it shows up |
|---|---|
| Threat intelligence and honeypots | [DShield honeypot](linux-cloud-automation/dshield-honeypot-on-aws.md) |
| Vulnerability research (CVE, CWE, NVD) | [CVE and CWE research](linux-cloud-automation/cve-and-cwe-research.md) |
| Vulnerability scanning | [Wapiti](web-application-security/wapiti-scanner-walkthrough.md) |
| Web vulnerabilities (XSS, SQL injection) | [XSS](web-application-security/xss-attack-and-defense.md), [SQL injection](web-application-security/sql-injection-attack-and-defense.md), [Error-based SQLi](web-application-security/mutillidae-dvwa-sql-injection.md) |
| Secure coding fixes | [XSS](web-application-security/xss-attack-and-defense.md), [SQL injection](web-application-security/sql-injection-attack-and-defense.md) |
| Wireshark and packet analysis | [Network forensics](network-analysis/network-forensics-email-harassment.md), [Protocol analysis](network-analysis/wireshark-protocol-analysis.md), [VPN traffic](network-analysis/vpn-traffic-analysis.md), [TCP vs UDP](network-analysis/tcp-vs-udp-wireshark.md) |
| NetworkMiner and digital forensics | [Network forensics](network-analysis/network-forensics-email-harassment.md) |
| AWS and cloud servers | [DShield honeypot](linux-cloud-automation/dshield-honeypot-on-aws.md) |
| Automation and configuration management | [Ansible](linux-cloud-automation/ansible-automation.md) |
| Linux, SSH, command line | [DShield honeypot](linux-cloud-automation/dshield-honeypot-on-aws.md), [Ansible](linux-cloud-automation/ansible-automation.md) |

## Notes
The lab environments, IP ranges and credentials shown are from isolated training setups. Nothing here targets real systems.
