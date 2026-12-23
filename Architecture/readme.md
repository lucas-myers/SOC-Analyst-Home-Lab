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
