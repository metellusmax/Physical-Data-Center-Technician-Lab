# Phase 6: VLAN Configuration & Network Segmentation

**Project:** Physical Data Center Technician Lab  
**Switch:** NETGEAR GS308Ev4  
**Switch Name:** DCT-LAB-SW01  
**Status:** ✅ Completed

## 🎯 Objective

Configure and validate an isolated VLAN using a Layer 2 managed switch.

This exercise focuses on IEEE 802.1Q VLAN configuration, port membership, PVID assignments, static IP addressing, and network isolation testing.

---

## ⚙️ 1. Lab Environment

| Component | Configuration |
|---|---|
| Managed Switch | NETGEAR GS308Ev4 |
| Switch Management | 10.0.0.152 |
| Home Router | Xfinity XB8 |
| Ubuntu Server | Dell OptiPlex 7010 SFF |
| Windows Laptop | ASIX USB Gigabit Ethernet Adapter |
| VLAN Mode | Advanced 802.1Q |
| Test VLAN | VLAN 10 (SERVER-LAB) |

### Planned VLAN Segmentation

| Port | Device | VLAN |
|---|---|---|
| 1 | Xfinity XB8 | VLAN 1 |
| 2 | PlayStation | VLAN 1 |
| 3 | Ubuntu Server | VLAN 10 |
| 4 | Windows Laptop | VLAN 10 |
| 5–8 | Available | VLAN 1 |

**Why This Configuration Matters:**

VLANs allow a single physical switch to separate devices into different logical Layer 2 networks.

The goal was to isolate the Ubuntu Server and Windows laptop from the home network while allowing them to communicate with each other.

---

## 🔧 2. Advanced 802.1Q VLAN Configuration

Enabled Advanced 802.1Q VLAN mode through the GS308Ev4 management interface.

Created:

- **VLAN ID:** 10
- **VLAN Name:** SERVER-LAB

### VLAN Membership

| Port | VLAN 1 | VLAN 10 |
|---|---|---|
| 1 | Untagged | Excluded |
| 2 | Untagged | Excluded |
| 3 | Excluded | Untagged |
| 4 | Excluded | Untagged |
| 5–8 | Untagged | Excluded |

### Configuration Explanation

| Setting | Purpose |
|---|---|
| Untagged (U) | Sends traffic without an 802.1Q VLAN tag |
| Tagged (T) | Sends traffic with an 802.1Q VLAN tag |
| Excluded (E) | Prevents the port from participating in that VLAN |

**Why This Step Matters:**

VLAN membership determines which logical networks each switch port can participate in.

Ports 3 and 4 were configured as untagged members of VLAN 10 because the connected devices were not configured to generate VLAN tags.

### 📸 Evidence

<img width="427" height="671" alt="image png (1)" src="https://github.com/user-attachments/assets/2ceaa7ca-269f-45b8-ba19-5b5690afb509" />
<img width="432" height="617" alt="image png (2)" src="https://github.com/user-attachments/assets/6a05294c-cec8-4f86-b51e-39cb8c241048" />






## 🔌 3. PVID Configuration

Configured the Port VLAN Identifiers (PVIDs) to assign incoming untagged traffic to the appropriate VLAN.

### PVID Assignments

| Port | Device | PVID |
|---|---|---|
| 1 | Xfinity XB8 | 1 |
| 2 | PlayStation | 1 |
| 3 | Ubuntu Server | 10 |
| 4 | Windows Laptop | 10 |
| 5–8 | Available | 1 |

**Why This Step Matters:**

A PVID determines which VLAN receives incoming Ethernet frames that do not contain a VLAN tag.

Assigning PVID 10 to Ports 3 and 4 ensured that untagged traffic from the Ubuntu Server and Windows laptop was classified as VLAN 10 traffic.

Combined with VLAN membership settings, this established the intended Layer 2 segmentation.

### 📸  Evidence

<img width="480" height="552" alt="image png (3)" src="https://github.com/user-attachments/assets/a1523219-4dbc-4d56-ad00-373956b62132" />




## 🌐 4. Static IP Address Configuration

Assigned temporary static IPv4 addresses to the Ubuntu Server and Windows laptop.

### Lab Addressing

| Device | IP Address | Subnet |
|---|---|---|
| Ubuntu Server | 192.168.10.10 | /24 |
| Windows Laptop | 192.168.10.20 | /24 |

**Why Static IP Addresses Were Used:**

The Xfinity XB8 router remained connected to VLAN 1.

Because VLAN 10 was isolated from VLAN 1, the router's DHCP service was unavailable to devices in VLAN 10.

