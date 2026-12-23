# SOC-Analyst-Home-Lab

My home lab that is running on Proxmox. I am using it to learn how to monitor a network, configure log ingestion, and get familiar with basic attack/defense workflows.

## Hardware
- Ryzen 3 3300X, GTX 1060 6GB, 16GB RAM (planning to bump this to 32GB)
- Running Proxmox VE. Since I only have 16GB of RAM, I don't keep every VM running at once, I just spin up what I need for whatever I'm testing mostly turning kali and windows11 server off and on.

<img width="437" height="427" alt="image" src="https://github.com/user-attachments/assets/d1e4ab77-9443-48a6-913c-6337530092a4" />


## What is inside my lab
- **pfSense** (`192.168.50.1`) - firewall/router on `vmbr1`
- **Ubuntu Server** - running Wazuh in Docker and OWASP Juice Shop
- **Windows Server 2022** - Active Directory / DNS
- **Windows 11** - workstation with Sysmon / EventChannel logs going to Wazuh
- **Kali Linux** - for running scans and testing attacks against the lab

## What I've got working so far
- Proxmox network with pfSense handling the `192.168.50.0/24` subnet
- Wazuh single-node Docker setup on Ubuntu Server
- pfSense syslog forwarding to Wazuh (with a basic rule `100200` picking them up)
- Windows EventChannel logs showing up in Wazuh
- Backups of my `ossec.conf`, `local_decoder.xml`, and `local_rules.xml` saved on the Ubuntu host

## What I'm working on next
- Bind-mounting my custom Wazuh configs into `docker-compose.yml` so they stick after container rebuilds
- Filtering out noisy DHCP lease logs and writing better rules for pfSense/auth events
- full writeups of attack and response(starting with basic scans and login attempts)
