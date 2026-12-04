# Configurações registradas

Os blocos abaixo são configurações-base anteriores, não exports integrais nem garantia de aplicação atual. Compare com o equipamento antes de reaplicar. Segredos foram omitidos.

## ISP-01 — Cisco IOSv

```cisco
hostname ISP-01
interface Ethernet1/0
 description LINK-MT-EDGE-01
 ip address 10.250.0.1 255.255.255.252
 no shutdown
interface Ethernet1/1
 description LINK-MT-EDGE-02
 ip address 10.250.0.5 255.255.255.252
 no shutdown
router bgp 65001
 bgp router-id 10.255.255.101
 neighbor 10.250.0.2 remote-as 65010
 neighbor 10.250.0.6 remote-as 65010
```

## ISP-02 — Cisco IOSv

```cisco
hostname ISP-02
interface Ethernet1/0
 description LINK-MT-EDGE-01
 ip address 10.250.0.9 255.255.255.252
 no shutdown
interface Ethernet1/1
 description LINK-MT-EDGE-02
 ip address 10.250.0.13 255.255.255.252
 no shutdown
interface Ethernet1/2
 description LINK-MT-CORE
 ip address 10.250.0.17 255.255.255.252
 no shutdown
router bgp 65002
 bgp router-id 10.255.255.102
 neighbor 10.250.0.10 remote-as 65010
 neighbor 10.250.0.14 remote-as 65010
 neighbor 10.250.0.18 remote-as 65020
```

## MT-EDGE-01 — RouterOS 7.7

```routeros
/system identity set name=MT-EDGE-01
/ip address
add address=10.250.0.10/30 interface=ether1 comment=LINK-ISP02
add address=10.250.0.2/30 interface=ether2 comment=LINK-ISP01
/routing/bgp/template
add name=EDGE-BGP as=65010 router-id=10.255.255.2
/routing/bgp/connection
add name=BGP-ISP01 templates=EDGE-BGP remote.address=10.250.0.1 remote.as=65001 local.role=ebgp
add name=BGP-ISP02 templates=EDGE-BGP remote.address=10.250.0.9 remote.as=65002 local.role=ebgp
```

## MT-EDGE-02 — RouterOS 7.7

```routeros
/system identity set name=MT-EDGE-02
/ip address
add address=10.250.0.14/30 interface=ether1 comment=LINK-ISP02
add address=10.250.0.6/30 interface=ether2 comment=LINK-ISP01
/routing/bgp/template
add name=EDGE-BGP as=65010 router-id=10.255.255.3
/routing/bgp/connection
add name=BGP-ISP01 templates=EDGE-BGP remote.address=10.250.0.5 remote.as=65001 local.role=ebgp
add name=BGP-ISP02 templates=EDGE-BGP remote.address=10.250.0.13 remote.as=65002 local.role=ebgp
```

## MT-CORE — RouterOS 7.7

```routeros
/system identity set name=MT-CORE
/interface bridge
add name=BR-LAN protocol-mode=rstp
/interface bridge port
add bridge=BR-LAN interface=ether2
/interface vlan
add name=VLAN20-USERS interface=BR-LAN vlan-id=20
add name=VLAN30-SERVERS interface=BR-LAN vlan-id=30
/ip address
add address=10.250.0.18/30 interface=ether1 comment=LINK-ISP02
add address=10.10.20.1/24 interface=VLAN20-USERS comment=GATEWAY-USERS
add address=10.10.30.1/24 interface=VLAN30-SERVERS comment=GATEWAY-SERVERS
/ip pool
add name=POOL-USERS ranges=10.10.20.100-10.10.20.200
add name=POOL-SERVERS ranges=10.10.30.100-10.10.30.200
/ip dhcp-server
add name=DHCP-USERS interface=VLAN20-USERS address-pool=POOL-USERS disabled=no
add name=DHCP-SERVERS interface=VLAN30-SERVERS address-pool=POOL-SERVERS disabled=no
/ip dhcp-server network
add address=10.10.20.0/24 gateway=10.10.20.1 dns-server=1.1.1.1,8.8.8.8
add address=10.10.30.0/24 gateway=10.10.30.1 dns-server=1.1.1.1,8.8.8.8
/routing/bgp/template
add name=CORE-BGP as=65020 router-id=10.255.255.1
/routing/bgp/connection
add name=BGP-ISP02 templates=CORE-BGP remote.address=10.250.0.17 remote.as=65002 local.role=ebgp
```

Não habilitar vlan-filtering=yes sem configurar e validar /interface bridge vlan.

## R5 — Cisco IOSvL2

```cisco
hostname R5
vlan 20
 name USERS
vlan 30
 name SERVERS
interface Ethernet0/0
 description TRUNK-MT-CORE
 switchport mode trunk
 switchport trunk allowed vlan 20,30
 no shutdown
interface Ethernet0/1
 description PC-USERS
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
 no shutdown
interface Ethernet0/2
 description LINUX-SERVER
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
 no shutdown
```

## R10 — Cisco IOSvL2

```cisco
hostname R10
vlan 10
 name LAN-HQ
interface Ethernet0/0
 description LINK-FORTIGATE-PORT1
 switchport mode access
 switchport access vlan 10
 no shutdown
interface Ethernet0/1
 description PC-HQ
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 no shutdown
```

## FortiGate — LAN-HQ (bloco proposto; confirmar no equipamento)

```fortios
config system interface
    edit "port1"
        set alias "LINK-R10"
        set ip 10.20.0.1 255.255.255.252
        set allowaccess ping https ssh
    next
end
```

Port2 e gateway WAN dependem do segmento Cloud/Internet. IPsec ainda não foi validado; PSK omitida. DES é somente para laboratório.