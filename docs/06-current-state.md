# Estado atual da topologia — WAN + HQ

**Data de atualização:** 29/11/2026  
**Fonte:** diagrama de topologia enviado pelo responsável pelo laboratório e configurações/saídas CLI compartilhadas nesta conversa.

> Este documento descreve somente os equipamentos e enlaces presentes no diagrama oficial. O BR01 ainda não faz parte da topologia implementada.

## 1. Diagrama oficial

![Topologia WAN e HQ](../assets/topology-current.svg)

## 2. Equipamentos

### WAN
- ISP-01 — AS 65001
- ISP-02 — AS 65002
- EDGE-01 — AS 65010
- EDGE-02 — AS 65010

### HQ
- CORE — switch Layer 3, roteamento inter-VLAN e OSPF
- R5 — switch Layer 2 de acesso
- VPC — estação na VLAN 20 (USERS)
- Linux — host na VLAN 30 (SERVERS)

## 3. Mapa exato de conexões e endereçamento

### WAN

| Equipamento A | Interface A / IP | Equipamento B | Interface B / IP | Rede |
|---|---|---|---|---|
| ISP-01 | e1/0 — 10.250.0.1/30 | EDGE-01 | e1/1 — 10.250.0.2/30 | 10.250.0.0/30 |
| ISP-01 | e1/1 — 10.250.0.5/30 | EDGE-02 | e1/1 — 10.250.0.6/30 | 10.250.0.4/30 |
| ISP-02 | e1/0 — 10.250.0.9/30 | EDGE-01 | e1/0 — 10.250.0.10/30 | 10.250.0.8/30 |
| ISP-02 | e1/1 — 10.250.0.13/30 | EDGE-02 | e1/0 — 10.250.0.14/30 | 10.250.0.12/30 |

### WAN ↔ HQ

| Equipamento A | Interface A / IP | Equipamento B | Interface B / IP | Rede |
|---|---|---|---|---|
| EDGE-01 | e1/2 — 10.255.0.2/30 | CORE | e0/1 — 10.255.0.1/30 | 10.255.0.0/30 |
| EDGE-02 | e1/2 — 10.255.0.6/30 | CORE | e0/2 — 10.255.0.5/30 | 10.255.0.4/30 |

### LAN HQ

| Equipamento A | Interface | Equipamento B | Interface | Tipo |
|---|---|---|---|---|
| CORE | e0/0 | R5 | e0/0 | Trunk 802.1Q, VLANs 20 e 30 |
| R5 | e0/1 | VPC | eth0 | Access, VLAN 20 |
| R5 | e0/2 | Linux | e0 | Access, VLAN 30 |

## 4. Redes LAN e gateways

| VLAN | Nome | Rede | Gateway no CORE |
|---:|---|---|---|
| 20 | USERS | 10.10.20.0/24 | 10.10.20.1 |
| 30 | SERVERS | 10.10.30.0/24 | 10.10.30.1 |

O CORE realiza o roteamento inter-VLAN por subinterfaces:
- Ethernet0/0.20 — encapsulation dot1Q 20 — 10.10.20.1/24.
- Ethernet0/0.30 — encapsulation dot1Q 30 — 10.10.30.1/24.

O R5 transporta as VLANs 20 e 30 no trunk e conecta os dois hosts nas portas de acesso correspondentes.

## 5. DHCP

O serviço DHCP está configurado no CORE:
- Pool VLAN20-USERS: 10.10.20.0/24; gateway 10.10.20.1; DNS 1.1.1.1 e 8.8.8.8.
- Pool VLAN30-SERVERS: 10.10.30.0/24; gateway 10.10.30.1; DNS 1.1.1.1 e 8.8.8.8.
- Faixas excluídas: 10.10.20.1–10.10.20.20 e 10.10.30.1–10.10.30.20.
- Evidência de funcionamento: VPC recebeu 10.10.20.21 por DHCP, com DHCPOFFER e DHCPACK observados no CORE.
- A atribuição DHCP do Linux na VLAN 30 ainda não foi comprovada nesta documentação.

## 6. Roteamento

### OSPF
- Processo 10, área 0.
- CORE router-id 10.255.255.1.
- EDGE-01 router-id 10.255.255.2.
- EDGE-02 router-id 10.255.255.3.
- Trânsitos OSPF: 10.255.0.0/30 e 10.255.0.4/30.
- LANs anunciadas no OSPF pelo CORE: 10.10.20.0/24 e 10.10.30.0/24.
- Vizinhanças com os dois EDGE foram reportadas como FULL; ambos aprenderam as redes LAN via OSPF.

### BGP
- ISP-01 AS 65001; ISP-02 AS 65002; EDGE-01/EDGE-02 AS 65010.
- Prefixos HQ configurados no BGP dos EDGE: 10.10.20.0/24 e 10.10.30.0/24.
- EDGE-01: vizinhos 10.250.0.1 (AS 65001) e 10.250.0.9 (AS 65002), com prefix-list WAN-OUT outbound e route-maps de preferência inbound.
- EDGE-02: vizinhos 10.250.0.5 (AS 65001) e 10.250.0.13 (AS 65002), com route-map PREPEND-EDGE02 outbound e route-maps de preferência inbound.
- O responsável pelo laboratório confirmou que a validação dos anúncios do EDGE-02 ficou OK.
- A rota de laboratório 200.10.10.0/24 foi retirada na substituição pelos prefixos reais do HQ.

## 7. Estado do projeto

**Implementado no desenho atual:** WAN multi-ISP, dois EDGE, CORE, switch de acesso R5, VPC e Linux.

**Não faz parte da topologia atual:** BR01. O segundo site será uma expansão futura e deverá ser documentado em seção/diagrama próprio após definição dos equipamentos, enlaces e endereçamento.

## 8. Observações e pendências

- O CORE utiliza imagem IOL L3 Cisco IOS 15.4(2)T. O comando `no switchport` foi rejeitado, mas os endereços IP foram aceitos nas interfaces e0/1 e e0/2.
- Os trechos de configuração disponíveis estão em [07-device-configs.md](07-device-configs.md). Eles não substituem exports integrais de `show running-config`.
- Para backups completos ainda é necessário exportar a configuração integral de ISP-01, ISP-02, EDGE-01, EDGE-02, CORE e R5.
- Confirmar DHCP e conectividade do host Linux na VLAN 30.
- Registrar testes ponta a ponta e testes de failover WAN com as saídas CLI correspondentes.
