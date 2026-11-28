# Topologia — Fase 1: WAN multi-AS

## Nós
- ISP-01 — Cisco IOSv — AS 65001
- ISP-02 — Cisco IOSv — AS 65002
- EDGE-01 — Cisco IOSv — AS 65010
- EDGE-02 — Cisco IOSv — AS 65010

## Ligações e endereços
| Equipamento A | Interface A | Equipamento B | Interface B | Rede |
|---|---|---|---|---|
| ISP-01 | a definir | EDGE-01 | a definir | 10.250.0.0/30 |
| ISP-01 | a definir | EDGE-02 | a definir | 10.250.0.4/30 |
| ISP-02 | a definir | EDGE-01 | a definir | 10.250.0.8/30 |
| ISP-02 | a definir | EDGE-02 | a definir | 10.250.0.12/30 |

## Diagrama lógico
```text
             +---------- ISP-01 (AS 65001) ----------+
             |                                        |
          EDGE-01 (AS 65010)                     EDGE-02 (AS 65010)
             |                                        |
             +---------- ISP-02 (AS 65002) ----------+
```

O desenho acima representa os quatro enlaces eBGP, não a posição física dos nós no canvas. No EVE-NG, posicionar ISPs na parte superior, EDGE-01/02 abaixo, com enlaces sem cruzamentos desnecessários.

## Critério de aceite
- Interfaces up/up.
- Ping entre os IPs de cada /30.
- Vizinhanças eBGP Established.
- Rotas recebidas conforme política.
- Failover documentado após desligar cada enlace individualmente.

**Não aplicar configuração até confirmar os nomes das interfaces exibidos pelo comando `show ip interface brief` em cada imagem.**
