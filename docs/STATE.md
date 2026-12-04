# Estado atual da rede

**Revisão:** 04/12/2026. Referência consolidada para WAN + HQ. Itens não confirmados permanecem pendentes.

## Equipamentos

| Equipamento | Plataforma | Papel | ASN |
|---|---|---|---:|
| ISP-01 | Cisco IOSv | Provedor WAN 1 | 65001 |
| ISP-02 | Cisco IOSv | Provedor WAN 2 | 65002 |
| MT-EDGE-01 | MikroTik CHR RouterOS 7.7 | Borda | 65010 |
| MT-EDGE-02 | MikroTik CHR RouterOS 7.7 | Borda | 65010 |
| MT-CORE | MikroTik CHR RouterOS 7.7 | Core e gateways VLAN | 65020 |
| R5 | Cisco IOSvL2 | Switch L2 USERS/SERVERS | — |
| R10 | Cisco IOSvL2 | Switch L2 LAN-HQ | — |
| FortiGate | FortiOS 7.6.3 build 3510 no ensaio atual | Firewall / ensaio IPsec | — |

## Ligações WAN

| Origem | Interface | Destino | Interface | Rede |
|---|---|---|---|---|
| ISP-01 | Ethernet1/0 | MT-EDGE-01 | ether2 | 10.250.0.0/30 |
| ISP-01 | Ethernet1/1 | MT-EDGE-02 | ether2 | 10.250.0.4/30 |
| ISP-02 | Ethernet1/0 | MT-EDGE-01 | ether1 | 10.250.0.8/30 |
| ISP-02 | Ethernet1/1 | MT-EDGE-02 | ether1 | 10.250.0.12/30 |
| ISP-02 | Ethernet1/2 | MT-CORE | ether1 | 10.250.0.16/30 |

## Ligações LAN

| Origem | Interface | Destino | Interface | Função |
|---|---|---|---|---|
| MT-CORE | ether2 | R5 | Ethernet0/0 | Trunk VLAN 20 e 30 |
| R5 | Ethernet0/1 | VPC USERS | eth0 | Access VLAN 20 |
| R5 | Ethernet0/2 | Linux SERVERS | eth0 | Access VLAN 30 |
| FortiGate | port1 | R10 | Ethernet0/0 | LAN-HQ |
| R10 | Ethernet0/1 | VPC-HQ | eth0 | Host LAN-HQ |

R5 e R10 são switches Layer 2. Não atribuir a eles roteamento inter-VLAN.

## Transit e ensaio IPsec

O diagrama anterior registra MT-EDGE-01 ether3 e FortiGate port2 ligados ao Cloud/Internet. No ensaio IPsec, foi informado segmento compartilhado com MT-EDGE-01 ether3 = 192.168.100.10/24 e FortiGate port2 = 192.168.100.2/24. Confirmar se esse segmento é o Cloud comum, uma bridge dedicada ou ligação adicional. A VPN não estava estabelecida na última validação.

## BGP

ASNs: ISP-01 65001; ISP-02 65002; EDGE-01/02 65010; CORE 65020. Vizinhanças eBGP previstas: ISP-01 com os dois EDGE; ISP-02 com os dois EDGE e CORE. Configuração-base em [CONFIGS.md](CONFIGS.md). Falta evidência CLI final para marcar todas as sessões como Established e confirmar anúncios.

## OSPF

OSPF aparece em diagrama/documentação anterior, com área 0 e enlaces 10.255.0.0/30 e 10.255.0.4/30. Os dados mais recentes não comprovam OSPF ativo na topologia atual. Estado: **não confirmado**. Coletar no MikroTik:

```routeros
/routing ospf instance print detail
/routing ospf area print detail
/routing ospf interface-template print detail
```

Não documentar OSPF como operacional antes dessas evidências.

## LAN USERS/SERVERS

| VLAN | Nome | Rede | Gateway |
|---:|---|---|---|
| 20 | USERS | 10.10.20.0/24 | 10.10.20.1 |
| 30 | SERVERS | 10.10.30.0/24 | 10.10.30.1 |

Os gateways e pools DHCP constam da configuração-base do MT-CORE. Verificar VLAN filtering no bridge antes de considerar implementação fechada.

## LAN-HQ

Rede informada: 10.20.0.0/30. O endereço 10.20.0.1 foi proposto para FortiGate port1; confirmar por CLI.

## Fora do escopo implementado

Filiais, Palo Alto, HA de firewall, HAProxy e acesso remoto VPN são expansões futuras, não funcionalidades comprovadas.