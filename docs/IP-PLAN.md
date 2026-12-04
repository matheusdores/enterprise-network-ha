# Plano de endereçamento IP

**Revisão:** 04/12/2026.

## WAN ponto a ponto

| Link | Rede | Lado ISP | Lado MikroTik |
|---|---|---|---|
| ISP-01 ↔ MT-EDGE-01 | 10.250.0.0/30 | 10.250.0.1 | ether2: 10.250.0.2/30 |
| ISP-01 ↔ MT-EDGE-02 | 10.250.0.4/30 | 10.250.0.5 | ether2: 10.250.0.6/30 |
| ISP-02 ↔ MT-EDGE-01 | 10.250.0.8/30 | 10.250.0.9 | ether1: 10.250.0.10/30 |
| ISP-02 ↔ MT-EDGE-02 | 10.250.0.12/30 | 10.250.0.13 | ether1: 10.250.0.14/30 |
| ISP-02 ↔ MT-CORE | 10.250.0.16/30 | 10.250.0.17 | ether1: 10.250.0.18/30 |

## LANs

| Nome | VLAN | Rede | Gateway | Observação |
|---|---:|---|---|---|
| USERS | 20 | 10.10.20.0/24 | 10.10.20.1 | MT-CORE |
| SERVERS | 30 | 10.10.30.0/24 | 10.10.30.1 | MT-CORE |
| LAN-HQ | 10 (R10) | 10.20.0.0/30 | 10.20.0.1 previsto | Confirmar port1 FortiGate |

Pools DHCP registrados no MT-CORE: USERS 10.10.20.100–10.10.20.200; SERVERS 10.10.30.100–10.10.30.200. DNS: 1.1.1.1 e 8.8.8.8. A rede /30 suporta somente dois endereços utilizáveis.

## Trânsito do ensaio IPsec

| Equipamento | Interface | IP |
|---|---|---|
| MT-EDGE-01 | ether3 | 192.168.100.10/24 |
| FortiGate | port2 | 192.168.100.2/24 |

Rede 192.168.100.0/24. Confirmar o meio físico/lógico no canvas do EVE-NG.

## ASNs e Router IDs

| Equipamento | ASN | Router ID |
|---|---:|---|
| ISP-01 | 65001 | 10.255.255.101 |
| ISP-02 | 65002 | 10.255.255.102 |
| MT-EDGE-01 | 65010 | 10.255.255.2 |
| MT-EDGE-02 | 65010 | 10.255.255.3 |
| MT-CORE | 65020 | 10.255.255.1 |

## Prefixos de laboratório anteriormente observados

| Prefixo | Origem observada | Observação |
|---|---|---|
| 192.0.2.0/24 | ISP-01 e ISP-02 | TEST-NET |
| 198.51.100.0/24 | ISP-01 | TEST-NET |
| 203.0.113.0/24 | ISP-02 | TEST-NET |

São prefixos reservados para documentação, não endereços públicos reais. Não adicionar redes planejadas de filiais/VPN sem configuração confirmada.