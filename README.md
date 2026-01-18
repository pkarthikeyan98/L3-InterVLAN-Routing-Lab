# Inter-VLAN Routing with Layer 3 Switch

## 🎯 Project Overview
This project demonstrates the implementation of a segmented Local Area Network (LAN) using a **Cisco 3650 Multilayer Switch**. The goal was to move beyond traditional Layer 2 switching by configuring Switch Virtual Interfaces (SVIs) to act as gateways, allowing communication between different subnets without an external router.

## 🛠️ Skills & Technologies
- **Networking:** VLAN Tagging (802.1Q), Inter-VLAN Routing, SVI Configuration, IPv4 Subnetting.
- **Hardware Simulation:** Cisco Catalyst 3650 (Multilayer Switch).
- **Tools:** Cisco Packet Tracer, Cisco IOS CLI.

## 🌐 Network Topology
*Insert your screenshot here!*

## 🔢 IP Addressing Scheme
| Department | VLAN ID | Subnet | Gateway |
| :--- | :--- | :--- | :--- |
| **Sales** | 10 | 192.168.10.0/24 | 192.168.10.1 |
| **Marketing** | 20 | 192.168.20.0/24 | 192.168.20.1 |

## 🚀 Configuration Highlights
The key to this project was enabling the routing logic on the multilayer switch:

1. **VLAN Creation:** Defined separate broadcast domains for Sales and Marketing.
2. **Access Port Assignment:** Assigned physical ports to their respective VLANs.
3. **SVI Configuration:** Created virtual interfaces to serve as the default gateways for each subnet.
4. **IP Routing:** Enabled the global `ip routing` command to activate the switch's Layer 3 capabilities.

## ✅ Proof of Connectivity
Communication was verified using ICMP (Ping) and Traceroute:
- **PC0 to PC2 (Cross-VLAN):** Success.
- **Traceroute Path:** Confirmed packets hitting the SVI Gateway (`192.168.10.1`) before reaching the destination subnet.

## 📝 Lessons Learned
- Observed that Multilayer switches do not route by default and require the `ip routing` command.
- Learned the importance of matching the PC's Default Gateway to the SVI's IP address for successful inter-subnet communication.
