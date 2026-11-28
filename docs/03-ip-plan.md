# 03 — Plano de endereçamento IPv4 (baseline)

Blocos reservados:
| Domínio | Prefixo |
|---|---|
| HQ | 10.10.0.0/16 |
| BRANCH-01 | 10.20.0.0/16 |
| BRANCH-02 | 10.30.0.0/16 |
| VPN | 10.40.0.0/16 |
| WAN/transit | 10.250.0.0/16 |
| Loopbacks | 10.255.0.0/16 |

## VLANs HQ
| VLAN | Nome | Prefixo |
|---:|---|---|
| 10 | MANAGEMENT | 10.10.10.0/24 |
| 20 | USERS | 10.10.20.0/24 |
| 30 | SERVERS | 10.10.30.0/24 |
| 40 | APPLICATIONS | 10.10.40.0/24 |
| 50 | DMZ | 10.10.50.0/24 |
| 60 | VPN-USERS | 10.10.60.0/24 |
| 70 | NETWORK-SERVICES | 10.10.70.0/24 |
| 80 | SECURITY | 10.10.80.0/24 |

## VLANs das filiais
| VLAN | Nome | BRANCH-01 | BRANCH-02 |
|---:|---|---|---|
| 10 | USERS | 10.20.10.0/24 | 10.30.10.0/24 |
| 20 | SERVERS | 10.20.20.0/24 | 10.30.20.0/24 |
| 30 | MANAGEMENT | 10.20.30.0/24 | 10.30.30.0/24 |

## WAN ponto a ponto — proposta inicial
| Link | Prefixo | Ponta A | Ponta B |
|---|---|---|---|
| ISP-01 — EDGE-01 | 10.250.0.0/30 | .1 | .2 |
| ISP-01 — EDGE-02 | 10.250.0.4/30 | .5 | .6 |
| ISP-02 — EDGE-01 | 10.250.0.8/30 | .9 | .10 |
| ISP-02 — EDGE-02 | 10.250.0.12/30 | .13 | .14 |

## ASNs de laboratório
- ISP-01: 65001
- ISP-02: 65002
- Empresa/HQ: 65010

ASN 65020 permanece reservado, sem uso na primeira fase.

**Atenção:** endereços de trânsito firewall/core e endereços por interface ainda não estão fechados. Não configurar enlaces que não estejam representados na topologia aprovada. Este documento é baseline e será atualizado conforme o diagrama e as interfaces reais do EVE-NG.
