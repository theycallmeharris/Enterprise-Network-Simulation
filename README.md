![Network Topology Diagram](topology-diagram.png)

# Enterprise Network Infrastructure Simulation 🌐

A comprehensive enterprise-grade network topology designed, configured, and simulated from scratch using **Cisco Packet Tracer**. This project demonstrates core networking principles including hierarchical network design, Inter-VLAN routing, dynamic routing protocols, and enterprise perimeter security.

---

## 🛠️ Technologies & Tools Used
* **Network Simulator:** Cisco Packet Tracer
* **Routing & Switching Protocols:** OSPF (Open Shortest Path First), 802.1Q Trunking, Inter-VLAN Routing (SVI)
* **Security & Access Control:** Standard/Extended Access Control Lists (ACLs)
* **Hardware Simulated:** Cisco ISR 4331 Router, Catalyst 3560 Multilayer Switch, Catalyst 2960 Access Switches

---

## 📐 Network Architecture & Topology
The network follows an industry-standard **3-Tier Hierarchical Design Model** (Core, Distribution/Access Layer, and Edge/Router Layer) to ensure scalability, manageability, and high performance.

---

             [ ISP / External Network ]
                         |
               [ ISR 4331 Edge Router ]
                         | (OSPF Routing)
             [ Catalyst 3560 Core Switch ]
                    /               \
          (Trunk)  /                 \  (Trunk)
      [ Switch 1 ]                   [ Switch 0 ]
           |                              |
     [ HR Laptop ]                 [ IT-Admin PC ]
     (VLAN 20: 192.168.20.x)       (VLAN 10: 192.168.10.x)

---
## ⚙️ Key Configuration Steps & Implementation

### 1. VLAN Creation & Port Assignment
Separated departments logically to isolate broadcast domains and enhance internal security.
* **VLAN 10 (IT Department):** Configured on Access Switch 0.
* **VLAN 20 (HR Department):** Configured on Access Switch 1.
* **Trunking:** Configured 802.1Q trunk links between the Access Switches and the Multilayer Switch.

### 2. Inter-VLAN Routing (SVI)
Enabled routing between different virtual local area networks using Switched Virtual Interfaces (SVIs) on the Catalyst 3560 Multilayer Switch, allowing seamless inter-departmental communication where permitted.

### 3. Dynamic Routing with OSPF
* Configured **Single-Area OSPF (Area 0)** across the Core Switch and the ISR 4331 Edge Router.
* Enabled automated route propagation so that internal subnets can dynamically communicate with external simulated networks without manual static routes.

### 4. Network Security via Access Control Lists (ACLs)
* Implemented security policies at the distribution boundary.
* Deployed **Access Control Lists (ACLs)** to explicitly restrict unauthorized traffic from the HR subnet (VLAN 20) to the sensitive IT infrastructure (VLAN 10), while maintaining safe internet access paths.

---

## 📂 Project Files Included
* `Enterprise-Network-Simulation.pkt` – The complete Cisco Packet Tracer simulation file.
* `topology-diagram.png` – High-resolution visual schema of the network layout.

---

## 🚀 How to Run This Project
1. Download and install [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer).
2. Clone this repository or download the `.pkt` file directly.
3. Open the file in Packet Tracer to inspect the live CLI configurations, run `show` commands (`show ip route`, `show running-config`, etc.), and test connectivity using `ping` or simulation mode.
     
