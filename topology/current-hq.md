# Topologia oficial atual — WAN + HQ

Atualizada em 03/12/2026 conforme o diagrama mais recente do laboratório. R5 e R10 são switches Layer 2. EDGE-01, EDGE-02 e CORE são MikroTik CHR RouterOS 7.7.

## Diagrama

![Topologia WAN e HQ](../assets/topology-current.svg)

## Conexões físicas

| Origem | Porta | Destino | Porta |
|---|---|---|---|
| ISP-01 | Ethernet1/0 | MT-EDGE-01 | ether2 |
| ISP-01 | Ethernet1/1 | MT-EDGE-02 | ether2 |
| ISP-02 | Ethernet1/0 | MT-EDGE-01 | ether1 |
| ISP-02 | Ethernet1/1 | MT-EDGE-02 | ether1 |
| ISP-02 | Ethernet1/2 | MT-CORE | ether1 |
| MT-EDGE-01 | ether3 | Cloud/Internet | — |
| MT-CORE | ether2 | R5 | Ethernet0/0 |
| R5 | Ethernet0/1 | VPC USERS | eth0 |
| R5 | Ethernet0/2 | Linux SERVERS | eth0 |
| Cloud/Internet | — | FortiGate | port2 |
| FortiGate | port1 | R10 | Ethernet0/0 |
| R10 | Ethernet0/1 | VPC HQ | eth0 |

## Endereçamento WAN

| Link | Ponta A | Ponta B | Prefixo |
|---|---|---|---|
| ISP-01 E1/0 ↔ EDGE-01 ether2 | 10.250.0.1/30 | 10.250.0.2/30 | 10.250.0.0/30 |
| ISP-01 E1/1 ↔ EDGE-02 ether2 | 10.250.0.5/30 | 10.250.0.6/30 | 10.250.0.4/30 |
| ISP-02 E1/0 ↔ EDGE-01 ether1 | 10.250.0.9/30 | 10.250.0.10/30 | 10.250.0.8/30 |
| ISP-02 E1/1 ↔ EDGE-02 ether1 | 10.250.0.13/30 | 10.250.0.14/30 | 10.250.0.12/30 |
| ISP-02 E1/2 ↔ CORE ether1 | 10.250.0.17/30 | 10.250.0.18/30 | 10.250.0.16/30 |

## BGP

| Equipamento | ASN | Router ID |
|---|---:|---|
| ISP-01 | 65001 | 10.255.255.101 |
| ISP-02 | 65002 | 10.255.255.102 |
| MT-EDGE-01 | 65010 | 10.255.255.2 |
| MT-EDGE-02 | 65010 | 10.255.255.3 |
| MT-CORE | 65020 | 10.255.255.1 |

Vizinhanças eBGP previstas: ISP-01 com os dois EDGE; ISP-02 com os dois EDGE e com CORE. A confirmação final de estado Established e dos prefixos recebidos/anunciados deve ser anexada com saídas CLI.

## LAN USERS/SERVERS

| Segmento | VLAN | Prefixo | Gateway |
|---|---:|---|---|
| USERS (VPC) | 20 | 10.10.20.0/24 | 10.10.20.1 |
| SERVERS (Linux) | 30 | 10.10.30.0/24 | 10.10.30.1 |

- MT-CORE ether2 ↔ R5 Ethernet0/0: trunk 802.1Q para VLANs 20 e 30.
- R5 Ethernet0/1 ↔ VPC USERS: access VLAN 20.
- R5 Ethernet0/2 ↔ Linux: access VLAN 30.
- DHCP das VLANs 20 e 30 configurado no MT-CORE.
- R5 é exclusivamente Layer 2.

## LAN-HQ / FortiGate

- Cloud/Internet ↔ FortiGate port2.
- FortiGate port1 ↔ R10 Ethernet0/0.
- R10 Ethernet0/1 ↔ VPC-HQ.
- R10 é exclusivamente Layer 2.
- Rede identificada no desenho: 10.20.0.0/30.
- Endereço de port1 previsto: 10.20.0.1/30.
- Port2 e rota default dependem da rede Cloud/Internet do EVE-NG e ainda não estão especificados.

A rede /30 atende o FortiGate e um host. Para mais estações, planejar uma sub-rede maior.

## Observações

- O CORE não possui enlace direto com os EDGE nesta topologia; seu vizinho BGP é ISP-02.
- Os antigos enlaces OSPF 10.255.0.0/30 e 10.255.0.4/30 pertencem ao desenho anterior e foram removidos desta topologia.
- IPsec para FortiGate está fora do escopo atual.
- BR01 e o cenário Palo Alto não fazem parte deste diagrama.
