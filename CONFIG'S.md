# Cisco Packet Tracer - Enterprise Network Configurations

This document contains the step-by-step CLI commands and configurations executed for the **Enterprise Network Infrastructure Simulation** project, organized sequentially from core network setup to security implementation.

---

## 1. Core & Access Switch VLAN Setup (VLAN 10 & VLAN 20)

Configured Virtual Local Area Networks on the switches to logically segment the IT and HR departments.

### Access Switch 0 (IT Department)

```text
Switch> enable
Switch# configure terminal
Switch(config)# hostname Access-Switch0
Access-Switch0(config)# vlan 10
Access-Switch0(config-vlan)# name IT-Department
Access-Switch0(config-vlan)# exit
Access-Switch0(config)# interface range fastEthernet 0/1 - 2
Access-Switch0(config-if-range)# switchport mode access
Access-Switch0(config-if-range)# switchport access vlan 10
Access-Switch0(config-if-range)# exit
```

### Access Switch 1 (HR Department)

```text
Switch> enable
Switch# configure terminal
Switch(config)# hostname Access-Switch1
Access-Switch1(config)# vlan 20
Access-Switch1(config-vlan)# name HR-Department
Access-Switch1(config-vlan)# exit
Access-Switch1(config)# interface range fastEthernet 0/1 - 2
Access-Switch1(config-if-range)# switchport mode access
Access-Switch1(config-if-range)# switchport access vlan 20
Access-Switch1(config-if-range)# exit
```

---

## 2. Trunking Configuration (802.1Q)

Configured trunk links on the connecting ports between Access Switches and the Multilayer Core Switch to allow multiple VLAN traffic.

### On Access Switch 0 & Switch 1 (Uplink Ports)

```text
Switch(config)# interface gigabitEthernet 0/1
Switch(config-if)# switchport mode trunk
Switch(config-if)# exit
```

### On Catalyst 3560 Core Switch (Downlink Ports)

```text
Switch> enable
Switch# configure terminal
Switch(config)# hostname Core-Switch
Core-Switch(config)# interface range gigabitEthernet 0/1 - 2
Core-Switch(config-if-range)# switchport trunk encapsulation dot1q
Core-Switch(config-if-range)# switchport mode trunk
Core-Switch(config-if-range)# exit
```

---

## 3. Inter-VLAN Routing (SVI on Core Switch)

Enabled routing between VLAN 10 and VLAN 20 using Switched Virtual Interfaces on the Multilayer Switch.

```text
Core-Switch(config)# ip routing
Core-Switch(config)# interface vlan 10
Core-Switch(config-if)# ip address 192.168.10.1 255.255.255.0
Core-Switch(config-if)# no shutdown
Core-Switch(config-if)# exit
Core-Switch(config)# interface vlan 20
Core-Switch(config-if)# ip address 192.168.20.1 255.255.255.0
Core-Switch(config-if)# no shutdown
Core-Switch(config-if)# exit
```

---

## 4. Dynamic Routing with OSPF (Open Shortest Path First)

Configured Single-Area OSPF (Area 0) to establish dynamic routing between the Core Switch and the Edge Router.

### Core Switch OSPF Configuration

```text
Core-Switch(config)# router ospf 1
Core-Switch(config-router)# network 192.168.10.0 0.0.0.255 area 0
Core-Switch(config-router)# network 192.168.20.0 0.0.0.255 area 0
Core-Switch(config-router)# network 10.0.0.0 0.0.0.3 area 0
Core-Switch(config-router)# exit
```

### ISR 4331 Edge Router OSPF Configuration

```text
Router> enable
Router# configure terminal
Router(config)# hostname Edge-Router
Edge-Router(config)# interface gigabitEthernet 0/0/1
Edge-Router(config-if)# ip address 10.0.0.1 255.255.255.252
Edge-Router(config-if)# no shutdown
Edge-Router(config-if)# exit
Edge-Router(config)# router ospf 1
Edge-Router(config-router)# network 10.0.0.0 0.0.0.3 area 0
Edge-Router(config-router)# exit
```

---

## 5. Security Implementation via Access Control Lists (ACLs)

Configured an Extended ACL to block the HR department (VLAN 20) from accessing the IT department (VLAN 10) while keeping general connectivity operational.

```text
Edge-Router(config)# access-list 100 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
Edge-Router(config)# access-list 100 permit ip any any
Edge-Router(config)# interface gigabitEthernet 0/0/0
Edge-Router(config-if)# ip access-group 100 in
Edge-Router(config-if)# exit
```
