# Topologia oficial atual — WAN + HQ

Este diagrama segue o desenho enviado pelo responsável pelo laboratório. Não inclui BR01.

![Topologia WAN e HQ](../assets/topology-current.svg)

## Conexões físicas

| Origem | Porta | Destino | Porta |
|---|---|---|---|
| ISP-01 | e1/0 | EDGE-01 | e1/1 |
| ISP-01 | e1/1 | EDGE-02 | e1/1 |
| ISP-02 | e1/0 | EDGE-01 | e1/0 |
| ISP-02 | e1/1 | EDGE-02 | e1/0 |
| EDGE-01 | e1/2 | CORE | e0/1 |
| EDGE-02 | e1/2 | CORE | e0/2 |
| CORE | e0/0 | R5 | e0/0 |
| R5 | e0/1 | VPC | eth0 |
| R5 | e0/2 | Linux | e0 |

## Endereçamento WAN e trânsito

| Link | IP da primeira ponta | IP da segunda ponta | Prefixo |
|---|---|---|---|
| ISP-01 e1/0 ↔ EDGE-01 e1/1 | 10.250.0.1/30 | 10.250.0.2/30 | 10.250.0.0/30 |
| ISP-01 e1/1 ↔ EDGE-02 e1/1 | 10.250.0.5/30 | 10.250.0.6/30 | 10.250.0.4/30 |
| ISP-02 e1/0 ↔ EDGE-01 e1/0 | 10.250.0.9/30 | 10.250.0.10/30 | 10.250.0.8/30 |
| ISP-02 e1/1 ↔ EDGE-02 e1/0 | 10.250.0.13/30 | 10.250.0.14/30 | 10.250.0.12/30 |
| EDGE-01 e1/2 ↔ CORE e0/1 | 10.255.0.2/30 | 10.255.0.1/30 | 10.255.0.0/30 |
| EDGE-02 e1/2 ↔ CORE e0/2 | 10.255.0.6/30 | 10.255.0.5/30 | 10.255.0.4/30 |

## LAN HQ

| Segmento | VLAN | Prefixo | Gateway |
|---|---:|---|---|
| USERS (VPC) | 20 | 10.10.20.0/24 | 10.10.20.1 |
| SERVERS (Linux) | 30 | 10.10.30.0/24 | 10.10.30.1 |

- CORE e0/0 ↔ R5 e0/0: trunk 802.1Q para VLANs 20 e 30.
- R5 e0/1 ↔ VPC eth0: access VLAN 20.
- R5 e0/2 ↔ Linux e0: access VLAN 30.

## Protocolos

- OSPF 10, área 0, entre CORE e EDGE-01/EDGE-02.
- eBGP AS 65010 nos EDGE, com ISP-01 AS 65001 e ISP-02 AS 65002.
- DHCP das VLANs 20 e 30 configurado no CORE.

## Expansão futura

BR01 ainda não está conectado nem configurado. Não atribuir endereços ou interfaces ao BR01 neste diagrama.
