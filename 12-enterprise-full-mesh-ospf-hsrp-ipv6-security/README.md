# Lab 12: Full-Mesh Enterprise Campus Network (Multi-Area OSPF, HSRP, STP, LACP EtherChannel, Voice VLAN, Port-Security, Central DHCP Relay, IPv6 & VTY ACLs)

![Topology](./topology.png)

## Objective

Design and implement a full-mesh, multi-site enterprise campus network in Cisco Packet Tracer combining CCNA/CCNP routing, switching, high-availability, dual-stack, and access-control technologies across 6 regions (43 devices, 59 links):

* **Full-Mesh Core (`R1`–`R6`) & OSPF Area 0:** Interconnect 6 backbone routers via 15 `/30` full-mesh links (`100.0.1.0/30`–`100.0.1.56/30`), run `router ospf 1` in `Area 0` with passive edge interfaces, and redistribute regional static routes (`redistribute static subnets`).
* **Site 1 (`R7` / `MLS-1`) — Inter-VLAN Routing & Voice VLAN:** Host Layer 3 SVI gateways for `VLAN 101–103` (PCs) and `VLAN 104` (IP Phones with `switchport voice vlan 104`), static routing over `100.0.0.0/30` and `100.0.0.4/30`, and DHCP relay.
* **Site 2 (`R8` / `MLS-2`) — Centralized DHCP & Web Server Farm:** Use dedicated routed ports on `R8` for `VLAN 201` (static DHCP Server `192.168.201.10`) and `VLAN 202` (DHCP-assigned Web Server via `ip helper-address`), serving all 17 `/24` DHCP scopes across the topology.
* **Site 3 (`R9` / `MLS-3`) — Router-on-a-Stick & Port-Security:** Terminate `VLAN 301–303` on `R9` 802.1Q subinterfaces with DHCP relay; enforce sticky MAC port-security (`max 1`, `violation shutdown`) on `MLS-3` access ports (`Gi1/0/11–13`).
* **Sites 4 & 5 (`R10` / `R11` / `L2-SW1` / `L2-SW2`) — Dual-Stack ROAS, IPv6 SLAAC (EUI-64) & Static Routing:** Combine IPv4 DHCP relay with IPv6 `/64` SLAAC subinterfaces (`VLAN 401–402` on `R10`, `VLAN 501–502` on `R11`) and route IPv6 traffic between the two sites statically across `2001:db8:0:3::/64`.
* **Site 6 (`R12` / `MLS-4` / `MLS-5` / `L2-SW3` / `L2-SW4`) — High-Availability Campus (LACP, STP Root, HSRP & OSPF Area 1):** Configure L2 LACP EtherChannels (`Po1`) between `MLS-4`↔`MLS-5` (4×1 Gbps) and `L2-SW3`↔`L2-SW4` (2×100 Mbps), STP Root (`MLS-4`, priority `24576`) and Secondary Root (`MLS-5`, priority `28672`), HSRP Active/Standby (`standby 61/62/71/72`, VIP `.1`, `MLS-4` `.4` priority `110`, `MLS-5` `.5`), and `OSPF 1 Area 1` over `100.0.2.0/30` and `100.0.2.4/30` with `default-information originate` on `R12`.
* **Management Access Control:** Assign `.2/24` management SVIs and default gateways to all unaddressed switches (`MLS-2`, `MLS-3`, `L2-SW1`–`L2-SW4`) and enforce location-scoped Standard ACL `10` (`access-class 10 in`) on all VTY lines across all 21 Cisco devices so remote login is permitted only from each device's own location subnets.

---

## IP Addressing Table

### 1. Core Full-Mesh Links (`R1`–`R6` — OSPF Area 0, `100.0.1.0/26`)

