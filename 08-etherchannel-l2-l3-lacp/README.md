# Lab 08: Layer 2 & Layer 3 EtherChannel (LACP)

![Topology](topology.png)

## Objective
Configure **Link Aggregation (EtherChannel)** using the industry-standard **LACP (IEEE 802.3ad)** protocol in two separate scenarios on Cisco 3650 Multilayer Switches:
1. **Layer 2 EtherChannel (Full Mesh):** Bundle redundant physical links between `SW1`, `SW2`, `SW3`, and `SW4` into logical `Port-channel` trunk interfaces to increase bandwidth and provide failover without Spanning Tree (STP) blocking individual links.
2. **Layer 3 EtherChannel (Routed):** Bundle two physical links (`Gig1/0/1 - 2`) between `SW5` and `SW6` into a routed `Port-channel` interface using `no switchport` and assign a `/30` point-to-point IP subnet (`10.252.250.0/30`).

## Topology & Port-Channel Plan

### 1. Layer 2 EtherChannel (Left — `SW1` to `SW4` Full Mesh)
| Link | Physical Interfaces | Protocol / Mode | Port-Channel | Switchport Mode |
| :--- | :---: | :---: | :---: | :---: |
| **SW1** ↔ **SW2** | `Gig1/0/1 - 4` | LACP (`active`) | `Po1` | Trunk (`802.1Q`) |
| **SW1** ↔ **SW3** | `Gig1/0/5 - 8` | LACP (`active`) | `Po2` | Trunk (`802.1Q`) |
| **SW1** ↔ **SW4** | `Gig1/0/9 - 12` | LACP (`active`) | `Po3` | Trunk (`802.1Q`) |
| **SW2** ↔ **SW3** | `Gig1/0/13 - 16` | LACP (`active`) | `Po4` | Trunk (`802.1Q`) |
| **SW2** ↔ **SW4** | `Gig1/0/17 - 20` | LACP (`active`) | `Po5` | Trunk (`802.1Q`) |
| **SW3** ↔ **SW4** | `Gig1/0/21 - 24` | LACP (`active`) | `Po6` | Trunk (`802.1Q`) |

### 2. Layer 3 EtherChannel (Right — `SW5` ↔ `SW6`)
| Switch | Physical Interfaces | Port-Channel | IP Address | Subnet Mask |
| :--- | :---: | :---: | :--- | :--- |
| **SW5** | `Gig1/0/1 - 2` | `Port-channel 1` | `10.252.250.1/30` | `255.255.255.252` |
| **SW6** | `Gig1/0/1 - 2` | `Port-channel 1` | `10.252.250.2/30` | `255.255.255.252` |

## CLI Configuration

### 1. Layer 2 EtherChannel (`SW1` Example)
```cisco
enable
configure terminal

! Bundle Gig1/0/1-4 (SW1 <-> SW2) into Port-channel 1 using LACP
interface range GigabitEthernet1/0/1 - 4
 channel-protocol lacp
 channel-group 1 mode active
exit

interface Port-channel 1
 switchport mode trunk
exit

! Bundle Gig1/0/5-8 (SW1 <-> SW3) into Port-channel 2 using LACP
interface range GigabitEthernet1/0/5 - 8
 channel-protocol lacp
 channel-group 2 mode active
exit

interface Port-channel 2
 switchport mode trunk
exit

! Bundle Gig1/0/9-12 (SW1 <-> SW4) into Port-channel 3 using LACP
interface range GigabitEthernet1/0/9 - 12
 channel-protocol lacp
 channel-group 3 mode active
exit

interface Port-channel 3
 switchport mode trunk
exit

end
write memory
```
*(Note: The same LACP `active` configuration is mirrored on the corresponding port ranges of `SW2`, `SW3`, and `SW4`.)*

### 2. Layer 3 EtherChannel (`SW5` & `SW6`)
```cisco
! --- SW5 ---
enable
configure terminal

ip routing

! Convert physical ports to Layer 3 and bundle with LACP
interface range GigabitEthernet1/0/1 - 2
 no switchport
 channel-protocol lacp
 channel-group 1 mode active
exit

! Assign IP address to the logical Layer 3 Port-channel interface
interface Port-channel 1
 no switchport
 ip address 10.252.250.1 255.255.255.252
 no shutdown
exit

end
write memory

! --- SW6 ---
enable
configure terminal

ip routing

interface range GigabitEthernet1/0/1 - 2
 no switchport
 channel-protocol lacp
 channel-group 1 mode active
exit

interface Port-channel 1
 no switchport
 ip address 10.252.250.2 255.255.255.252
 no shutdown
exit

end
write memory
```

## Verification
- `show etherchannel summary` — Verified all Layer 2 bundles show **`SU`** (Layer 2, in-use) and Layer 3 bundles show **`RU`** (Layer 3, in-use) with member ports marked **`(P)`** (bundled in port-channel).
- `show interfaces trunk` — Confirmed `Po` interfaces are actively trunking on `SW1`–`SW4`.
- `ping 10.252.250.2` (from `SW5`) — Verified Layer 3 connectivity across the routed EtherChannel link to `SW6`.