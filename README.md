# 🖥️ Physical Data Center Technician Lab

A hands-on infrastructure lab focused on developing practical skills in hardware maintenance, Linux server administration, networking, and data center operations.

This project documents the deployment, configuration, troubleshooting, and maintenance of a physical Linux server using a Dell OptiPlex 7010 SFF.

**Project Status: ✅ Completed**

## ⚙️ Lab Environment

| Component | Specifications |
|-----------|----------------|
| Server | Dell OptiPlex 7010 SFF |
| Processor | Intel Core i5-3470 @ 3.20 GHz |
| Memory | 10 GB DDR3 (1333 MT/s) |
| Primary Storage | Samsung 128 GB SATA SSD |
| Secondary Storage | Patriot P210 128 GB SATA SSD |
| Operating System | Ubuntu Server 24.04 LTS |
| Network Switch | NETGEAR GS308E 8-Port Gigabit |
| Networking | Gigabit Ethernet, DHCP |
| Remote Administration | OpenSSH |
| Home Router | Xfinity XB8 |
| Storage Management | LVM, GPT, ext4 |
## 🌐 Current Architecture

The lab consists of a physical Ubuntu Server connected to a home network through a NETGEAR GS308Ev4 managed switch.

The server supports remote administration through SSH and includes two SATA SSDs for operating system and additional storage management.

During Phase 6, an isolated VLAN was configured and tested before restoring normal home-network connectivity.

**Current Configuration**
- Ubuntu Server connected through Gigabit Ethernet
- DHCP-based IPv4 addressing
- Remote SSH administration
- 10 GB DDR3 RAM
- Dual 128 GB SATA SSDs
- Secondary SSD mounted at `/mnt/lab-storage`
- NETGEAR GS308Ev4 managed switch



📁 [View Architecture Documentation](Architecture/Architecture.md)

## 📋 Project Roadmap

| Phase | Description | Status |
|-------|-------------|--------|
| [Phase 1](Phase-1-Hardware-Inspection/) | Hardware Inspection & Inventory | ✅ Complete |
| [Phase 2](Phase-2-Ubuntu-Deployment/) | Bare-Metal Ubuntu Deployment | ✅ Complete |
| [Phase 3](Phase-3-Networking/) | Network Cabling & Remote Administration | ✅ Complete |
| [Phase 4](Phase-4-Hardware-Upgrades/) | RAM & Storage Upgrades | ✅ Complete |
| [Phase 5](Phase-5-Storage-Administration/) | Linux Storage Administration | ✅ Complete |
| [Phase 6](Phase-6-Switching-and-VLANs/) | Managed Switching & VLANs | ✅ Complete |


## 🛠️ Technical Skills

**Hardware**
- Component identification and inspection
- RAM installation and validation
- SATA storage maintenance
- BIOS configuration and troubleshooting

**Networking**
- Cat6 Ethernet termination and testing
- Managed switch configuration
- 802.1Q VLANs and PVIDs
- DHCP and static IPv4 addressing
- VLAN isolation and connectivity testing

**Linux Administration**
- Bare-metal Ubuntu Server deployment
- SSH remote administration
- Linux storage management
- GPT partitioning and ext4 filesystems
- LVM configuration
- Persistent filesystem mounting

**Infrastructure Operations**
- Hardware inventory
- Technical troubleshooting
- System validation
- Network configuration
- Technical documentation

## 🚀 Final Project Status

Successfully deployed, upgraded, configured, and validated a physical Ubuntu Server environment.

Key accomplishments include:
 
- Bare-metal Ubuntu Server installation
- Memory upgrade from 4 GB to 10 GB
- Secondary SATA SSD installation and configuration
- Ethernet cable termination and testing
- Remote SSH administration
- Managed switch installation and configuration
- VLAN 10 creation, connectivity testing, and isolation validation
- Restoration of normal networking after VLAN testing
- Successful post-reboot hardware and storage verification
 
**All six project phases have been completed.**
 
Detailed implementation steps, validation results, and screenshots are documented within the corresponding phase folders.