| Link | Ports | Subnet (`/30`) | IP Addresses |
| :--- | :--- | :--- | :--- |
| **R1** ↔ **R2** | `Gi0/0` ↔ `Gi0/0` | `100.0.1.0/30` | `R1`: `.1` / `R2`: `.2` |
| **R1** ↔ **R3** | `Gi1/0` ↔ `Gi1/0` | `100.0.1.4/30` | `R1`: `.5` / `R3`: `.6` |
| **R1** ↔ **R4** | `Gi2/0` ↔ `Gi2/0` | `100.0.1.8/30` | `R1`: `.9` / `R4`: `.10` |
| **R1** ↔ **R5** | `Gi3/0` ↔ `Gi3/0` | `100.0.1.12/30` | `R1`: `.13` / `R5`: `.14` |
| **R1** ↔ **R6** | `Gi4/0` ↔ `Gi4/0` | `100.0.1.16/30` | `R1`: `.17` / `R6`: `.18` |
| **R2** ↔ **R3** | `Gi2/0` ↔ `Gi2/0` | `100.0.1.20/30` | `R2`: `.21` / `R3`: `.22` |
| **R2** ↔ **R4** | `Gi1/0` ↔ `Gi1/0` | `100.0.1.24/30` | `R2`: `.25` / `R4`: `.26` |
| **R2** ↔ **R5** | `Gi4/0` ↔ `Gi4/0` | `100.0.1.28/30` | `R2`: `.29` / `R5`: `.30` |
| **R2** ↔ **R6** | `Gi3/0` ↔ `Gi3/0` | `100.0.1.32/30` | `R2`: `.33` / `R6`: `.34` |
| **R3** ↔ **R4** | `Gi0/0` ↔ `Gi0/0` | `100.0.1.36/30` | `R3`: `.37` / `R4`: `.38` |
| **R3** ↔ **R5** | `Gi5/0` ↔ `Gi5/0` | `100.0.1.40/30` | `R3`: `.41` / `R5`: `.42` |
| **R3** ↔ **R6** | `Gi6/0` ↔ `Gi6/0` | `100.0.1.44/30` | `R3`: `.45` / `R6`: `.46` |
| **R4** ↔ **R5** | `Gi6/0` ↔ `Gi6/0` | `100.0.1.48/30` | `R4`: `.49` / `R5`: `.50` |
| **R4** ↔ **R6** | `Gi5/0` ↔ `Gi5/0` | `100.0.1.52/30` | `R4`: `.53` / `R6`: `.54` |
| **R5** ↔ **R6** | `Gi0/0` ↔ `Gi0/0` | `100.0.1.56/30` | `R5`: `.57` / `R6`: `.58` |

*(OSPF Router IDs: `R1`=`1.1.1.1`, `R2`=`2.2.2.2`, `R3`=`3.3.3.3`, `R4`=`4.4.4.4`, `R5`=`5.5.5.5`, `R6`=`6.6.6.6`, `R12`=`12.12.12.12`, `MLS-4`=`14.14.14.14`, `MLS-5`=`15.15.15.15`.)*

### 2. Edge, Area 1 Transit & IPv6 Inter-Site Links

| Link | Ports | Subnet | IP Addresses | Routing |
| :--- | :--- | :--- | :--- | :--- |
| **MLS-1** ↔ **R7** | `Gi1/0/24` ↔ `Gi9/0` | `100.0.0.0/30` | `MLS-1`: `.1` / `R7`: `.2` | Static |
| **R7** ↔ **R1** | `Gi5/0` ↔ `Gi5/0` | `100.0.0.4/30` | `R7`: `.5` / `R1`: `.6` | Static / Passive OSPF Area 0 |
| **R8** ↔ **R2** | `Gi5/0` ↔ `Gi5/0` | `100.0.0.8/30` | `R8`: `.9` / `R2`: `.10` | Static / Passive OSPF Area 0 |
| **R9** ↔ **R3** | `Gi3/0` ↔ `Gi3/0` | `100.0.0.12/30` | `R9`: `.13` / `R3`: `.14` | Static / Passive OSPF Area 0 |
| **R4** ↔ **R10** | `Gi3/0` ↔ `Gi0/0/0` | `100.0.0.16/30` | `R4`: `.17` / `R10`: `.18` | Static / Passive OSPF Area 0 |
| **R11** ↔ **R5** | `Gi0/0/0` ↔ `Gi1/0` | `100.0.0.20/30` | `R11`: `.21` / `R5`: `.22` | Static / Passive OSPF Area 0 |
| **R6** ↔ **R12** | `Gi1/0` ↔ `Gi1/0` | `100.0.0.24/30` | `R6`: `.25` / `R12`: `.26` | Static / Passive OSPF Area 0 |
| **R12** ↔ **MLS-4** | `Gi4/0` ↔ `Gi1/0/24` | `100.0.2.0/30` | `R12`: `.1` / `MLS-4`: `.2` | OSPF Area 1 |
| **R12** ↔ **MLS-5** | `Gi5/0` ↔ `Gi1/0/24` | `100.0.2.4/30` | `R12`: `.5` / `MLS-5`: `.6` | OSPF Area 1 |
| **R11** ↔ **R10** | `Gi0/0/2` ↔ `Gi0/0/2` | `2001:db8:0:3::/64` | `R11`: `::1` / `R10`: `::2` | IPv6 Static |

