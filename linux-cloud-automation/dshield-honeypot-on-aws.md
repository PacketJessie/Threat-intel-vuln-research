# DShield honeypot on AWS

## Goal
Deploy a honeypot in the cloud, let it collect real internet scanning and attack traffic, and look at what it logs.

## Tools
AWS EC2, SSH, the DShield honeypot sensor, SANS Internet Storm Center (ISC) account

## What I did
1. Created a SANS ISC account, which is used to submit honeypot data.
2. Launched a small Linux instance on AWS and connected to it over SSH.
3. Updated the server and installed the Python dependencies, then rebooted.
4. Cloned the DShield project and ran its installer. The prompts ask for the ISC account details and for which addresses and ports may administer the server.
5. Ran the status script to confirm the sensor and its services were running.
6. Changed the instance's security group inbound rules to allow traffic from anywhere, so the honeypot would be visible to scanners, and tested access.
7. Reviewed the logs to see what connected and how the honeypot recorded it.

## Key takeaways
* A public server starts receiving automated login attempts within minutes, mostly on SSH and Telnet.
* Opening a security group to the world is acceptable for an isolated honeypot and a mistake for anything else.
* Honeypot logs give practical threat intelligence: source addresses, usernames and passwords tried, and commands run.

## How this applies in the real world
Honeypots feed threat intelligence teams with real attacker behavior. The skills here (cloud deployment, security groups, log review) carry over to hardening and monitoring production cloud servers.

## Screenshots
![Honeypot status after installation](images/honeypot-01-status.png)
![Log summary](images/honeypot-02-logs.png)
