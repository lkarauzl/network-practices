# Lab 01: VLAN, Router-on-a-Stick, DHCP & Extended ACL

![Topology](topology.png)

## Objective
Segment a network into two VLANs, configure Router-on-a-Stick with automatic IP distribution via DHCP, connect a Web Server, and enforce security policies using Extended ACLs (isolating VLAN 10 and VLAN 20, and restricting HTTP access to VLAN 10 only).

## IP Addressing Plan
| Network / Device | VLAN | Network Address | Default Gateway |
| :--- | :---: | :--- | :--- |
| Group 1 (PC1, PC2) | `10` | `192.168.10.0/24` | `192.168.10.1` |
| Group 2 (PC3, PC4) | `20` | `192.168.20.0/24` | `192.168.20.1` |
| Web Server | `-` | `192.168.30.2/24` | `192.168.30.1` |

## CLI Configuration

### Switch Configuration
```cisco
enable
configure terminal

! 1. Create VLANs
vlan 10
 name Group1
exit
vlan 20
 name Group2
exit

! 2. Assign host ports to VLANs (Access Mode)
interface range FastEthernet0/1 - 2
 switchport mode access
 switchport access vlan 10
exit

interface range FastEthernet0/3 - 4
 switchport mode access
 switchport access vlan 20
exit

! 3. Configure uplink to Router as 802.1Q Trunk
interface FastEthernet4/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit

end
write memory
```

### Router Configuration
```cisco
enable
configure terminal

! 1. Enable physical interface and create Router-on-a-Stick subinterfaces
interface GigabitEthernet0/0
 no shutdown
exit

interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
exit

interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
exit

! 2. Configure Web Server interface
interface GigabitEthernet0/1
 ip address 192.168.30.1 255.255.255.0
 no shutdown
exit

! 3. Configure DHCP exclusions and pools
ip dhcp excluded-address 192.168.10.1
ip dhcp excluded-address 192.168.20.1

ip dhcp pool VLAN10_POOL
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
exit

ip dhcp pool VLAN20_POOL
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
exit

! 4. Define Extended ACLs (Isolate VLANs & restrict HTTP to VLAN 10)
ip access-list extended VLAN10_BLOCK
 deny ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255
 permit ip any any
exit

ip access-list extended VLAN20_BLOCK
 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
 permit ip any any
exit

ip access-list extended WEB_ACCESS
 permit tcp 192.168.10.0 0.0.0.255 host 192.168.30.2 eq 80
 deny tcp any host 192.168.30.2 eq 80
 permit ip any any
exit

! 5. Apply ACLs to interfaces
interface GigabitEthernet0/0.10
 ip access-group VLAN10_BLOCK in
exit

interface GigabitEthernet0/0.20
 ip access-group VLAN20_BLOCK in
exit

interface GigabitEthernet0/1
 ip access-group WEB_ACCESS out
exit

end
write memory
```

## Verification
- `show vlan brief` / `show interfaces trunk` — Verified VLAN port assignments and trunk status on the switch.
- `show ip dhcp binding` / `show access-lists` — Verified dynamic IP leases and ACL hit counts on the router.
- Confirmed intra-VLAN `ping` succeeds, inter-VLAN `ping` fails, and only VLAN 10 hosts can load `http://192.168.30.2`.
