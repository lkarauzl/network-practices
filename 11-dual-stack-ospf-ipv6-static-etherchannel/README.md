# Lab 11: Dual-Stack Network Design (L2/L3 EtherChannel, OSPFv2, IPv6 Static Routing, DHCPv4 & SLAAC EUI-64)

![Topology](./topology.png)

## Objective

Design and implement a Dual-Stack (IPv4 & IPv6) multilayer switched network in Cisco Packet Tracer with separated control planes for IPv4 and IPv6 traffic:

* **L3 EtherChannel & OSPFv2 (Area 0):** Configure Layer 3 EtherChannels among core multilayer switches (`MLS-1`, `MLS-2`, `MLS-3`) and establish OSPFv2 adjacencies to route all IPv4 traffic.
* **L2 EtherChannel:** Configure Layer 2 EtherChannels (Trunks) between core switches (`MLS-1`, `MLS-2`, `MLS-3`) and distribution/access switches (`MLS-11`, `MLS-22`, `MLS-33`).
* **Split Gateway Architecture (Dual-Stack):**
  * **IPv4 Gateways & DHCPv4:** Hosted on the core switches (`MLS-1`, `MLS-2`, `MLS-3`) via SVIs and local DHCP pools.
  * **IPv6 Gateways & SLAAC (EUI-64):** Hosted on the edge multilayer switches (`MLS-11`, `MLS-22`, `MLS-33`) so clients auto-configure global unicast IPv6 addresses using EUI-64.
* **IPv6 Static Routing:** Route IPv6 traffic across dedicated routed links connecting `MLS-11`, `MLS-33`, and `MLS-22` using IPv6 static routes.

---

## IP Addressing Table

### 1. Core L3 EtherChannels (IPv4 — OSPF Area 0)

| Link | Physical Ports | Port-Channel | Subnet | IP Addresses |
| :--- | :--- | :---: | :--- | :--- |
| **MLS-1** ↔ **MLS-2** | `Gig1/0/1–2` ↔ `Gig1/0/1–2` | `Po1` | `100.0.0.0/30` | `MLS-1`: `.1` / `MLS-2`: `.2` |
| **MLS-1** ↔ **MLS-3** | `Gig1/0/3–4` ↔ `Gig1/0/3–4` | `Po2` | `100.0.0.4/30` | `MLS-1`: `.5` / `MLS-3`: `.6` |
| **MLS-2** ↔ **MLS-3** | `Gig1/0/5–6` ↔ `Gig1/0/5–6` | `Po3` | `10.0.0.8/30` | `MLS-2`: `.9` / `MLS-3`: `.10` |

### 2. Edge IPv6 Transit Links (IPv6 Static Routing)

| Link | Physical Ports | IPv6 Subnet | IPv6 Addresses |
| :--- | :--- | :--- | :--- |
| **MLS-11** ↔ **MLS-33** | `Gig1/0/10` ↔ `Gig1/0/10` | `2001:db8:0:100::/64` | `MLS-11`: `::1` / `MLS-33`: `::2` |
| **MLS-22** ↔ **MLS-33** | `Gig1/0/11` ↔ `Gig1/0/11` | `2001:db8:0:101::/64` | `MLS-22`: `::1` / `MLS-33`: `::2` |

### 3. Client VLANs, Dual-Stack Gateways & Host Assignment

| Region | VLAN | Client | IPv4 Subnet (Gateway on Core) | IPv6 Prefix (Gateway on Edge) |
| :--- | :---: | :--- | :--- | :--- |
| **MLS-1 / MLS-11** | 101 | PC0 (`Gig1/0/1`) | `192.168.101.0/24` (`.1` on `MLS-1`) | `2001:db8:0:101::/64` (`::1` on `MLS-11`) |
| **MLS-1 / MLS-11** | 102 | PC1 (`Gig1/0/2`) | `192.168.102.0/24` (`.1` on `MLS-1`) | `2001:db8:0:102::/64` (`::1` on `MLS-11`) |
| **MLS-2 / MLS-22** | 201 | PC4 (`Gig1/0/1`) | `192.168.201.0/24` (`.1` on `MLS-2`) | `2001:db8:0:201::/64` (`::1` on `MLS-22`) |
| **MLS-2 / MLS-22** | 202 | PC5 (`Gig1/0/2`) | `192.168.202.0/24` (`.1` on `MLS-2`) | `2001:db8:0:202::/64` (`::1` on `MLS-22`) |
| **MLS-3 / MLS-33** | 301 | PC2 (`Gig1/0/3`) | `10.3.1.0/24` (`.1` on `MLS-3`) | `2001:db8:0:301::/64` (`::1` on `MLS-33`) |
| **MLS-3 / MLS-33** | 302 | PC3 (`Gig1/0/4`) | `10.3.2.0/24` (`.1` on `MLS-3`) | `2001:db8:0:302::/64` (`::1` on `MLS-33`) |

