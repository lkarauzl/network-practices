# Lab 04: IPv6 Addressing & Inter-Network Static Routing

![Topology](topology.png)

## Objective
Enable IPv6 routing (`ipv6 unicast-routing`) across a 3-router triangle topology, assign global unicast IPv6 addresses (`/64`) to all LAN and point-to-point transit interfaces, and establish full end-to-end connectivity using IPv6 static routes (`ipv6 route`).

## IPv6 Addressing Table

### End Devices
| Device | Interface | IPv6 Address | Default Gateway |
| :--- | :---: | :--- | :--- |
| PC1 | `Fa0` | `<PC1_IPV6>/64` | `<R1_LAN_IPV6>` |
| PC2 | `Fa0` | `<PC2_IPV6>/64` | `<R2_LAN_IPV6>` |
| Server 1 | `Fa0` | `<SERVER_IPV6>/64` | `<R3_LAN_IPV6>` |

### Routers
| Router | Interface | IPv6 Address | Connected To |
| :--- | :---: | :--- | :--- |
| **R1** | `Gig0/0/0` | `<R1_LAN_IPV6>/64` | SW1 (PC1 LAN) |
| **R1** | `Gig0/0/1` | `<R1_R2_IPV6>/64` | R2 (`Gig0/0/1`) |
| **R1** | `Gig0/0/2` | `<R1_R3_IPV6>/64` | R3 (`Gig0/0/1`) |
| **R2** | `Gig0/0/0` | `<R2_LAN_IPV6>/64` | SW2 (PC2 LAN) |
| **R2** | `Gig0/0/1` | `<R2_R1_IPV6>/64` | R1 (`Gig0/0/1`) |
| **R2** | `Gig0/0/2` | `<R2_R3_IPV6>/64` | R3 (`Gig0/0/2`) |
| **R3** | `Gig0/0/0` | `<R3_LAN_IPV6>/64` | SW3 (Server 1 LAN) |
| **R3** | `Gig0/0/1` | `<R3_R1_IPV6>/64` | R1 (`Gig0/0/2`) |
| **R3** | `Gig0/0/2` | `<R3_R2_IPV6>/64` | R2 (`Gig0/0/2`) |

## Configuration Summary
- **IPv6 Routing:** Enabled IPv6 packet forwarding globally on R1, R2, and R3 using `ipv6 unicast-routing`.
- **Interface Configuration:** Assigned `/64` global unicast IPv6 addresses on all LAN and transit interfaces and activated them (`no shutdown`).
- **IPv6 Static Routing:** Configured `ipv6 route` entries on each router pointing to next-hop IPv6 addresses to reach remote subnets across the triangle topology.

## Verification
- Verified all interfaces and assigned IPv6 addresses are `up/up` via `show ipv6 interface brief`.
- Confirmed static routes (`S`) in the routing table using `show ipv6 route` and verified end-to-end reachability with successful `ping` tests between PC1, PC2, and Server 1.
