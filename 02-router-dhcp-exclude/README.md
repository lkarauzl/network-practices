# Lab 02: Multi-Subnet DHCP Server & Excluded Addresses

![Topology](topology.png)

## Objective
Configure a single Cisco router (`DHCP Server`) to act as the default gateway and DHCP server for three separate subnets, using `ip dhcp excluded-address` ranges so each PC receives a specific target IP address automatically, while ensuring full inter-network connectivity.

## Interface & IP Plan
| Device / Network | Router Interface (Gateway) | Network Address | Excluded Range | Assigned PC IP |
| :--- | :---: | :--- | :--- | :--- |
| PC1 Network | `GigabitEthernet1/0` | `10.0.0.0/24` | `10.0.0.1 - 10.0.0.48` | `10.0.0.49` |
| PC2 Network | `GigabitEthernet2/0` | `172.16.0.0/24` | `172.16.0.1 - 172.16.0.28` | `172.16.0.29` |
| PC3 Network | `GigabitEthernet3/0` | `192.168.168.0/24` | `192.168.168.1 - 192.168.168.50` | `192.168.168.51` |

## Configuration Summary
- **Router Interfaces:** Configured IP addresses on `Gig1/0`, `Gig2/0`, and `Gig3/0` as the default gateways for PC1, PC2, and PC3 respectively, and enabled all interfaces (`no shutdown`).
- **DHCP Exclusion:** Defined `ip dhcp excluded-address` ranges for each subnet so the first available IP distributed by each pool matches the required host IP.
- **DHCP Scopes:** Created three separate `ip dhcp pool` configurations (`network` and `default-router`) on the `DHCP Server` router.
- **Switches:** Left at default configuration (no VLAN or trunking required).

## Verification
- Set PC1, PC2, and PC3 to **DHCP** mode and verified each received its exact target IP address and gateway.
- Confirmed full connectivity by running successful `ping` tests between all PCs across different subnets.
```[cite: 3]