---

## CLI Configuration

### Core Switch Template (`MLS-1` — Mirrored on `MLS-2` & `MLS-3`)

```cisco
enable
configure terminal
ip routing

! 1. Create client VLANs and IPv4 SVI gateways
vlan 101,102
exit

interface vlan 101
 ip address 192.168.101.1 255.255.255.0
 no shutdown
exit

interface vlan 102
 ip address 192.168.102.1 255.255.255.0
 no shutdown
exit

! 2. Configure DHCPv4 pools for local VLANs
ip dhcp excluded-address 192.168.101.1 192.168.101.10
ip dhcp excluded-address 192.168.102.1 192.168.102.10

ip dhcp pool VLAN101
 network 192.168.101.0 255.255.255.0
 default-router 192.168.101.1
exit

ip dhcp pool VLAN102
 network 192.168.102.0 255.255.255.0
 default-router 192.168.102.1
exit

! 3. L3 EtherChannels toward MLS-2 (Po1) and MLS-3 (Po2)
interface range GigabitEthernet1/0/1 - 2
 no switchport
 channel-group 1 mode active
 no shutdown
exit

interface Port-channel1
 no switchport
 ip address 100.0.0.1 255.255.255.252
exit

interface range GigabitEthernet1/0/3 - 4
 no switchport
 channel-group 2 mode active
 no shutdown
exit

interface Port-channel2
 no switchport
 ip address 100.0.0.5 255.255.255.252
exit

! 4. L2 EtherChannel (Trunk) toward MLS-11
interface range GigabitEthernet1/0/5 - 6
 switchport trunk encapsulation dot1q
 switchport mode trunk
 channel-group 11 mode active
exit

! 5. OSPFv2 Area 0 for IPv4 routing
router ospf 1
 router-id 1.1.1.1
 network 100.0.0.0 0.0.0.3 area 0
 network 100.0.0.4 0.0.0.3 area 0
 network 192.168.101.0 0.0.0.255 area 0
 network 192.168.102.0 0.0.0.255 area 0
 passive-interface Vlan101
 passive-interface Vlan102
exit

end
write memory
```

### Edge Switch Template (`MLS-11` — Mirrored on `MLS-22` & `MLS-33`)

```cisco
enable
configure terminal
! Enable IPv6 unicast routing
ipv6 unicast-routing

! 1. Create VLANs and assign client access ports
vlan 101,102
exit

interface GigabitEthernet1/0/1
 switchport mode access
 switchport access vlan 101
exit

interface GigabitEthernet1/0/2
 switchport mode access
 switchport access vlan 102
exit

! 2. L2 EtherChannel (Trunk) toward MLS-1
interface range GigabitEthernet1/0/5 - 6
 switchport trunk encapsulation dot1q
 switchport mode trunk
 channel-group 11 mode active
exit

! 3. IPv6 SVI Gateways (SLAAC / EUI-64 prefix advertisement)
interface vlan 101
 ipv6 address 2001:db8:0:101::1/64
 no shutdown
exit

interface vlan 102
 ipv6 address 2001:db8:0:102::1/64
 no shutdown
exit

! 4. Routed IPv6 Transit Link toward MLS-33
interface GigabitEthernet1/0/10
 no switchport
 ipv6 address 2001:db8:0:100::1/64
 no shutdown
exit

! 5. IPv6 Static Routes toward remote subnets (via MLS-33)
ipv6 route 2001:db8:0:301::/64 2001:db8:0:100::2
ipv6 route 2001:db8:0:302::/64 2001:db8:0:100::2
ipv6 route 2001:db8:0:201::/64 2001:db8:0:100::2
ipv6 route 2001:db8:0:202::/64 2001:db8:0:100::2
ipv6 route 2001:db8:0:101::/64 2001:db8:0:100::2

end
write memory
```

---

## Verification

* **EtherChannel Status:** `show etherchannel summary` confirmed `RU` (Layer 3, in use) for core L3 bundles (`Po1`–`Po3`) and `SU` (Layer 2, in use) for edge L2 bundles.
* **IPv4 OSPF & DHCPv4:** `show ip ospf neighbor` verified `FULL` adjacencies across `MLS-1`, `MLS-2`, and `MLS-3`; all PCs obtained IPv4 addresses via DHCPv4 and passed end-to-end IPv4 `ping` tests.
* **IPv6 SLAAC & Static Routing:** `show ipv6 route static` confirmed all remote `/64` prefixes on `MLS-11`, `MLS-22`, and `MLS-33`; all PCs auto-configured global unicast IPv6 addresses via **EUI-64** and passed end-to-end IPv6 `ping` tests.