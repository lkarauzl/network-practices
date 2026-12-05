# Lab 07: Single-Area OSPF Routing (Area 0)

![Topology](topology.png)

## Objective
Configure dynamic routing using **OSPF (Process ID 1, Area 0)** across a 3-router triangle topology connected via Serial WAN links, enabling automatic route discovery and full end-to-end connectivity between all LAN subnets.

## IP Addressing Table

### End Devices
| Device | Interface | IP Address | Default Gateway |
| :--- | :---: | :--- | :--- |
| PC1 | `Fa0` | `192.168.1.100/24` | `192.168.1.1` |
| PC2 | `Fa0` | `192.168.2.100/24` | `192.168.2.1` |
| Host 3 (SW3 LAN) | `Fa0` | `192.168.3.100/24` | `192.168.3.1` |

### Routers
| Router | Interface | IP Address | Connected To |
| :--- | :---: | :--- | :--- |
| **R1** | `Gig0/0/0` | `192.168.1.1/24` | SW1 (PC1 LAN) |
| **R1** | `Serial0/1/0` | `12.12.12.1/24` | R2 (`Serial0/1/0`) |
| **R1** | `Serial0/1/1` | `13.13.13.1/24` | R3 (`Serial0/1/1`) |
| **R2** | `Gig0/0/0` | `192.168.2.1/24` | SW2 (PC2 LAN) |
| **R2** | `Serial0/1/0` | `12.12.12.2/24` | R1 (`Serial0/1/0`) |
| **R2** | `Serial0/2/0` | `23.23.23.2/24` | R3 (`Serial0/2/0`) |
| **R3** | `Gig0/0/0` | `192.168.3.1/24` | SW3 (LAN 3) |
| **R3** | `Serial0/1/1` | `13.13.13.3/24` | R1 (`Serial0/1/1`) |
| **R3** | `Serial0/2/0` | `23.23.23.3/24` | R2 (`Serial0/2/0`) |

## CLI Configuration

### Router 1 (`R1`)
```cisco
enable
configure terminal

! 1. Configure LAN and Serial interfaces
interface GigabitEthernet0/0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
exit

interface Serial0/1/0
 ip address 12.12.12.1 255.255.255.0
 no shutdown
exit

interface Serial0/1/1
 ip address 13.13.13.1 255.255.255.0
 no shutdown
exit

! 2. Enable OSPF Process 1 and advertise directly connected networks in Area 0
router ospf 1
 network 192.168.1.0 0.0.0.255 area 0
 network 12.12.12.0 0.0.0.255 area 0
 network 13.13.13.0 0.0.0.255 area 0
exit

end
write memory
```

### Router 2 (`R2`)
```cisco
enable
configure terminal

! 1. Configure LAN and Serial interfaces
interface GigabitEthernet0/0/0
 ip address 192.168.2.1 255.255.255.0
 no shutdown
exit

interface Serial0/1/0
 ip address 12.12.12.2 255.255.255.0
 no shutdown
exit

interface Serial0/2/0
 ip address 23.23.23.2 255.255.255.0
 no shutdown
exit

! 2. Enable OSPF Process 1 and advertise directly connected networks in Area 0
router ospf 1
 network 192.168.2.0 0.0.0.255 area 0
 network 12.12.12.0 0.0.0.255 area 0
 network 23.23.23.0 0.0.0.255 area 0
exit

end
write memory
```

### Router 3 (`R3`)
```cisco
enable
configure terminal

! 1. Configure LAN and Serial interfaces
interface GigabitEthernet0/0/0
 ip address 192.168.3.1 255.255.255.0
 no shutdown
exit

interface Serial0/1/1
 ip address 13.13.13.3 255.255.255.0
 no shutdown
exit

interface Serial0/2/0
 ip address 23.23.23.3 255.255.255.0
 no shutdown
exit

! 2. Enable OSPF Process 1 and advertise directly connected networks in Area 0
router ospf 1
 network 192.168.3.0 0.0.0.255 area 0
 network 13.13.13.0 0.0.0.255 area 0
 network 23.23.23.0 0.0.0.255 area 0
exit

end
write memory
```

## Verification
- `show ip ospf neighbor` — Verified OSPF neighbor adjacencies (`FULL`) between R1, R2, and R3.
- `show ip route ospf` — Confirmed remote LANs are dynamically learned with the `O` (OSPF) route code.
- Confirmed end-to-end connectivity via `ping` between all LAN hosts.