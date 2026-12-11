# Lab 10: Enterprise Network Design (Multi-Area OSPF, Redistribution, EtherChannel, DHCP Relay, NAT/PAT & ACLs)

## Objective

Design and implement an end-to-end enterprise network topology in Cisco Packet Tracer combining core CCNA/CCNP routing, switching, and security technologies:

* **VLANs & Inter-VLAN Routing (SVI):** 18 client VLANs across 6 regional Layer 3 switches (`L3-SW1`–`L3-SW6`).

* **Centralized DHCP & Relay Agent:** 3 dedicated DHCP servers (`172.21.1.10`, `172.21.2.20`, `172.21.3.30`) serving 6 scopes each via `ip helper-address`.

* **Layer 2 EtherChannel:** Redundant `Port-channel` bundles connecting the server farm distribution switch (`L3-SW7`) to access switches (`L2-SW1`–`L2-SW3`).

* **Multi-Area OSPF & Static Redistribution:** Backbone `Area 0` (`R1`–`R6`), `R7` acting as an **ABR** (Area Border Router) connecting `Area 0` and `Area 1`, and static route redistribution (`redistribute static subnets`) for all L3 switch VLANs.

* **NAT/PAT & Port Forwarding:** PAT (`overload`) on `R3` for `10.0.0.0/8` without any routing between `R3` and `R8`, plus Static PAT (Port Forwarding) on `R8` mapping `198.51.100.8:8080` to the internal web server `192.168.1.10:80`.

* **Extended ACL Filtering:** Inbound `WEB-FILTER` ACL on `R3` allowing only `10.1.0.0/16` to access the web server on TCP port `8080`, while permitting ICMP (`ping`), OSPF, and DHCP traffic for all subnets.

## Topology

![Network Topology](./topology.png)

## Addressing Plan

### 1. Regional Layer 3 Switches (`L3-SW1` – `L3-SW6`)

| Switch | Uplink (`Gig1/0/1`) | VLANs & SVI Gateways (`/24`) | DHCP Relay Agents (`ip helper-address`) | 
| ----- | ----- | ----- | ----- | 
| **L3-SW1** | `1.1.1.2/30` | VLAN 10 (`10.1.10.1`), 11 (`10.1.11.1`), 12 (`10.1.12.1`) | `172.21.1.10`, `172.21.2.20`, `172.21.3.30` | 
| **L3-SW2** | `2.2.2.2/30` | VLAN 20 (`10.2.20.1`), 21 (`10.2.21.1`), 22 (`10.2.22.1`) | `172.21.1.10`, `172.21.2.20`, `172.21.3.30` | 
| **L3-SW3** | `3.3.3.2/30` | VLAN 30 (`10.3.30.1`), 31 (`10.3.31.1`), 32 (`10.3.32.1`) | `172.21.1.10`, `172.21.2.20`, `172.21.3.30` | 
| **L3-SW4** | `4.4.4.2/30` | VLAN 40 (`10.4.40.1`), 41 (`10.4.41.1`), 42 (`10.4.42.1`) | `172.21.1.10`, `172.21.2.20`, `172.21.3.30` | 
| **L3-SW5** | `5.5.5.2/30` | VLAN 50 (`10.5.50.1`), 51 (`10.5.51.1`), 52 (`10.5.52.1`) | `172.21.1.10`, `172.21.2.20`, `172.21.3.30` | 
| **L3-SW6** | `6.6.6.2/30` | VLAN 60 (`10.6.60.1`), 61 (`10.6.61.1`), 62 (`10.6.62.1`) | `172.21.1.10`, `172.21.2.20`, `172.21.3.30` | 

*(Access ports on each switch: `Gig1/0/10`, `Gig1/0/11`, `Gig1/0/12` assigned to the respective 3 VLANs.)*

### 2. Server Farm Switches (`L3-SW7` & `L2-SW1`–`L2-SW3`)