### 3. Client & Server VLANs, Gateways, DHCP Pools & Management SVIs

| Location | VLAN | Subnet (`/24`) | Gateway | IPv6 Prefix (`/64`) | DHCP Pool / Devices |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **Site 1 (`MLS-1`)** | 101 | `192.168.101.0/24` | `.254` (`MLS-1`) | — | `VLAN101` (`.10–.250`) — PC1 |
| **Site 1 (`MLS-1`)** | 102 | `192.168.102.0/24` | `.254` (`MLS-1`) | — | `VLAN102` (`.10–.250`) — PC2 |
| **Site 1 (`MLS-1`)** | 103 | `192.168.103.0/24` | `.254` (`MLS-1`) | — | `VLAN103` (`.10–.250`) — PC3 |
| **Site 1 (`MLS-1`)** | 104 | `192.168.104.0/24` | `.254` (`MLS-1`) | — | `VLAN104` (`.10–.250`) — IP Phone1–3 (Voice VLAN) |
| **Site 2 (`R8`/`MLS-2`)** | 201 | `192.168.201.0/24` | `.254` (`R8 Gi1/0`) | — | `serverPool` (`.20–.250`) — DHCP Server (`.10`), `MLS-2` Mgmt (`.2`) |
| **Site 2 (`R8`/`MLS-2`)** | 202 | `192.168.202.0/24` | `.254` (`R8 Gi2/0`) | — | `VLAN202` (`.10–.250`) — Web Server (DHCP) |
| **Site 3 (`R9`/`MLS-3`)** | 301 | `10.3.1.0/24` | `.254` (`R9 .301`) | — | `VLAN301` (`.10–.250`) — PC4, `MLS-3` Mgmt (`.2`) |
| **Site 3 (`R9`/`MLS-3`)** | 302 | `10.3.2.0/24` | `.254` (`R9 .302`) | — | `VLAN302` (`.10–.250`) — PC5 |
| **Site 3 (`R9`/`MLS-3`)** | 303 | `10.3.3.0/24` | `.254` (`R9 .303`) | — | `VLAN303` (`.10–.250`) — PC6 |
| **Site 4 (`R10`/`L2-SW1`)** | 401 | `10.4.1.0/24` | `.254` (`R10 .401`) | `2001:db8:0:1::/64` | `VLAN401` (`.10–.250`) — Laptop1, `L2-SW1` Mgmt (`.2`) |
| **Site 4 (`R10`/`L2-SW1`)** | 402 | `10.4.2.0/24` | `.254` (`R10 .402`) | `2001:db8:0:2::/64` | `VLAN402` (`.10–.250`) — Laptop2 |
| **Site 5 (`R11`/`L2-SW2`)** | 501 | `10.5.1.0/24` | `.254` (`R11 .501`) | `2001:db8:0:4::/64` | `VLAN501` (`.10–.250`) — Laptop3, `L2-SW2` Mgmt (`.2`) |
| **Site 5 (`R11`/`L2-SW2`)** | 502 | `10.5.2.0/24` | `.254` (`R11 .502`) | `2001:db8:0:5::/64` | `VLAN502` (`.10–.250`) — Laptop4 |
| **Site 6 (`MLS-4`/`MLS-5`)** | 601 | `10.6.1.0/24` | `.1` (HSRP `61`) | — | `VLAN601` (`.10–.250`) — PC7, `L2-SW4` Mgmt (`.2`), `MLS-4` `.4`, `MLS-5` `.5` |
| **Site 6 (`MLS-4`/`MLS-5`)** | 602 | `10.6.2.0/24` | `.1` (HSRP `62`) | — | `VLAN602` (`.10–.250`) — PC8, `MLS-4` `.4`, `MLS-5` `.5` |
| **Site 6 (`MLS-4`/`MLS-5`)** | 701 | `10.7.1.0/24` | `.1` (HSRP `71`) | — | `VLAN701` (`.10–.250`) — PC9, `L2-SW3` Mgmt (`.2`), `MLS-4` `.4`, `MLS-5` `.5` |
| **Site 6 (`MLS-4`/`MLS-5`)** | 702 | `10.7.2.0/24` | `.1` (HSRP `72`) | — | `VLAN702` (`.10–.250`) — PC10, `MLS-4` `.4`, `MLS-5` `.5` |

*(Central DHCP Server: `192.168.201.10/24`, default gateway `192.168.201.254`.)*

