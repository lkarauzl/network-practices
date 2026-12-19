# Network Practices (Cisco Packet Tracer Labs)

This repository contains network topologies, routing/switching configurations, and security (ACL) labs built with Cisco Packet Tracer.

## Table of Contents

| # | Lab / Topic | Technologies Used | Directory |
| :-: | :--- | :--- | :--- |
| 01 | **VLAN, DHCP & Web Security** | VLAN, Trunk, Router-on-a-Stick (`dot1Q`), DHCP Pool, HTTP Server, Extended ACL | [01-vlan-dhcp-acl](./01-vlan-dhcp-acl%20) |
| 02 | **Multi-Subnet DHCP Server** | Multi-Subnet Router, DHCP Scope, `excluded-address`, Inter-Network Routing | [02-router-dhcp-exclude](./02-router-dhcp-exclude) |
| 03 | **Inter-Network Static Routing** | Static Routing (`ip route`), `/30` Transit Links, 3-Router Topology | [03-static-routing](./03-static-routing) |
| 04 | **IPv6 Static Routing** | `ipv6 unicast-routing`, IPv6 `/64` Addressing, `ipv6 route`, 3-Router Topology | [04-ipv6-static-routing](./04-ipv6-static-routing) |
| 05 | **Multi-Site Router-on-a-Stick & DHCP** | VLANs (`110-140`), 802.1Q Trunk, Dual Router-on-a-Stick, DHCP Scopes, Inter-Router Routing | [05-roas-dhcp-static-routing](./05-roas-dhcp-static-routing) |
| 06 | **Enterprise VLSM, Voice VLAN & DHCP Relay** | VLSM, Voice VLAN (`120`), L3 Switch SVI (`ip routing`), `ip helper-address`, `no switchport`, Static/Default Routing | [06-vlsm-enterprise-dhcp-relay](./06-vlsm-enterprise-dhcp-relay) |
| 07 | **Single-Area OSPF Routing** | Dynamic Routing, OSPF (`Process 1`, `Area 0`), Wildcard Masks, Serial WAN Links | [07-ospf-single-area](./07-ospf-single-area) |
| 08 | **Layer 2 & Layer 3 EtherChannel (LACP)** | LACP (`802.3ad`), L2 Port-Channel Trunking, Full-Mesh Switching, L3 Routed EtherChannel (`no switchport`) | [08-etherchannel-l2-l3-lacp](./08-etherchannel-l2-l3-lacp) |
| 09 | **HSRP Gateway Redundancy** | FHRP, HSRP (`standby`), Virtual Gateway IP, Priority & Preemption, Failover Testing | [09-hsrp-gateway-redundancy](./09-hsrp-gateway-redundancy) |
| 10 | **Enterprise Network Design** | Multi-Area OSPF (ABR), Static Redistribution, L2 EtherChannel, DHCP Relay, PAT, Port Forwarding, Extended ACLs | [10-enterprise-multi-area-ospf-nat-acl](./10-enterprise-multi-area-ospf-nat-acl) |
| 11 | **Dual-Stack Network Design** | L2/L3 EtherChannel, OSPFv2 (Area 0), IPv6 Static Routing, DHCPv4, SLAAC (EUI-64) | [11-dual-stack-ospf-ipv6-static-etherchannel](./11-dual-stack-ospf-ipv6-static-etherchannel) |
| 12 | **Full-Mesh Enterprise Campus Network** | Full-Mesh Core, Multi-Area OSPF, HSRP, STP Root, LACP EtherChannel, Voice VLAN, Port-Security, Central DHCP Relay, Dual-Stack IPv6 (EUI-64), VTY ACLs | [12-enterprise-full-mesh-ospf-hsrp-ipv6-security](./12-enterprise-full-mesh-ospf-hsrp-ipv6-security) |
| 13 | *(Next Lab)* | *Coming soon...* | - |
## Repository Structure

Each lab directory includes:
- `topology.pkt` — Cisco Packet Tracer project file
- `topology.png` — Screenshot of the network topology
- `README.md` — Lab objectives, IP addressing table, and CLI configuration summary

## Tools Used
- **Simulation:** Cisco Packet Tracer
- **Devices:** Cisco IOS Router & Switch (CLI configuration)
