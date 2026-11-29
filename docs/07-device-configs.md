# Configurações registradas — HQ

> São blocos conhecidos/aplicados durante a sessão. Não são backups integrais. Preserve as políticas existentes e valide diferenças com `show running-config` antes de colar em outro equipamento.

## CORE (IOL L3 IOS 15.4(2)T)

```cisco
hostname CORE
ip routing
interface Ethernet0/0
 description TRUNK-TO-R5
 no ip address
 no shutdown
interface Ethernet0/0.20
 encapsulation dot1Q 20
 description GATEWAY-USERS
 ip address 10.10.20.1 255.255.255.0
interface Ethernet0/0.30
 encapsulation dot1Q 30
 description GATEWAY-SERVERS
 ip address 10.10.30.1 255.255.255.0
interface Ethernet0/1
 description P2P-EDGE-01
 ip address 10.255.0.1 255.255.255.252
 no shutdown
interface Ethernet0/2
 description P2P-EDGE-02
 ip address 10.255.0.5 255.255.255.252
 no shutdown
service dhcp
ip dhcp excluded-address 10.10.20.1 10.10.20.20
ip dhcp excluded-address 10.10.30.1 10.10.30.20
ip dhcp pool VLAN20-USERS
 network 10.10.20.0 255.255.255.0
 default-router 10.10.20.1
 dns-server 1.1.1.1 8.8.8.8
 domain-name lab.local
ip dhcp pool VLAN30-SERVERS
 network 10.10.30.0 255.255.255.0
 default-router 10.10.30.1
 dns-server 1.1.1.1 8.8.8.8
 domain-name lab.local
router ospf 10
 router-id 10.255.255.1
 network 10.255.0.0 0.0.0.3 area 0
 network 10.255.0.4 0.0.0.3 area 0
 network 10.10.20.0 0.0.0.255 area 0
 network 10.10.30.0 0.0.0.255 area 0
```

## R5 (IOSvL2)

```cisco
hostname R5
vlan 20
 name USERS
vlan 30
 name SERVERS
interface Ethernet0/0
 description TRUNK-TO-CORE
 switchport mode trunk
 switchport trunk allowed vlan 20,30
 no shutdown
interface Ethernet0/1
 description VPC-USERS
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
 no shutdown
interface Ethernet0/2
 description LINUX-SERVERS
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
 no shutdown
```

## EDGE-01 (trechos confirmados)

```cisco
interface Ethernet1/2
 description P2P-CORE
 ip address 10.255.0.2 255.255.255.252
 no shutdown
router ospf 10
 router-id 10.255.255.2
 network 10.255.0.0 0.0.0.3 area 0
router bgp 65010
 network 10.10.20.0 mask 255.255.255.0
 network 10.10.30.0 mask 255.255.255.0
 neighbor 10.250.0.1 remote-as 65001
 neighbor 10.250.0.1 prefix-list WAN-OUT out
 neighbor 10.250.0.1 route-map LP-ISP1 in
 neighbor 10.250.0.9 remote-as 65002
 neighbor 10.250.0.9 prefix-list WAN-OUT out
 neighbor 10.250.0.9 route-map LP-ISP2 in
ip prefix-list WAN-OUT permit 10.10.20.0/24
ip prefix-list WAN-OUT permit 10.10.30.0/24
```

## EDGE-02 (trechos confirmados)

```cisco
interface Ethernet1/2
 description P2P-CORE
 ip address 10.255.0.6 255.255.255.252
 no shutdown
router ospf 10
 router-id 10.255.255.3
 network 10.255.0.4 0.0.0.3 area 0
router bgp 65010
 network 10.10.20.0 mask 255.255.255.0
 network 10.10.30.0 mask 255.255.255.0
 neighbor 10.250.0.5 remote-as 65001
 neighbor 10.250.0.5 route-map LP-ISP1 in
 neighbor 10.250.0.5 route-map PREPEND-EDGE02 out
 neighbor 10.250.0.13 remote-as 65002
 neighbor 10.250.0.13 route-map LP-ISP2 in
 neighbor 10.250.0.13 route-map PREPEND-EDGE02 out
```

## ISPs

As interfaces eBGP e redes de serviço estão documentadas em [06-current-state.md](06-current-state.md). A configuração integral de ISP-01/ISP-02 não foi fornecida nesta etapa; não inventar blocos de configuração.
