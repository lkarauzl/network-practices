# Lab 09: First Hop Redundancy Protocol — HSRP (Hot Standby Router Protocol)

![Topology](topology.png)

## Objective

Configure **HSRP (Hot Standby Router Protocol)** across two redundant gateway routers (`R1` and `R2`) to provide a single virtual default gateway (`172.16.1.254`) for LAN clients (`PC1` and `PC2`). Configure `R1` as the **Active** router with higher priority and preemption enabled, and `R2` as the **Standby** router to ensure automatic failover if `R1` becomes unavailable.

## IP Addressing Table

| Device | Interface | IP Address | Subnet Mask | Default Gateway | HSRP Role |
| :--- | :---: | :--- | :--- | :--- | :---: |
| **R1** | `Gig0/0/0` | `172.16.1.1` | `255.255.255.0` | - | **Active** (Priority 110) |
| **R2** | `Gig0/0/0` | `172.16.1.2` | `255.255.255.0` | - | **Standby** (Priority 100) |
| **Virtual Gateway** | `HSRP Group 1` | `172.16.1.254` | `255.255.255.0` | - | Virtual IP |
| **PC1** | `Fa0` | `172.16.1.10` | `255.255.255.0` | `172.16.1.254` | Host |
| **PC2** | `Fa0` | `172.16.1.20` | `255.255.255.0` | `172.16.1.254` | Host |

## CLI Configuration

### Router 1 (`R1` — Active Router)

```cisco
enable
configure terminal

interface GigabitEthernet0/0/0
 ip address 172.16.1.1 255.255.255.0
 ! Enable HSRP Version 2 and configure Virtual Gateway IP
 standby version 2
 standby 1 ip 172.16.1.254
 ! Set higher priority to elect R1 as Active router and enable preemption
 standby 1 priority 110
 standby 1 preempt
 no shutdown
exit

end
write memory
```

### Router 2 (`R2` — Standby Router)

```cisco
enable
configure terminal

interface GigabitEthernet0/0/0
 ip address 172.16.1.2 255.255.255.0
 ! Enable HSRP Version 2 and join Group 1 with default priority (100)
 standby version 2
 standby 1 ip 172.16.1.254
 standby 1 preempt
 no shutdown
exit

end
write memory
```

### Switch (`Switch0`)

- No special CLI configuration required (all ports remain in default `VLAN 1` access mode).

## Verification

* `show standby brief` — Verified `R1` is in the **`Active`** state and `R2` is in the **`Standby`** state for Group 1 with Virtual IP `172.16.1.254`.
* `ping 172.16.1.254` — Confirmed `PC1` and `PC2` can reach the virtual gateway.
* **Failover Test:** Shut down `Gig0/0/0` on `R1` and verified `R2` automatically transitioned to **`Active`** while maintaining continuous reachability to `172.16.1.254`. Re-enabling `R1` restored it as **`Active`** due to `standby 1 preempt`.