Static addresses allowed the Ubuntu Server and laptop to communicate within the same subnet without requiring a DHCP server or inter-VLAN routing.

### Ubuntu Server Configuration

Executed:

```bash
sudo ip addr add 192.168.10.10/24 dev eno1
```

Temporarily assigned the lab IP address to Ubuntu's Ethernet interface.

Verified using:

```bash
ip -br addr show eno1
```

### Windows Laptop Configuration

Assigned the following address to the USB Ethernet adapter:

```text
192.168.10.20/24
```

Configured Windows to allow the address to be selected automatically for outbound communication:

```powershell
Set-NetIPAddress -InterfaceAlias "Ethernet 5" -IPAddress 192.168.10.20 -SkipAsSource $false
```

**Why This Was Important:**

Windows initially had `SkipAsSource` enabled, which prevented normal source-address selection for the lab subnet.

Changing the setting allowed Windows to select the appropriate source address for communication with Ubuntu.

---

## 🧪 5. VLAN Connectivity & Isolation Testing

Performed connectivity tests to verify communication within VLAN 10 and isolation from VLAN 1.

### Test 1: Same-VLAN Connectivity

From Windows PowerShell:

```powershell
ping -S 192.168.10.20 192.168.10.10
```

The `-S` option specifies the source IP address.

**Result:** PASS

- Four packets transmitted
- Four packets received
- 0% packet loss

### Test 2: SSH Connectivity

From Windows PowerShell:

```powershell
ssh max@192.168.10.10
```

**Result:** PASS

Successfully established a remote SSH session with the Ubuntu Server through VLAN 10.

### Test 3: VLAN Isolation

From Ubuntu Server:

```bash
ping -c 4 -I 10.0.0.164 10.0.0.1
```

The `-I` option specifies the source address used for the connectivity test.

**Result:** No successful replies.

Inspected the neighbor table:

```bash
ip neigh show dev eno1
```

Observed:

```text
10.0.0.1 FAILED
```

This indicated that Ubuntu could not resolve the router's MAC address through its Ethernet interface.

Combined with the configured VLAN membership and PVID settings, the results supported successful Layer 2 isolation.

### Validation Summary

| Test | Result |
|---|---|
| VLAN 10 Creation | PASS |
| Port Membership | PASS |
| PVID Configuration | PASS |
| Laptop-to-Server Ping | PASS |
| SSH Connectivity | PASS |
| VLAN Isolation | PASS |

### 📸 Evidence

<img width="587" height="335" alt="image png (4)" src="https://github.com/user-attachments/assets/28c6bbdd-390d-4970-a92d-5cdd2667b54b" />


<img width="587" height="335" alt="image png (4)" src="https://github.com/user-attachments/assets/7200abc8-0194-4f14-bf20-ceafc0fbc90b" />



## 🔄 6. Restore Original Network Configuration

After validating VLAN 10, restored the original home-network configuration.

### Switch Restoration

- Restored Ports 3 and 4 to VLAN 1.
- Changed their PVIDs back to 1.
- Preserved the switch management configuration.

### Ubuntu Restoration

Removed the temporary lab IP address:

```bash
sudo ip addr del 192.168.10.10/24 dev eno1
```

This removed the manually assigned address while preserving Ubuntu's DHCP configuration.

### Windows Restoration

Restored DHCP on the USB Ethernet adapter:

```powershell
Set-NetIPInterface -InterfaceAlias "Ethernet 5" -AddressFamily IPv4 -Dhcp Enabled
```

Verified that Windows received a home-network address.

### Final Validation

- Ubuntu successfully received an IPv4 address through DHCP.
- Windows USB Ethernet connectivity was restored.
- Router and internet connectivity tests passed.
- SSH administration was restored through the home network.
- Ubuntu successfully rebooted with networking operational.

**Final State:** Normal home-network connectivity was restored. VLAN 10 remains saved on the switch but is not used as the PVID for Ports 3 and 4.

---

## 🏁 Outcome

Successfully configured and validated VLAN segmentation using the NETGEAR GS308Ev4 Layer 2 managed switch.

The exercise demonstrated communication between devices within the same VLAN and isolation between separate VLANs.

After completing the tests, the original network configuration was restored and verified.

## 🛠️ Skills Demonstrated

- IEEE 802.1Q VLAN configuration
- Managed switch administration
- VLAN membership and PVID configuration
- Static IPv4 addressing
- Network segmentation
- Same-VLAN connectivity testing
- SSH remote administration
- ARP and network isolation troubleshooting
- Network configuration restoration

