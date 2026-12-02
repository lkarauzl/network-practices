# Lab 06: Enterprise VLSM Design, Voice VLAN, Inter-VLAN Routing & DHCP Relay

![Topology](topology.png)

## Objective

Design and implement an enterprise-grade multi-layer network using `10.10.0.0/16` with VLSM (accounting for a 20% growth margin per department) plus a dedicated Voice VLAN for IP phones. Configure Layer 2 access/voice ports, Layer 3 Inter-VLAN routing (`SVI`), DHCP Relay (`ip helper-address`), dedicated server VLAN (`VLAN 500`), and static/default routing across multiple routers and multilayer switches.

## VLSM Subnetting & VLAN Plan (`10.10.0.0/16`)

### Host & Growth Calculation

* **Voice VLAN (`120`):** 400 IP Phones $\rightarrow$ Needs `/23` ($2^9 - 2 = 510$ usable hosts)

* **Sales (`84`):** $240 \times 1.20 = 288$ hosts $\rightarrow$ Needs `/23` ($2^9 - 2 = 510$ usable hosts)

* **HR (`77`):** $84 \times 1.20 = 101$ hosts $\rightarrow$ Needs `/25` ($2^7 - 2 = 126$ usable hosts)

* **IT (`96`):** $60 \times 1.20 = 72$ hosts $\rightarrow$ Needs `/25` ($2^7 - 2 = 126$ usable hosts)

### Addressing Table (Ordered Largest to Smallest)

| Segment / Link | VLAN ID | Network Address | Subnet Mask | Default Gateway (SVI / Subif) | Usable Host Range | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| **Voice (IP Phones)** | `120` | `10.10.0.0/23` | `255.255.254.0` | `10.10.0.1` | `10.10.0.2 - 10.10.1.254` | 
| **Sales Department** | `84` | `10.10.2.0/23` | `255.255.254.0` | `10.10.2.1` | `10.10.2.2 - 10.10.3.254` | 
| **HR Department** | `77` | `10.10.4.0/25` | `255.255.255.128` | `10.10.4.1` | `10.10.4.2 - 10.10.4.126` | 
| **IT Department** | `96` | `10.10.4.128/25` | `255.255.255.128` | `10.10.4.129` | `10.10.4.130 - 10.10.4.254` | 
| **DHCP Server Network** | `500` | `<SERVER_NET>` | `<SERVER_MASK>` | `<ROUTER1_GW>` | Static Server IP (`<DHCP_SERVER_IP>`) | 
| **Transit (`L3-SW0` ↔ `R0`)** | `-` | `172.20.253.0/30` | `255.255.255.252` | `-` | `.1` (`R0`) / `.2` (`L3-SW0`) | 
| **Transit (`R0` ↔ `R1`)** | `-` | `172.20.254.0/30` | `255.255.255.252` | `-` | `.1` (`R0`) / `.2` (`R1`) | 

## CLI Configuration

### 1. Access Layer Switches (`L2 Switches`)

```
enable
configure terminal

! 1. Create Department and Voice VLANs
vlan 84
 name Sales
exit
vlan 96
 name IT
exit
vlan 77
 name HR
exit
vlan 120
 name Voice
exit

! 2. Configure Access Ports with Data + Voice VLANs
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 84
 switchport voice vlan 120
exit

interface FastEthernet0/2
 switchport mode access
 switchport access vlan 96
 switchport voice vlan 120
exit

interface FastEthernet0/3
 switchport mode access
 switchport access vlan 77
 switchport voice vlan 120
exit

! 3. Configure Trunk Uplink to Multilayer Switch0
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 77,84,96,120
exit

end
write memory

```

### 2. Core Layer 3 Switch (`Multilayer Switch0`)

```
enable
configure terminal

! 1. Enable Layer 3 Routing
ip routing

! 2. Create VLANs and configure Trunk downlinks to L2 Switches
vlan 77,84,96,120
exit

interface range GigabitEthernet1/0/1 - 5
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 77,84,96,120
exit

! 3. Configure SVI Gateways with DHCP Relay (ip helper-address)
interface vlan 120
 ip address 10.10.0.1 255.255.254.0
 ip helper-address <DHCP_SERVER_IP>
 no shutdown
exit

interface vlan 84
 ip address 10.10.2.1 255.255.254.0
 ip helper-address <DHCP_SERVER_IP>
 no shutdown
exit

interface vlan 77
 ip address 10.10.4.1 255.255.255.128
 ip helper-address <DHCP_SERVER_IP>
 no shutdown
exit

interface vlan 96
 ip address 10.10.4.129 255.255.255.128
 ip helper-address <DHCP_SERVER_IP>
 no shutdown
exit

! 4. Configure Routed Uplink to Router0 & Default Route
interface GigabitEthernet1/1/1
 no switchport
 ip address 172.20.253.2 255.255.255.252
 no shutdown
exit

ip route 0.0.0.0 0.0.0.0 172.20.253.1

end
write memory

```

### 3. Edge & WAN Routers (`Router0` & `Router1`)

```
! --- Router0 ---
enable
configure terminal

interface GigabitEthernet0/0/2
 ip address 172.20.253.1 255.255.255.252
 no shutdown
exit

interface Serial0/1/0
 ip address 172.20.254.1 255.255.255.252
 no shutdown
exit

ip route 10.10.0.0 255.255.0.0 172.20.253.2
ip route 0.0.0.0 0.0.0.0 172.20.254.2

end
write memory

! --- Router1 ---
enable
configure terminal

interface Serial0/1/0
 ip address 172.20.254.2 255.255.255.252
 no shutdown
exit

interface GigabitEthernet0/0/0
 no shutdown
exit

interface GigabitEthernet0/0/0.500
 encapsulation dot1Q 500
 ip address <ROUTER1_GW> <SERVER_MASK>
exit

ip route 0.0.0.0 0.0.0.0 172.20.254.1

end
write memory

```

### 4. Server Distribution Switch (`Multilayer Switch1`)

```
enable
configure terminal

vlan 500
 name DHCP_Server_VLAN
exit

interface GigabitEthernet1/0/1
 switchport mode access
 switchport access vlan 500
exit

interface GigabitEthernet1/1/1
 switchport mode trunk
 switchport trunk allowed vlan 500
exit

end
write memory

```

## Verification

* `show vlan brief` / `show interfaces trunk` — Verified data/voice port assignments and 802.1Q trunks across all switches.

* `show ip route` — Confirmed connected SVI networks (`C`) and static/default routes (`S*`) across L3 Switch0, Router0, and Router1.

* **DHCP & Voice Verification:** Verified all 15 PCs dynamically obtained IP addresses in their respective department subnets (`Sales`, `IT`, `HR`) and all 15 IP phones progressed to `Configuring CM List` with valid `VLAN 120` IP addresses.

* Confirmed end-to-end reachability via `ping` across all VLANs and to the DHCP server.