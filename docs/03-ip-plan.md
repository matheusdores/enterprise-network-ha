# 03 — Plano de endereçamento IPv4

**Revisão:** 03/12/2026. Esta revisão separa o plano de endereçamento atual WAN + HQ do baseline de expansões futuras.

## 1. WAN — enlaces ponto a ponto implementados

| Link | Prefixo | Ponta A | Ponta B |
|---|---|---|---|
| ISP-01 E1/0 — MT-EDGE-01 ether2 | 10.250.0.0/30 | ISP-01: 10.250.0.1 | EDGE-01: 10.250.0.2 |
| ISP-01 E1/1 — MT-EDGE-02 ether2 | 10.250.0.4/30 | ISP-01: 10.250.0.5 | EDGE-02: 10.250.0.6 |
| ISP-02 E1/0 — MT-EDGE-01 ether1 | 10.250.0.8/30 | ISP-02: 10.250.0.9 | EDGE-01: 10.250.0.10 |
| ISP-02 E1/1 — MT-EDGE-02 ether1 | 10.250.0.12/30 | ISP-02: 10.250.0.13 | EDGE-02: 10.250.0.14 |
| ISP-02 E1/2 — MT-CORE ether1 | 10.250.0.16/30 | ISP-02: 10.250.0.17 | CORE: 10.250.0.18 |

## 2. ASNs e Router IDs

| Equipamento | ASN | Router ID |
|---|---:|---|
| ISP-01 | 65001 | 10.255.255.101 |
| ISP-02 | 65002 | 10.255.255.102 |
| MT-EDGE-01 | 65010 | 10.255.255.2 |
| MT-EDGE-02 | 65010 | 10.255.255.3 |
| MT-CORE | 65020 | 10.255.255.1 |

## 3. LAN atual — USERS/SERVERS

| VLAN | Nome | Prefixo | Gateway |
|---:|---|---|---|
| 20 | USERS | 10.10.20.0/24 | 10.10.20.1 |
| 30 | SERVERS | 10.10.30.0/24 | 10.10.30.1 |

DHCP no MT-CORE:
- VLAN 20: 10.10.20.100–10.10.20.200.
- VLAN 30: 10.10.30.100–10.10.30.200.
- DNS: 1.1.1.1 e 8.8.8.8.

## 4. LAN-HQ / FortiGate

| Segmento | Prefixo | Gateway previsto |
|---|---|---|
| FortiGate port1 — R10 — VPC-HQ | 10.20.0.0/30 | FortiGate: 10.20.0.1 |

A rede /30 oferece dois endereços utilizáveis: um para o FortiGate e outro para a VPC-HQ. R10 é switch Layer 2 e não recebe endereço de gateway nesse segmento. O DHCP da LAN-HQ ainda não está documentado como configurado.

## 5. Blocos reservados para expansão futura

| Domínio | Prefixo reservado |
|---|---|
| HQ (planejamento geral) | 10.10.0.0/16 |
| BRANCH-01 | 10.20.0.0/16 |
| BRANCH-02 | 10.30.0.0/16 |
| VPN | 10.40.0.0/16 |
| WAN/transit | 10.250.0.0/16 |
| Loopbacks/Router IDs | 10.255.0.0/16 |

**Nota:** o prefixo 10.20.0.0/30 está sendo usado no segmento LAN-HQ conforme o diagrama. A reserva ampla 10.20.0.0/16 para BRANCH-01 deve ser revista antes de implementar a filial para evitar sobreposição.

## 6. VLANs planejadas para expansão

As VLANs abaixo são planejamento, não significam que estejam implantadas na topologia atual.

### HQ
| VLAN | Nome | Prefixo planejado |
|---:|---|---|
| 10 | MANAGEMENT | 10.10.10.0/24 |
| 40 | APPLICATIONS | 10.10.40.0/24 |
| 50 | DMZ | 10.10.50.0/24 |
| 60 | VPN-USERS | 10.10.60.0/24 |
| 70 | NETWORK-SERVICES | 10.10.70.0/24 |
| 80 | SECURITY | 10.10.80.0/24 |

### Filiais
| VLAN | Nome | BRANCH-01 | BRANCH-02 |
|---:|---|---|---|
| 10 | USERS | 10.20.10.0/24 | 10.30.10.0/24 |
| 20 | SERVERS | 10.20.20.0/24 | 10.30.20.0/24 |
| 30 | MANAGEMENT | 10.20.30.0/24 | 10.30.30.0/24 |

## 7. Observações

- O OSPF e os antigos trânsitos 10.255.0.0/30 e 10.255.0.4/30 pertencem à topologia anterior e não devem ser configurados na arquitetura atual.
- A sessão BGP e os anúncios de prefixos devem ser validados separadamente.
- Não inventar endereços para Cloud/Internet, MT-EDGE-01 ether3 ou FortiGate port2 sem consultar a configuração do segmento externo no EVE-NG.