### 4. Location-Based VTY ACL `10` Matrix

| Location | Devices | Permitted Source Subnets (`access-list 10`) |
| :---: | :--- | :--- |
| **1** | `R1`, `R7`, `MLS-1` | `192.168.101.0/24` – `192.168.104.0/24` |
| **2** | `R2`, `R8`, `MLS-2` | `192.168.201.0/24`, `192.168.202.0/24` |
| **3** | `R3`, `R9`, `MLS-3` | `10.3.1.0/24` – `10.3.3.0/24` |
| **4** | `R4`, `R10`, `L2-SW1` | `10.4.1.0/24`, `10.4.2.0/24` |
| **5** | `R5`, `R11`, `L2-SW2` | `10.5.1.0/24`, `10.5.2.0/24` |
| **6** | `R6`, `R12`, `MLS-4`, `MLS-5`, `L2-SW3`, `L2-SW4` | `10.6.1.0/24`, `10.6.2.0/24`, `10.7.1.0/24`, `10.7.2.0/24` |

---

## CLI Configuration

### Backbone Router Template (`R6` — Mirrored on `R1`–`R5`)

```cisco
router ospf 1
 router-id 6.6.6.6
 log-adjacency-changes
 redistribute static subnets
 passive-interface GigabitEthernet1/0
 network 100.0.1.0 0.0.0.255 area 0
 network 100.0.0.24 0.0.0.3 area 0
!
ip route 10.6.0.0 255.255.252.0 100.0.0.26
ip route 10.7.0.0 255.255.252.0 100.0.0.26
ip route 100.0.2.0 255.255.255.248 100.0.0.26
!
access-list 10 permit 10.6.1.0 0.0.0.255
access-list 10 permit 10.6.2.0 0.0.0.255
access-list 10 permit 10.7.1.0 0.0.0.255
access-list 10 permit 10.7.2.0 0.0.0.255
!
line vty 0 4
 access-class 10 in
 login
!
```

### Site 1 Multilayer Switch (`MLS-1` — Voice VLAN & DHCP Relay)

```cisco
ip routing
!
interface GigabitEthernet1/0/1
 switchport access vlan 101
 switchport mode access
 switchport voice vlan 104
!
interface GigabitEthernet1/0/24
 no switchport
 ip address 100.0.0.1 255.255.255.252
!
interface Vlan101
 ip address 192.168.101.254 255.255.255.0
 ip helper-address 192.168.201.10
!
ip route 0.0.0.0 0.0.0.0 100.0.0.2
```

*(Same SVI + `ip helper-address` pattern applied to `Vlan102`, `Vlan103`, and `Vlan104`.)*

### Site 3 Router-on-a-Stick & Port-Security (`R9` & `MLS-3`)

```cisco
! --- R9 ---
interface GigabitEthernet0/0.301
 encapsulation dot1Q 301
 ip address 10.3.1.254 255.255.255.0
 ip helper-address 192.168.201.10
!
ip route 0.0.0.0 0.0.0.0 100.0.0.14

! --- MLS-3 ---
interface GigabitEthernet1/0/1
 switchport mode trunk
!
interface GigabitEthernet1/0/11
 switchport access vlan 301
 switchport mode access
 switchport port-security
 switchport port-security mac-address sticky
!
interface Vlan301
 ip address 10.3.1.2 255.255.255.0
!
ip default-gateway 10.3.1.254
```

*(Same subinterface pattern applied to `.302`/`.303` on `R9` and port-security applied to `Gi1/0/12–13` on `MLS-3`.)*

### Sites 4 & 5 Dual-Stack IPv4/IPv6 (`R10` Template — Mirrored on `R11`)

```cisco
ipv6 unicast-routing
!
interface GigabitEthernet0/0/1.401
 encapsulation dot1Q 401
 ip address 10.4.1.254 255.255.255.0
 ip helper-address 192.168.201.10
 ipv6 address 2001:DB8:0:1::1/64
!
interface GigabitEthernet0/0/1.402
 encapsulation dot1Q 402
 ip address 10.4.2.254 255.255.255.0
 ip helper-address 192.168.201.10
 ipv6 address 2001:DB8:0:2::1/64
!
interface GigabitEthernet0/0/2
 no ip address
 ipv6 address 2001:DB8:0:3::2/64
!
ip route 0.0.0.0 0.0.0.0 100.0.0.17
ipv6 route 2001:DB8:0:4::/64 2001:DB8:0:3::1
ipv6 route 2001:DB8:0:5::/64 2001:DB8:0:3::1
```

