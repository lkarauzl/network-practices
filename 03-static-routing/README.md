# Lab 03: Inter-Network Static Routing (3-Router Triangle Topology)

![Topology](topology.png)

## Objective
Configure IP addressing across a 3-router triangle topology with `/30` point-to-point transit links and `/24` LAN subnets, then establish full end-to-end connectivity between all LANs using static routes (`ip route`).

## IP Addressing Table

### End Devices
| Device | Interface | IP Address | Default Gateway |
| :--- | :---: | :--- | :--- |
| PC1 | `Fa0` | `10.10.1.10/24` | `10.10.1.1` |
| PC2 | `Fa0` | `10.10.2.20/24` | `10.10.2.1` |
| Server 1 | `Fa0` | `10.10.3.30/24` | `10.10.3.1` |

### Routers
| Router | Interface | IP Address | Connected To |
| :--- | :---: | :--- | :--- |
| **R1** | `Gig0/0/0` | `10.10.1.1/24` | SW1 (PC1 LAN) |
| **R1** | `Gig0/0/1` | `10.1.1.10/30` | R2 (`Gig0/0/1`) |
| **R1** | `Gig0/0/2` | `10.1.1.2/30` | R3 (`Gig0/0/1`) |
| **R2** | `Gig0/0/0` | `10.10.2.1/24` | SW2 (PC2 LAN) |
| **R2** | `Gig0/0/1` | `10.1.1.9/30` | R1 (`Gig0/0/1`) |
| **R2** | `Gig0/0/2` | `10.1.1.6/30` | R3 (`Gig0/0/2`) |
| **R3** | `Gig0/0/0` | `10.10.3.1/24` | SW3 (Server 1 LAN) |
| **R3** | `Gig0/0/1` | `10.1.1.1/30` | R1 (`Gig0/0/2`) |
| **R3** | `Gig0/0/2` | `10.1.1.5/30` | R2 (`Gig0/0/2`) |

## Configuration Summary
- **Interface Configuration:** Assigned static IP addresses and enabled (`no shutdown`) all LAN (`/24`) and router-to-router transit (`/30`) interfaces on R1, R2, and R3.
- **Static Routing:** Configured `ip route` entries on each router to reach remote subnets across the triangle topology.

## Verification
- Verified all router interfaces are `up/up` via `show ip interface brief` and routes are present in `show ip route`.
- Confirmed end-to-end connectivity with successful `ping` tests between PC1, PC2, and Server 1.
