# Lab 05: Multi-Site Router-on-a-Stick, DHCP & Inter-Router Routing

![Topology](topology.png)

## Objective
Configure two separate sites connected via a router-to-router link (`R1` ↔ `R2`). Segment each site into two VLANs on Layer 2 switches (`SW1` and `SW2`), configure 802.1Q trunk links, implement Router-on-a-Stick subinterfaces with DHCP scopes on both routers, and verify full end-to-end reachability across all four VLANs.

## Network & VLAN Plan

### Site 1 (R1 & SW1)
| Host | VLAN ID | Switch Port | Router Subinterface | Network Address | Default Gateway |
| :--- | :---: | :---: | :---: | :--- | :--- |
| PC1 | `110` | `Fa0/1` (Access) | `Gig0/0/0.110` | `<VLAN110_NET>` | `<VLAN110_GW>` |
| PC2 | `120` | `Fa0/2` (Access) | `Gig0/0/0.120` | `<VLAN120_NET>` | `<VLAN120_GW>` |
| Uplink (`SW1` ↔ `R1`) | `110, 120` | `Gig0/1` (Trunk) | `Gig0/0/0` | - | - |

### Site 2 (R2 & SW2)
| Host | VLAN ID | Switch Port | Router Subinterface | Network Address | Default Gateway |
| :--- | :---: | :---: | :---: | :--- | :--- |
| PC3 | `130` | `Fa0/1` (Access) | `Gig0/0/0.130` | `<VLAN130_NET>` | `<VLAN130_GW>` |
| PC4 | `140` | `Fa0/2` (Access) | `Gig0/0/0.140` | `<VLAN140_NET>` | `<VLAN140_GW>` |
| Uplink (`SW2` ↔ `R2`) | `130, 140` | `Gig0/1` (Trunk) | `Gig0/0/0` | - | - |

### Inter-Router Link
| Link | R1 Interface | R2 Interface | Network Address |
| :--- | :---: | :---: | :--- |
| `R1` ↔ `R2` | `Gig0/0/1` | `Gig0/0/1` | `<R1_R2_NET>` |

## Configuration Summary
- **Switches (`SW1` & `SW2`):**
  - Created VLANs `110` and `120` on `SW1`, and VLANs `130` and `140` on `SW2`.
  - Assigned host ports (`Fa0/1`, `Fa0/2`) to their respective VLANs in `access` mode and configured `Gig0/1` uplinks in `trunk` mode.
- **Routers (`R1` & `R2`):**
  - Configured Router-on-a-Stick subinterfaces (`Gig0/0/0.110`, `Gig0/0/0.120` on `R1`; `Gig0/0/0.130`, `Gig0/0/0.140` on `R2`) with `encapsulation dot1Q`.
  - Created `ip dhcp pool` scopes and `ip dhcp excluded-address` entries on both routers for all four VLANs.
  - Configured the `Gig0/0/1` transit link and routing between `R1` and `R2` so all remote VLANs can communicate.

## Verification
- Verified VLAN and trunk configurations on `SW1` and `SW2` via `show vlan brief` and `show interfaces trunk`.
- Confirmed `PC1`, `PC2`, `PC3`, and `PC4` dynamically received IP addresses from their respective router DHCP pools.
- Verified full cross-site and inter-VLAN connectivity by running successful `ping` tests between all clients.
