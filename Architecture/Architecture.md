# Lab Architecture

## Current Architecture

The Physical Data Center Technician Lab consists of a Dell OptiPlex 7010 SFF running Ubuntu Server 24.04 LTS, connected to the home network through a NETGEAR GS308Ev4 managed switch.

The environment supports remote Linux administration, hardware maintenance, storage management, and network configuration.

### Network Diagram

```mermaid
flowchart TB
    Internet((Internet))
    Router["Xfinity XB8 Router<br/>Gateway: 10.0.0.1"]
    Switch["NETGEAR GS308Ev4<br/>DCT-LAB-SW01<br/>Management: 10.0.0.152"]

    Server["Dell OptiPlex 7010 SFF<br/>Ubuntu Server 24.04 LTS<br/>10 GB RAM | Dual 128 GB SSDs<br/>10.0.0.164"]
    Laptop["Windows Laptop<br/>USB Ethernet / Wi-Fi<br/>SSH Administration"]
    PS["PlayStation"]

    Internet --- Router
    Router ---|"Port 1"| Switch
    Switch ---|"Port 2"| PS
    Switch ---|"Port 3"| Server
    Switch ---|"Port 4"| Laptop
    Router -.->|"Wi-Fi"| Laptop
    Laptop -.->|"SSH TCP/22"| Server
```

---

## Infrastructure Overview

| Component | Configuration |
|---|---|
| Server | Dell OptiPlex 7010 SFF |
| Processor | Intel Core i5-3470 |
| Memory | 10 GB DDR3 |
| Primary Storage | Samsung PM851 128 GB SSD (LVM) |
| Secondary Storage | Patriot P210 128 GB SSD (ext4) |
| Operating System | Ubuntu Server 24.04 LTS |
| Network Switch | NETGEAR GS308Ev4 |
| Home Router | Xfinity XB8 |
| Networking | Gigabit Ethernet / DHCP |
| Remote Administration | OpenSSH |
| Additional Storage Mount | `/mnt/lab-storage` |

> IP addresses shown reflect the verified lab configuration and may change through DHCP.

---

## VLAN Configuration Summary

During Phase 6, VLAN 10 (`SERVER-LAB`) was configured using Advanced 802.1Q to isolate the Ubuntu Server and Windows laptop from the home network.

| VLAN | Purpose | Ports |
|---|---|---|
| VLAN 1 | Home Network | 1, 2, 5–8 |
| VLAN 10 | Server Lab | 3, 4 |

**Validation Completed:**
- Configured VLAN membership and PVIDs.
- Assigned static IP addresses within VLAN 10.
- Verified same-VLAN connectivity using ping and SSH.
- Confirmed VLAN isolation through connectivity and ARP testing.

**Final State:** Normal home-network connectivity was restored using DHCP and PVID 1 on all ports. VLAN 10 remains saved on the switch but is not actively used for incoming untagged traffic on Ports 3 and 4.

**Project Status: Completed**
