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

## Architecture
```mermaid
flowchart TB
    subgraph WAN["Home Network / WAN"]
        ISP["ISP / Home Router<br/>192.168.1.0/24"]
    end

    subgraph PROXMOX["Proxmox VE Host (16 GB RAM)"]
        VMBR0["vmbr0<br/>WAN / Management"]
        VMBR1["vmbr1<br/>Lab Bridge (192.168.50.0/24)"]

        PFS["VM 100: pfSense<br/>WAN: 192.168.1.149<br/>LAN: 192.168.50.1"]
        KALI["VM 101: Kali Linux"]
        WIN11["VM 102: Windows 11"]
        UBUNTU["VM 103: Ubuntu Server<br/>192.168.50.102"]
        DC["VM 104: Windows Server 2022<br/>AD / DNS"]

        subgraph DOCKER["Docker on VM 103"]
            WAZUH["Wazuh Single-Node<br/>UDP 514 Syslog"]
            JUICE["OWASP Juice Shop"]
        end
    end

    subgraph PLANNED["Later / Notes"]
        CISCO["Cisco Switch"]
        SPLUNK["Splunk Note"]
    end

    ISP <--> VMBR0
    VMBR0 --- PFS
    PFS --- VMBR1

    VMBR1 --- KALI
    VMBR1 --- WIN11
    VMBR1 --- UBUNTU
    VMBR1 --- DC

    UBUNTU --- DOCKER

    PFS -.->|"syslog 514/udp"| WAZUH
    WIN11 -.->|"EventChannel / Sysmon"| WAZUH
    DC -.->|"logs"| WAZUH
    KALI -.->|"testing"| JUICE
    KALI -.->|"testing"| DC
    KALI -.->|"testing"| WIN11

    CISCO -.->|"future"| PROXMOX
    WAZUH -.->|"alt SIEM"| SPLUNK
```