### Site 6 High-Availability Campus (`MLS-4`, `MLS-5`, `L2-SW3`/`L2-SW4` & `R12`)

```cisco
! --- MLS-4 (STP Root, HSRP Active, OSPF Area 1) ---
ip routing
spanning-tree mode pvst
spanning-tree vlan 601-602,701-702 priority 24576
!
interface Port-channel1
 switchport mode trunk
!
interface range GigabitEthernet1/0/1 - 2, GigabitEthernet1/0/11 - 12
 switchport mode trunk
 channel-protocol lacp
 channel-group 1 mode active
!
interface GigabitEthernet1/0/24
 no switchport
 ip address 100.0.2.2 255.255.255.252
!
interface Vlan601
 ip address 10.6.1.4 255.255.255.0
 ip helper-address 192.168.201.10
 standby 61 ip 10.6.1.1
 standby 61 priority 110
 standby 61 preempt
!
router ospf 1
 router-id 14.14.14.14
 log-adjacency-changes
 network 10.6.1.0 0.0.0.255 area 1
 network 10.6.2.0 0.0.0.255 area 1
 network 10.7.1.0 0.0.0.255 area 1
 network 10.7.2.0 0.0.0.255 area 1
 network 100.0.2.0 0.0.0.3 area 1
!

! --- R12 (OSPF Area 1 Default Origination) ---
interface GigabitEthernet4/0
 ip address 100.0.2.1 255.255.255.252
!
interface GigabitEthernet5/0
 ip address 100.0.2.5 255.255.255.252
!
router ospf 1
 router-id 12.12.12.12
 log-adjacency-changes
 network 100.0.2.0 0.0.0.3 area 1
 network 100.0.2.4 0.0.0.3 area 1
 default-information originate
!
ip route 0.0.0.0 0.0.0.0 100.0.0.25
```

*(Note: `MLS-5` mirrors `MLS-4` with STP priority `28672`, SVI IP `.5`, default HSRP priority `100` with `preempt`, `Gi1/0/24` `100.0.2.6/30`, and `router-id 15.15.15.15`. HSRPv1 group IDs `61/62/71/72` are used because HSRPv1 supports `0–255`. L2 switch VTY ACLs are applied to both `line vty 0 4` and `line vty 5 15`.)*

### Optional Device Hardening (Pending Manual Step)

The lab notes specify setting the following credentials and SSH policy per device (left intentionally unconfigured in `topology.pkt` so you can apply/verify them directly):

```cisco
enable secret Cisco
line con 0
 password Cisco123
 login
!
hostname <DEVICE_NAME>
ip domain-name lab.local
username admin secret cisco
crypto key generate rsa modulus 1024
ip ssh version 2
line vty 0 4
 login local
 transport input ssh
!
```

---

## Verification

* **OSPF Area 0 & Area 1:** `show ip ospf neighbor` confirms `FULL` adjacencies across the `R1`–`R6` full mesh (`Area 0`) and `R12`↔`MLS-4`/`MLS-5` (`Area 1`); all 9 router IDs are unique and all 41 IPv4 subnets are non-overlapping.
* **STP, LACP & HSRP (Site 6):** `show etherchannel summary` confirms `Po1(SU)` on `MLS-4`/`MLS-5` and `L2-SW3`/`L2-SW4`. `L2-SW3`'s `Po1` link appears amber (`Altn BLK`) under PVST+ because both `L2-SW3` and `L2-SW4` reach Root Bridge `MLS-4` over lower-cost GigabitEthernet uplinks, keeping the FastEthernet bundle as a loop-free backup.
* **Central DHCP Relay:** `DHCP Server` (`192.168.201.10`) serves all 17 `/24` scopes via `ip helper-address` across `MLS-1`, `R8 Gi2/0`, `R9`, `R10`, `R11`, `MLS-4`, and `MLS-5`.
* **Port-Security (`MLS-3`):** Sticky MAC learning with maximum 1 address and `violation shutdown` protects `PC4`–`PC6` ports (`Gi1/0/11–13`).
* **Dual-Stack IPv6:** `Laptop1`–`Laptop4` auto-configure EUI-64 addresses from `R10`/`R11` and reach each other across `2001:db8:0:3::/64` via IPv6 static routes.
* **VTY Access Control:** Standard ACL `10` (`access-class 10 in`) is applied across all 21 Cisco devices (25 VTY blocks including `line vty 5 15` on `L2-SW1`–`L2-SW4`).
