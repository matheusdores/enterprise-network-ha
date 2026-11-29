# Diagrama da topologia atual — WAN + HQ

![Enterprise Network HA — WAN e HQ](../assets/topology-current.svg)

## Endereçamento

| Segmento | Prefixo | Observação |
|---|---|---|
| ISP-01 ↔ EDGE-01 | 10.250.0.0/30 | ISP .1 / EDGE .2 |
| ISP-01 ↔ EDGE-02 | 10.250.0.4/30 | ISP .5 / EDGE .6 |
| ISP-02 ↔ EDGE-01 | 10.250.0.8/30 | ISP .9 / EDGE .10 |
| ISP-02 ↔ EDGE-02 | 10.250.0.12/30 | ISP .13 / EDGE .14 |
| CORE ↔ EDGE-01 | 10.255.0.0/30 | CORE .1 / EDGE .2 |
| CORE ↔ EDGE-02 | 10.255.0.4/30 | CORE .5 / EDGE .6 |
| HQ USERS | 10.10.20.0/24 | GW 10.10.20.1 |
| HQ SERVERS | 10.10.30.0/24 | GW 10.10.30.1 |

## Interfaces
- ISP-01 e1/0 ↔ EDGE-01 e1/1; ISP-01 e1/1 ↔ EDGE-02 e1/1.
- ISP-02 e1/0 ↔ EDGE-01 e1/0; ISP-02 e1/1 ↔ EDGE-02 e1/0.
- EDGE-01 e1/2 ↔ CORE e0/1; EDGE-02 e1/2 ↔ CORE e0/2.
- CORE e0/0 ↔ R5 e0/0 (trunk); R5 e0/1 ↔ VPC; R5 e0/2 ↔ Linux.
- BR01 aparece apenas como expansão futura, sem enlaces configurados.
