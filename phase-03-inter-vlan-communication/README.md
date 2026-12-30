# Phase 2: Departmental Network Segmentation

## 1. Background Story
The departments are now separated, but complete isolation is too strict. Reception needs to send documents to the attorneys' shared resources, and everyone needs to reach the printer. The firm needs controlled communication between VLANs.

## 2. Requirements
* **Inter-VLAN configuration:** Enable routing between VLAN 10, VLAN 20 and VLAN 30.. 
* **VLAN Subnetting:** Assign each VLAN its own gateway.
* **DHCP:** Provide DHCP per VLAN.
* **Static addressing:** Keep the printer on static addressing (VLAN 30)..

## 3. Network Topology
![Phase 1 Topology](./Inter-VLAN-routing.png)

## 4. VLAN & Port Assignment table

| VLAN | Subnet | Gateway (R2 subinterface) |
| :--- | :--- | :--- |
| 10 — Attorneys | 192.168.10.0/24 | Gig0/0/0.10 — 192.168.10.1 |
| 20 — Reception_Paralegal | 192.168.20.0/24 | Gig0/0/0.20 — 192.168.20.1 |
| 30 — Printer | 192.168.30.0/24 | Gig0/0/0.30 — 192.168.30.1 |

## 5. Configuration Summary
```text
! Remove IP from physical interface
interface gig0/0/0
 no ip address

! Router-on-a-stick subinterfaces
interface gig0/0/0.10
 encapsulation dot1q 10
 ip address 192.168.10.1 255.255.255.0

interface gig0/0/0.20
 encapsulation dot1q 20
 ip address 192.168.20.1 255.255.255.0

interface gig0/0/0.30
 encapsulation dot1q 30
 ip address 192.168.30.1 255.255.255.0

! DHCP for VLAN 20
ip dhcp pool VLAN20
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
 dns-server 8.8.8.8
ip dhcp excluded-address 192.168.20.1