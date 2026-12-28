# Phase 2: Departmental Network Segmentation

## 1. Background Story
The law firm has grown. Harvey now wants the attorneys' computers separated from the receptionist and paralegal devices. Sensitive legal documents on the attorneys' machines must not be reachable by reception or paralegal staff — and vice versa. The printer should remain reachable by everyone, since all staff need to print.

## 2. Requirements
* **VLAN configuration:** Separate attorneys' devices from reception/paralegal devices at Layer 2. 
* **Printer Isolation:** Keep the printer on its own VLAN (reachable to all in a later phase).
* **Trunking:** Configured layer 2's router facing interface to allow trunking.

## 3. Network Topology
![Phase 1 Topology](./vlan-config.png)

## 4. VLAN & Port Assignment table

| VLAN ID | Name | Switch Ports | Devices |
| :--- | :--- | :--- | :--- |
| 10 | Attorneys | Fa0/1, Fa0/2 | Attorney 1, Attorney 2 |
| 20 | Reception_Paralegal | Fa0/3, Fa0/4 | Paralegal, Receptionist |
| 30 | Printer | Fa0/5 | InkJet Printer |
| — | (trunk) | Gig0/1 | R2 (router) |

## 5. Configuration Summary

```text
! VLAN creation
vlan 10 / name Attorneys
vlan 20 / name Reception_Paralegal
vlan 30 / name Printer

! Access ports
interface range fa0/1 - 2
 switchport mode access
 switchport access vlan 10

interface range fa0/3 - 4
 switchport mode access
 switchport access vlan 20

interface fa0/5
 switchport mode access
 switchport access vlan 30

! Trunk to router
interface gig0/1
 switchport mode trunk