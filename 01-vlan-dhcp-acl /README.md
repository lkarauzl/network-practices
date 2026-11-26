# Lab 01: VLAN, Router-on-a-Stick, DHCP & Extended ACL

![Topoloji](topology.png)

## Amaç
İki farklı VLAN oluşturup Router üzerinden otomatik IP dağıtımı yapmak, ağa bir Web Server ekleyip Extended ACL ile erişim kısıtlamaları uygulamak.

## IP Planı
| Ağ / Cihaz | VLAN | Ağ Adresi | Gateway |
| :--- | :---: | :--- | :--- |
| Grup 1 (PC1, PC2) | VLAN 10 | 192.168.10.0/24 | 192.168.10.1 |
| Grup 2 (PC3, PC4) | VLAN 20 | 192.168.20.0/24 | 192.168.20.1 |
| Web Server | - | 192.168.30.2/24 | 192.168.30.1 |

## Yapılan İşlemler
- **Switch:** VLAN 10 ve VLAN 20 oluşturuldu, erişim portları atandı, router bağlantısı `trunk` yapıldı.
- **Router-on-a-Stick:** `g0/0.10` ve `g0/0.20` subinterface'leri `dot1Q` encapsulation ile yapılandırıldı.
- **DHCP:** Her VLAN için ayrı `ip dhcp pool` tanımlandı ve gateway IP'leri hariç tutuldu.
- **Güvenlik (Extended ACL):**
  - VLAN 10 ve VLAN 20 arası trafik engellendi.
  - Web Server'a (TCP Port 80) sadece VLAN 10'un erişmesine izin verildi.