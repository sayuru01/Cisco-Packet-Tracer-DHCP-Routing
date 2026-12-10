# Multi-Branch Network Design: Static Routing & DHCP (Cisco Packet Tracer)

This project demonstrates a multi-branch enterprise network connecting **Colombo** and **Kandy** regional offices using **Cisco Packet Tracer**. It implements WAN serial connectivity, inter-branch Static Routing, and automated IP address management via Router-based DHCP.

## 🌐 Network Topology
![Network Topology](topology.png)

## 📋 IP Addressing & DHCP Allocation Table

| Branch / Link | Device | Interface | IP Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Colombo LAN** | Colombo Router | Fa0/0 | `192.168.1.1` | `255.255.255.0` | N/A |
| **Colombo LAN** | Client PCs | NIC | DHCP (`192.168.1.100 - .254`) | `255.255.255.0` | `192.168.1.1` |
| **WAN Link** | Colombo Router | Se0/0/0 (DCE) | `10.10.10.1` | `255.255.255.252` | N/A |
| **WAN Link** | Kandy Router | Se0/0/0 (DTE) | `10.10.10.2` | `255.255.255.252` | N/A |
| **Kandy LAN** | Kandy Router | Fa0/0 | `192.168.2.1` | `255.255.255.0` | N/A |
| **Kandy LAN** | Client PCs | NIC | DHCP (`192.168.2.100 - .254`) | `255.255.255.0` | `192.168.2.1` |

## ⚙️ Key Configurations Implemented
* **WAN Point-to-Point Link:** Configured Serial interfaces (`10.10.10.0/30`) with `clock rate 64000` synchronization on the DCE interface.
* **Inter-Branch Static Routing:** Configured static `ip route` tables on both routers to enable cross-branch communication between `192.168.1.0/24` and `192.168.2.0/24`.
* **Router-Based DHCP Server:** Configured dedicated DHCP pools (`ip dhcp pool web`) with Default Gateway and DNS Server (`8.8.8.8`) parameters.
* **IP Address Management (IPAM):** Excluded the first 99 IP addresses (`192.168.1.1 - 192.168.1.99` and `192.168.2.1 - 192.168.2.99`) using `ip dhcp excluded-address` to reserve IPs for network infrastructure and static servers.

## 📂 Repository Contents
* `colombo-config.txt` - Running configuration (`show running-config`) for the Colombo Router.
* `kandy-config.txt` - Running configuration (`show running-config`) for the Kandy Router.
* `topology.png` - Network topology diagram.

## ✅ Verification
* Audited active router configurations using `show running-config` and `show ip route`.
* Verified dynamic IP leasing starting from `.100` on end-user PCs.
* Validated end-to-end inter-branch connectivity using `ping`.