| Link | Physical Ports (`L3-SW7` ↔ `L2-SW`) | Port-Channel | Access VLAN | Connected Server | 
| ----- | ----- | ----- | ----- | ----- | 
| **L3-SW7** ↔ **L2-SW1** | `Gig1/0/11-12` ↔ `Gig1/0/1-2` | `Po1` | VLAN 101 | DHCP Server 1 (`172.21.1.10/24`) | 
| **L3-SW7** ↔ **L2-SW2** | `Gig1/0/13-14` ↔ `Gig1/0/1-2` | `Po2` | VLAN 102 | DHCP Server 2 (`172.21.2.20/24`) | 
| **L3-SW7** ↔ **L2-SW3** | `Gig1/0/15-16` ↔ `Gig1/0/1-2` | `Po3` | VLAN 103 | DHCP Server 3 (`172.21.3.30/24`) | 

### 3. Routers (`R1` – `R8`)

| Router | Router ID | Interfaces & IP Addresses | Role | 
| ----- | ----- | ----- | ----- | 
| **R1** | `101.101.101.101` | `Gig0/0`: `203.0.113.1/24`, `Gig1/0`: `1.1.1.1/30` | OSPF Area 0 + Static Redistribution | 
| **R2** | `102.102.102.102` | `Gig0/0`: `203.0.113.2/24`, `Gig1/0`: `2.2.2.1/30` | OSPF Area 0 + Static Redistribution | 
| **R3** | `103.103.103.103` | `Gig0/0`: `203.0.113.3/24`, `Gig1/0`: `3.3.3.1/30`, `Gig2/0`: `198.51.100.3/28`, `Gig3/0`: `198.52.100.3/28` | OSPF Area 0 + Edge PAT + Extended ACL | 
| **R4** | `104.104.104.104` | `Gig0/0`: `203.0.113.4/24`, `Gig1/0`: `4.4.4.1/30` | OSPF Area 0 + Static Redistribution | 
| **R5** | `105.105.105.105` | `Gig0/0`: `203.0.113.5/24`, `Gig1/0`: `5.5.5.1/30` | OSPF Area 0 + Static Redistribution | 
| **R6** | `106.106.106.106` | `Gig0/0`: `203.0.113.6/24`, `Gig1/0`: `6.6.6.1/30` | OSPF Area 0 + Static Redistribution | 
| **R7** | `107.107.107.107` | `Gig3/0`: `198.52.100.7/28`, `Gig0/0.101`: `172.21.1.1/24`, `.102`: `172.21.2.1/24`, `.103`: `172.21.3.1/24` | **ABR** (`Area 0` ↔ `Area 1`) + ROAS | 
| **R8** | — | `Gig2/0`: `198.51.100.8/28`, `Gig0/0`: `192.168.1.1/24` | Web Server Gateway + Static PAT (`8080` → `80`) | 

## Key CLI Configurations

### Regional L3 Switch (`L3-SW1` Template)

```
enable
configure terminal
ip routing

vlan 10,11,12
exit

interface vlan 10
 ip address 10.1.10.1 255.255.255.0
 ip helper-address 172.21.1.10
 no shutdown
exit

interface vlan 11
 ip address 10.1.11.1 255.255.255.0
 ip helper-address 172.21.2.20
 no shutdown
exit

interface vlan 12
 ip address 10.1.12.1 255.255.255.0
 ip helper-address 172.21.3.30
 no shutdown
exit

interface GigabitEthernet1/0/1
 no switchport
 ip address 1.1.1.2 255.255.255.252
 no shutdown
exit

! Default static route toward R1
ip route 0.0.0.0 0.0.0.0 1.1.1.1

end
write memory

```

### Backbone Router (`R1` Template — Mirrored on `R2`, `R4`, `R5`, `R6`)

```
enable
configure terminal

ip route 10.1.10.0 255.255.255.0 1.1.1.2
ip route 10.1.11.0 255.255.255.0 1.1.1.2
ip route 10.1.12.0 255.255.255.0 1.1.1.2

router ospf 1
 router-id 101.101.101.101
 network 1.1.1.0 0.0.0.3 area 0
 network 203.0.113.0 0.0.0.255 area 0
 passive-interface GigabitEthernet1/0
 redistribute static subnets
exit

end
write memory

```

### Edge Router (`R3` — OSPF, PAT Overload & Extended ACL)

