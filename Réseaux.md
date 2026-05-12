# Addressage
## Vlan
Gateway 10.1.VLAN.254
- 10.1.10.0/24 => IT
- 10.1.20.0/24 => PROD
- 10.1.30.0/24 => DMZ
- 10.1.40.0/24 => R&D
- 10.1.100.0/24 => GUEST
# Configuration
## Configuration du router RT-01
- hostname RT-01
- ip domain name formation.lab
- ip route 0.0.0.0 0.0.0.0 10.100.0.1
- ip route 10.1.0.0 255.255.0.0 10.1.1.1
- interface F0/0
  - ip address 10.100.0.1 255.255.255.0
  - ip nat outside
- interface F0/1
  - ip address 10.1.1.254 255.255.255.0
  - ip nat inside
- ip nat inside source list 1 interface FastEthernet0/0 overload
- ip nat inside source static tcp 10.1.1.254 80 192.168.137.204 80 extendable
- access-list 1 permit 10.1.0.0 0.0.255.255

## Configuration du switch layer 3
- hostname CSW-01
- ip domain name formation.lab
- ip routing
- interface F0/1
  - no switchport
  - ip address 10.1.1.1 255.255.255.0
- interface Vlan10
  - ip address 10.1.10.254 255.255.255.0
- interface Vlan20
  - ip address 10.1.20.254 255.255.255.0
- interface Vlan30
  - ip address 10.1.30.254 255.255.255.0
- interface Vlan40
  - ip address 10.1.40.254 255.255.255.0
- interface Vlan100
  - ip address 10.1.100.254 255.255.255.0
ip route 0.0.0.0 0.0.0.0 10.1.1.254
## Configuration des switchs
- hostname SW-XX
- ip domain name formation.lab
