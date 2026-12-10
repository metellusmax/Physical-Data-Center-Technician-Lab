# Phase 6: Managed Switch Installation & Configuration

**Project:** Physical Data Center Technician Lab  
**System:** NETGEAR GS308Ev4  
**Switch Name:** DCT-LAB-SW01  
**Status:** ✅ Completed

## 🎯 Objective

Install and configure a managed Gigabit Ethernet switch to support physical network connectivity, device management, and network segmentation exercises.

This phase focuses on switch installation, port identification, management access, and connectivity validation.

---

## ⚙️ 1. Switch Environment

| Component | Configuration |
|---|---|
| Manufacturer | NETGEAR |
| Model | GS308Ev4 |
| Switch Type | Layer 2 Easy Smart Managed |
| Ethernet Ports | 8 Gigabit |
| Firmware Version | V1.0.1.9 |
| Switch Name | DCT-LAB-SW01 |
| Management IP | 10.0.0.152 |
| IP Assignment | DHCP |
| Home Router | Xfinity XB8 |

---

## 🔌 2. Physical Installation & Cabling

**Why This Step Matters:**

Proper physical connectivity establishes the foundation for reliable communication between network devices. Documenting port assignments also simplifies troubleshooting and future maintenance.

Connected the GS308Ev4 to the existing home network using Cat6 Ethernet cables.

### Port Assignments

| Switch Port | Connected Device |
|---|---|
| 1 | Xfinity XB8 Router |
| 2 | PlayStation |
| 3 | Dell OptiPlex Ubuntu Server |
| 4 | Windows Laptop (USB-to-Ethernet) |
| 5–8 | Available |

### Validation

- Powered on the switch.
- Verified Ethernet link indicators.
- Confirmed the router and Ubuntu Server established physical connections.
- Connected the Windows laptop using a USB Gigabit Ethernet adapter.


---

## 🖥️ 3. Switch Management Configuration

**Why This Step Matters:**

A managed switch provides administrative access to monitor connected devices, review port settings, and configure network features.

### Management Access

Identified the switch's DHCP-assigned management address:

`10.0.0.152`

Accessed the switch's web management interface through a browser.

### Initial Configuration

1. Logged into the management interface.
2. Changed the default administrator password.
3. Configured the switch name as `DCT-LAB-SW01`.
4. Verified the model and firmware version.
5. Reviewed the switch's management settings.

### Configuration Results

| Setting | Verified Value |
|---|---|
| Switch Name | DCT-LAB-SW01 |
| Firmware | V1.0.1.9 |
| Management IP | 10.0.0.152 |
| DHCP | Enabled |
| Administrator Password | Updated |

**Result:** Successfully configured and secured the switch's administrative access.




## 🔍 4. Port Status & Link Verification

**Why This Step Matters:**

An active Ethernet connection does not necessarily mean a device is operating at its expected speed.

Verifying negotiated link speed helps identify potential cabling, hardware, or connection issues.

### Port Verification

Used the GS308Ev4 management interface to inspect the connected ports.

### Results

| Port | Device | Negotiated Speed |
|---|---|---|
| 1 | Xfinity XB8 | 1000 Mbps Full Duplex |
| 2 | PlayStation | Link Down (Device Powered Off) |
| 3 | Ubuntu Server | 1000 Mbps Full Duplex |
| 4 | Windows Laptop | 1000 Mbps |

The router and Ubuntu Server successfully negotiated Gigabit Ethernet connections.

The PlayStation's link was inactive during testing because the device was powered off.


## 🌐 5. Network Connectivity Validation

**Why This Step Matters:**

Physical link indicators confirm that Ethernet connections are established, but additional testing is required to verify communication between devices.

### Ubuntu Server Verification

Executed:

```bash
ip -br addr
```

Displays network interfaces and assigned IP addresses.

```bash
ping -c 4 10.0.0.1
```

Tests connectivity to the home router.

```bash
ping -c 4 1.1.1.1
```

Tests external IP connectivity.

### Windows Laptop Verification

Executed:

```powershell
Get-NetAdapter
```

Displays detected network adapters and their connection status.

```powershell
Get-NetIPConfiguration -InterfaceAlias "Ethernet 5"
```

Displays the USB Ethernet adapter's IP configuration.

```powershell
ping -S 10.0.0.2 10.0.0.1
```

Tests router connectivity using the laptop's Ethernet IP address.

### Validation Results

| Test | Result |
|---|---|
| Ubuntu Ethernet Detection | PASS |
| Ubuntu Router Connectivity | PASS |
| Ubuntu Internet Connectivity | PASS |
| Windows USB Ethernet Detection | PASS |
| Windows Gigabit Link | PASS |
| Windows Router Connectivity | PASS |
| SSH Through Managed Switch | PASS |

**Result:** Successfully verified network connectivity through the GS308Ev4.


## 🏁 Outcome

Successfully installed and configured the NETGEAR GS308Ev4 managed switch.

The switch provides Gigabit Ethernet connectivity between the home router, Ubuntu Server, and Windows laptop.

Administrative access was secured, port assignments were documented, and network connectivity was validated.

The switch was prepared for subsequent VLAN configuration and network segmentation testing.

## 🛠️ Skills Demonstrated

- Managed switch installation
- Physical network cabling
- Switch port identification
- Web-based switch administration
- Administrative security configuration
- Ethernet link speed verification
- DHCP network connectivity
- Network troubleshooting and validation
- Infrastructure documentation