```
enable
configure terminal

! 1. Static routes to L3-SW3 VLANs
ip route 10.3.30.0 255.255.255.0 3.3.3.2
ip route 10.3.31.0 255.255.255.0 3.3.3.2
ip route 10.3.32.0 255.255.255.0 3.3.3.2

! 2. OSPF Area 0 (passive on Gig2/0 so no routing protocol runs toward R8)
router ospf 1
 router-id 103.103.103.103
 network 3.3.3.0 0.0.0.3 area 0
 network 203.0.113.0 0.0.0.255 area 0
 network 198.52.100.0 0.0.0.15 area 0
 network 198.51.100.0 0.0.0.15 area 0
 passive-interface GigabitEthernet1/0
 passive-interface GigabitEthernet2/0
 redistribute static subnets
exit

! 3. PAT (NAT Overload) for 10.0.0.0/8 exiting Gig2/0
access-list 10 permit 10.0.0.0 0.255.255.255
ip nat inside source list 10 interface GigabitEthernet2/0 overload

! 4. Extended ACL: Allow only 10.1.0.0/16 to Web Server (TCP 8080), permit ICMP & other traffic
ip access-list extended WEB-FILTER
 permit tcp 10.1.0.0 0.0.255.255 host 198.51.100.8 eq 8080
 deny tcp any host 198.51.100.8 eq 8080
 permit ip any any
exit

! 5. Apply NAT roles and inbound ACL on inside interfaces
interface GigabitEthernet0/0
 ip nat inside
 ip access-group WEB-FILTER in
exit

interface GigabitEthernet1/0
 ip nat inside
 ip access-group WEB-FILTER in
exit

interface GigabitEthernet2/0
 ip nat outside
exit

end
write memory

```

### Area Border Router (`R7` — ABR & Router-on-a-Stick)

```
enable
configure terminal

interface GigabitEthernet0/0
 no ip address
 no shutdown
exit

interface GigabitEthernet0/0.101
 encapsulation dot1Q 101
 ip address 172.21.1.1 255.255.255.0
exit

interface GigabitEthernet0/0.102
 encapsulation dot1Q 102
 ip address 172.21.2.1 255.255.255.0
exit

interface GigabitEthernet0/0.103
 encapsulation dot1Q 103
 ip address 172.21.3.1 255.255.255.0
exit

router ospf 1
 router-id 107.107.107.107
 network 198.52.100.0 0.0.0.15 area 0
 network 172.21.1.0 0.0.0.255 area 1
 network 172.21.2.0 0.0.0.255 area 1
 network 172.21.3.0 0.0.0.255 area 1
 passive-interface GigabitEthernet0/0.101
 passive-interface GigabitEthernet0/0.102
 passive-interface GigabitEthernet0/0.103
exit

end
write memory

```

### External Web Router (`R8` — Static PAT / Port Forwarding)

```
enable
configure terminal

interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 ip nat inside
 no shutdown
exit

interface GigabitEthernet2/0
 ip address 198.51.100.8 255.255.255.240
 ip nat outside
 no shutdown
exit

! Forward external 198.51.100.8:8080 -> internal Web Server 192.168.1.10:80
ip nat inside source static tcp 192.168.1.10 80 198.51.100.8 8080

end
write memory

```

## Verification

* **OSPF & ABR:** `show ip ospf neighbor` verified `FULL` adjacencies across `Area 0`; `show ip ospf` on `R7` confirmed `It is an area border router`; `show ip route ospf` confirmed `O E2` (redistributed VLANs) and `O IA` (Area 1 DHCP server subnets).

* **DHCP Relay:** All 18 client laptops successfully obtained IP addresses, subnet masks, and default gateways from their assigned DHCP servers (`172.21.1.10`, `.2.20`, `.3.30`).

* **NAT/PAT & Port Forwarding:** `show ip nat translations` on `R3` confirmed `10.x.x.x` sources translated to `198.51.100.3`; `R8` translated `198.51.100.8:8080` to `192.168.1.10:80`.

* **Extended ACL (`WEB-FILTER`):**

  * Clients in `10.1.0.0/16` (`L3-SW1`) successfully loaded `http://198.51.100.8:8080` and received ICMP replies from `198.51.100.8`.

  * Clients in `10.2.0.0/16`–`10.6.0.0/16` were blocked from accessing `http://198.51.100.8:8080` while maintaining full ICMP (`ping`) reachability.
