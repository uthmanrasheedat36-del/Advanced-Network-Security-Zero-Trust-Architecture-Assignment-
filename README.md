# Advanced-Network-Security-Zero-Trust-Architecture-Assignment-

# Implement Zero Trust principles in a local network, such as segmenting the network and enforcing strict access controls.


# Zero Trust Architecture Implementation in Local Network

## Overview

This project demonstrates the implementation of Zero Trust principles in a local network environment. The focus is on network segmentation using VLANs and enforcing strict access controls to limit lateral movement and enhance security.

---

## Network Segmentation Strategy

The local network is segmented into three VLANs to isolate different departments and control access:

| VLAN ID | Department | Subnet         | Purpose                      |
|---------|------------|----------------|------------------------------|
| 10      | HR         | 10.0.10.0/24   | Isolate HR devices and users |
| 20      | Finance    | 10.0.20.0/24   | Isolate Finance department   |
| 30      | IT         | 10.0.30.0/24   | IT infrastructure and servers|

Each VLAN restricts broadcast domains and limits unnecessary communication between departments.

---

## Switch Configuration

The following Cisco CLI commands create VLANs and assign switch ports accordingly:

```bash
! Create VLANs
vlan 10
 name HR
!
vlan 20
 name Finance
!
vlan 30
 name IT
!

! Assign ports to VLANs
interface GigabitEthernet0/1
 switchport mode access
 switchport access vlan 10
!
interface GigabitEthernet0/2
 switchport mode access
 switchport access vlan 20
!
interface GigabitEthernet0/3
 switchport mode access
 switchport access vlan 30
!

! Configure trunk port for inter-switch link
interface GigabitEthernet0/24
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
!
Access Control Policies
To enforce strict access controls, the following ACL restricts traffic between VLANs:

ip access-list extended VLAN_RESTRICTIONS
 remark Allow HR to access IT servers only
 permit ip 10.0.10.0 0.0.0.255 10.0.30.0 0.0.0.255
 remark Deny Finance access to HR
 deny ip 10.0.20.0 0.0.0.255 10.0.10.0 0.0.0.255
 remark Allow all other traffic
 permit ip any any
!

interface Vlan10
 ip access-group VLAN_RESTRICTIONS 
