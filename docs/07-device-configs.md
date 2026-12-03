# Configurações registradas — WAN + HQ

**Atualização:** 03/12/2026.

> Os blocos abaixo representam a configuração-base montada para a topologia atual. Não são exports integrais. Antes de reaplicar em outro laboratório, comparar com a configuração em execução. Não inserir senhas, tokens, chaves privadas ou certificados.

## 1. ISP-01 — Cisco IOSv

Portas: Ethernet1/0 para MT-EDGE-01 ether2; Ethernet1/1 para MT-EDGE-02 ether2.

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

## 2. ISP-02 — Cisco IOSv

Portas: Ethernet1/0 para MT-EDGE-01 ether1; Ethernet1/1 para MT-EDGE-02 ether1; Ethernet1/2 para MT-CORE ether1.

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

## 3. MT-EDGE-01 — MikroTik CHR RouterOS 7.7

Portas: ether1 ↔ ISP-02 Ethernet1/0; ether2 ↔ ISP-01 Ethernet1/0; ether3 ↔ Cloud/Internet (endereçamento externo não documentado).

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

## 4. MT-EDGE-02 — MikroTik CHR RouterOS 7.7

Portas: ether1 ↔ ISP-02 Ethernet1/1; ether2 ↔ ISP-01 Ethernet1/1.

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

## 5. MT-CORE — MikroTik CHR RouterOS 7.7

Portas: ether1 ↔ ISP-02 Ethernet1/2; ether2 ↔ R5 Ethernet0/0.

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

/ip firewall address-list
add list=CORE-NETWORKS address=10.10.20.0/24
add list=CORE-NETWORKS address=10.10.30.0/24

/routing/bgp/template
add name=CORE-BGP as=65020 router-id=10.255.255.1

/routing/bgp/connection
add name=BGP-ISP02 templates=CORE-BGP remote.address=10.250.0.17 remote.as=65002 local.role=ebgp
```

**Atenção VLAN:** o bridge foi criado sem habilitar `vlan-filtering=yes`. Antes de habilitar filtragem, configurar e conferir `/interface bridge vlan`, incluindo a bridge (CPU/untagged ou tagged conforme o desenho) e ether2 como trunk tagged para VLANs 20 e 30. Não ativar filtragem sem essa etapa.

**Atenção BGP:** a address-list CORE-NETWORKS foi criada para ser referenciada na exportação BGP, mas o anúncio dos prefixos e os filtros de entrada/saída ainda precisam ser conferidos. Não considerar as redes anunciadas só pela existência da address-list.

## 6. R5 — Cisco IOSvL2

R5 é switch Layer 2. E0/0 é trunk para MT-CORE; E0/1 é access para VPC USERS; E0/2 é access para Linux SERVERS.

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

## 7. R10 — Cisco IOSvL2

R10 é switch Layer 2. E0/0 conecta ao FortiGate port1; E0/1 conecta à VPC-HQ. Não configurar IP de gateway, roteamento ou DHCP no switch.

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

## 8. FortiGate — configuração parcial do HQ

O diagrama indica port2 para Cloud/Internet e port1 para R10. O segmento LAN-HQ está identificado como 10.20.0.0/30. Bloco de port1 proposto na sessão:

```fortios
config system interface
    edit "port1"
        set alias "LINK-R10"
        set ip 10.20.0.1 255.255.255.252
        set allowaccess ping https ssh
    next
end
```

A configuração de port2, gateway WAN, NAT, DHCP e políticas não está documentada porque depende do endereçamento entregue pelo Cloud/Internet e das decisões de segurança do cenário.

## 9. Comandos de validação

### Cisco IOSv
```cisco
show ip interface brief
show ip bgp summary
show ip route
```

### MikroTik RouterOS 7.7
```routeros
/interface ethernet print
/ip address print
/ping 10.250.0.17
/routing/bgp/session/print
```

No EDGE, testar os dois endereços de ISP correspondentes. No CORE, testar 10.250.0.17.

### Switches IOSvL2
```cisco
show vlan brief
show interfaces trunk
show interfaces status
show mac address-table
```

### FortiGate
```fortios
get system interface
get router info routing-table all
```

## 10. Itens não incluídos

- Configuração de IPsec, deliberadamente fora do escopo atual.
- Políticas finais de anúncios BGP, filtros e preferência de caminhos.
- Configuração externa da ether3 do EDGE-01 e port2 do FortiGate.
- Configuração completa de NAT, políticas e DHCP do FortiGate.
- Configuração final de bridge VLAN filtering do MT-CORE.
- Configurações de BR01, Palo Alto, HA e balanceamento.
