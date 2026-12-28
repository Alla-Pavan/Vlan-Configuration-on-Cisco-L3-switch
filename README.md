# Vlan-Configuration-on-Cisco-L3-switch


# Cisco Catalyst 3850 VLAN, Trunking & Inter-VLAN Troubleshooting Lab

Lab notes and verification records for configuring access ports, trunk ports, VLANs (100, 200, 300), SVIs, and cable-disconnect troubleshooting on Cisco IOS/IOS-XE devices.

## Topology & Verified State

| Item | Intended / Stated in Prompt | Observed in Lab Captures | Notes |
| :--- | :--- | :--- | :--- |
| VLAN 100 SVI (`R1`) | `192.168.11.10` | `192.168.11.1` (`up/up`), access port `Gi1/0/1` | Verify gateway IP against lab sheet |
| VLAN 200 SVI (`R1`) | `192.168.20.1` | `192.168.20.100` (`up/up`), access port `Gi1/0/7` | Verify gateway IP against lab sheet |
| VLAN 300 SVI (`R1`) | `192.168.30.10` | Unassigned (`up/down`, no ports) | Protocol stays down until an active VLAN 300 port/trunk is up |
| Routing (`R1`) | Local SVIs | Static routes to `192.168.30.0/24` and `192.168.100.0/24` via `192.168.20.2` | Explains reachability to `192.168.30.10` without local SVI |
| Switch `R3` ports | 3850-class CLI | `Gi5/0/13` moved to `Gi5/0/45` (VLAN 100); `Gi5/0/29` set to `trunk` | Confirm allowed VLAN list and native VLAN |

## Key Commands Used

### Switchport & VLAN Moves (`R3`)
```ios
configure terminal
interface Gi5/0/13
 no switchport access vlan 100
 exit
interface Gi5/0/45
 switchport mode access
 switchport access vlan 100
 exit
interface Gi5/0/29
 switchport mode trunk
 exit
do show vlan brief

Verification (R1 & Laptop)

do show ip interface brief
do show ip route
do show vlan brief

DO'S
ping 192.168.11.5
ping 192.168.20.1
ping 192.168.30.10
arp -a
