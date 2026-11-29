# Estado atual — WAN + HQ

Atualizado em 2026-11-29. Registro baseado nas configurações e saídas compartilhadas. Os trechos abaixo não substituem exports integrais de running-config.

## Topologia

```mermaid
flowchart TB
 I1["ISP-01 · AS65001"] --- E1["EDGE-01 · AS65010"]
 I1 --- E2["EDGE-02 · AS65010"]
 I2["ISP-02 · AS65002"] --- E1
 I2 --- E2
 E1 ---|"e1/2 · 10.255.0.2/30 ↔ e0/1 · .1"| C["CORE · L3 · OSPF 10"]
 E2 ---|"e1/2 · 10.255.0.6/30 ↔ e0/2 · .5"| C
 C ---|"e0/0 trunk 802.1Q"| R["R5 · L2"]
 R ---|"e0/1 · VLAN 20"| PC["VPC · USERS"]
 R ---|"e0/2 · VLAN 30"| L["Linux · SERVERS"]
 BR["BR01 · planejado"]:::planned
 classDef planned stroke-dasharray:5 5,fill:#fff7ed,stroke:#c2410c
```

## WAN — eBGP

| Link | IP A | IP B | Rede |
|---|---|---|---|
| ISP-01 e1/0 ↔ EDGE-01 e1/1 | 10.250.0.1 | 10.250.0.2 | 10.250.0.0/30 |
| ISP-01 e1/1 ↔ EDGE-02 e1/1 | 10.250.0.5 | 10.250.0.6 | 10.250.0.4/30 |
| ISP-02 e1/0 ↔ EDGE-01 e1/0 | 10.250.0.9 | 10.250.0.10 | 10.250.0.8/30 |
| ISP-02 e1/1 ↔ EDGE-02 e1/0 | 10.250.0.13 | 10.250.0.14 | 10.250.0.12/30 |

ASNs: ISP-01 65001; ISP-02 65002; empresa/EDGE 65010. Redes simuladas informadas: 192.0.2.0/24 (ISP-01), 203.0.113.0/24 (ISP-02).

## HQ — trânsito CORE/EDGE

| Link | Interface | Endereço |
|---|---|---|
| CORE ↔ EDGE-01 | CORE e0/1 | 10.255.0.1/30 |
| | EDGE-01 e1/2 | 10.255.0.2/30 |
| CORE ↔ EDGE-02 | CORE e0/2 | 10.255.0.5/30 |
| | EDGE-02 e1/2 | 10.255.0.6/30 |

CORE e0/0 ↔ R5 e0/0: trunk 802.1Q.

## LAN HQ

| VLAN | Nome | Prefixo | Gateway |
|---:|---|---|---|
| 20 | USERS | 10.10.20.0/24 | 10.10.20.1 |
| 30 | SERVERS | 10.10.30.0/24 | 10.10.30.1 |

CORE usa subinterfaces e0/0.20 (dot1Q 20) e e0/0.30 (dot1Q 30). R5 e0/1 é access VLAN 20; R5 e0/2 é access VLAN 30. VPC recebeu via DHCP 10.10.20.21/24; gateway 10.10.20.1; DNS 1.1.1.1 e 8.8.8.8. Pools DHCP para ambas as VLANs; endereços .1 a .20 excluídos.

## OSPF interno

Processo 10, área 0. Router IDs: CORE 10.255.255.1; EDGE-01 10.255.255.2; EDGE-02 10.255.255.3. Redes de trânsito 10.255.0.0/30 e 10.255.0.4/30; redes LAN 10.10.20.0/24 e 10.10.30.0/24. Vizinhanças CORE–EDGE reportadas como FULL; ambos EDGE aprenderam as duas redes LAN por OSPF.

## BGP — anúncio HQ

AS 65010 nos dois EDGE. Prefixos HQ configurados para anúncio: 10.10.20.0/24 e 10.10.30.0/24. No EDGE-01, prefix-list WAN-OUT aplicada outbound aos vizinhos 10.250.0.1 e 10.250.0.9. No EDGE-02, route-map PREPEND-EDGE02 aplicada outbound aos vizinhos 10.250.0.5 e 10.250.0.13. Usuário confirmou validação dos anúncios como OK. Rota fictícia 200.10.10.0/24 foi retirada na atualização.

## BR01

Ainda não implementado. Não há endereços ou interfaces aplicados. Qualquer endereçamento futuro deve ser tratado como proposta até ser configurado e validado.

## Pendências para backup definitivo

- Exportar `show running-config` completo dos seis equipamentos: ISP-01, ISP-02, EDGE-01, EDGE-02, CORE e R5.
- Confirmar configuração final de route-maps e prefix-lists completas dos EDGE.
- Configurar e validar DHCP na VLAN 30 com o host Linux.
- Implementar BR01 e interligação entre sites.
- Executar testes documentados de failover e conectividade ponta a ponta.

**Nota:** CORE é IOL L3 IOS 15.4(2)T; `no switchport` foi rejeitado nessa imagem. Endereços IP nas portas e0/1 e e0/2 foram aceitos sem esse comando.
