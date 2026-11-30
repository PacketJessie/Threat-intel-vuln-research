# Ansible automation

## Goal
Learn the basics of Ansible by running automation from a controller against managed hosts over SSH.

## Tools
Ansible, ansible-navigator

## What I did
1. Set up the environment and confirmed Ansible and `ansible-navigator` worked.
2. Used the navigator's text interface to run and inspect plays, and edited an inventory file to add a host.
3. Read how a **playbook** is structured: target hosts plus a list of tasks that describe a desired state.
4. Configured navigator through its `ansible-navigator.yml` file and compared interactive mode with `stdout` mode.
5. Learned about **execution environments**: container images that make a playbook run the same way on any machine.

## Key takeaways
* Ansible is agentless and uses SSH, so there is little to install on managed hosts.
* Describing the desired state makes runs repeatable and safe to run twice.
* Execution environments remove the "works on my machine" problem for automation.

## How this applies in the real world
Infrastructure and security teams use Ansible to apply configuration baselines and patches consistently across many hosts, and to rebuild systems quickly after an incident.

## Screenshots
![ansible-navigator interface](images/ansible-01-navigator.png)
![Playbook run output](images/ansible-02-playbook-run.png)
