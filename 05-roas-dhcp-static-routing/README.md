# Lab 05: Multi-Site Router-on-a-Stick, DHCP & Inter-Router Routing

![Topology](topology.png)

## Objective
Configure two separate sites connected via a router-to-router link (`R1` ↔ `R2`). Segment each site into two VLANs on Layer 2 switches (`SW1` and `SW2`), configure 802.1Q trunk links, implement Router-on-a-Stick subinterfaces with DHCP scopes on both routers, and verify full end-to-end reachability across all four VLANs.

## Network & VLAN Plan

### Site 1 (R1 & SW1)
| Host / Link | VLAN ID | Switch Port | Router Subinterface | Network Address | Default Gateway |
| :--- | :---: | :---: | :---: | :--- | :--- |
| PC1 | `110` | `Fa0/1` (Access) | `Gig0/0/0.110` | `<VLAN110_NET>` | `<VLAN110_GW>` |
| PC2 | `120` | `Fa0/2` (Access) | `Gig0/0/0.120` | `<VLAN120_NET>` | `<VLAN120_GW>` |
| Uplink (`SW1` ↔ `R1`) | `110, 120` | `Gig0/1` (Trunk) | `Gig0/0/0` | - | - |

### Site 2 (R2 & SW2)
| Host / Link | VLAN ID | Switch Port | Router Subinterface | Network Address | Default Gateway |
| :--- | :---: | :---: | :---: | :--- | :--- |
| PC3 | `130` | `Fa0/1` (Access) | `Gig0/0/0.130` | `<VLAN130_NET>` | `<VLAN130_GW>` |
| PC4 | `140` | `Fa0/2` (Access) | `Gig0/0/0.140` | `<VLAN140_NET>` | `<VLAN140_GW>` |
| Uplink (`SW2` ↔ `R2`) | `130, 140` | `Gig0/1` (Trunk) | `Gig0/0/0` | - | - |

### Inter-Router Link
| Link | R1 Interface | R2 Interface | Network Address |
| :--- | :---: | :---: | :--- |
| `R1` ↔ `R2` | `Gig0/0/1` | `Gig0/0/1` | `<R1_R2_NET>` |

## CLI Configuration

### Switch Configuration (`SW1` — Site 1)
```
enable
configure terminal

! 1. Create VLANs
vlan 110
exit
vlan 120
exit

! 2. Assign Access Ports
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 110
exit

interface FastEthernet0/2
 switchport mode access
 switchport access vlan 120
exit

! 3. Configure Trunk Uplink to R1
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 110,120
exit

end
write memory
```
*(Note: `SW2` uses the exact same flow with VLAN `130` on `Fa0/1` and VLAN `140` on `Fa0/2`.)*

### Router Configuration (`R1` — Site 1)
```
enable
configure terminal

! 1. Enable physical port & configure Router-on-a-Stick subinterfaces
interface GigabitEthernet0/0/0
 no shutdown
exit

interface GigabitEthernet0/0/0.110
 encapsulation dot1Q 110
 ip address <VLAN110_GW> <MASK>
exit

interface GigabitEthernet0/0/0.120
 encapsulation dot1Q 120
 ip address <VLAN120_GW> <MASK>
exit

! 2. Configure inter-router transit link to R2
interface GigabitEthernet0/0/1
 ip address <R1_TRANSIT_IP> <TRANSIT_MASK>
 no shutdown
exit

! 3. Configure DHCP exclusions and pools for VLAN 110 & 120
ip dhcp excluded-address <VLAN110_GW>
ip dhcp excluded-address <VLAN120_GW>

ip dhcp pool VLAN110_POOL
 network <VLAN110_NET> <MASK>
 default-router <VLAN110_GW>
exit

ip dhcp pool VLAN120_POOL
 network <VLAN120_NET> <MASK>
 default-router <VLAN120_GW>
exit

! 4. Add static routes to Site 2 VLANs (via R2)
ip route <VLAN130_NET> <MASK> <R2_TRANSIT_IP>
ip route <VLAN140_NET> <MASK> <R2_TRANSIT_IP>

end
write memory
```
*(Note: `R2` follows the exact same flow for VLAN `130` & `140`, with static routes pointing back to VLAN `110` & `120` via `<R1_TRANSIT_IP>`.)*

## Verification
- `show vlan brief` / `show interfaces trunk` — Verified VLAN and trunk configurations on `SW1` and `SW2`.
- `show ip dhcp binding` — Confirmed `PC1`, `PC2`, `PC3`, and `PC4` dynamically obtained IP addresses from their respective routers.
- `show ip route` — Verified static routes (`S`) between Site 1 and Site 2.
- Confirmed full cross-site and inter-VLAN connectivity via `ping` tests between all clients.
