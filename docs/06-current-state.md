# Estado atual da topologia — WAN + HQ

**Atualização:** 03/12/2026  
**Fonte:** diagrama mais recente enviado pelo responsável pelo laboratório, configurações registradas nesta conversa e validações reportadas pelo responsável.

> Esta documentação substitui o desenho anterior com CORE Cisco e enlaces EDGE–CORE. A arquitetura atual usa três MikroTik CHR RouterOS 7.7. R5 e R10 são switches Layer 2. O BR01 não faz parte desta topologia.

## 1. Equipamentos e funções

| Equipamento | Plataforma/função | ASN |
|---|---|---:|
| ISP-01 | Cisco IOSv — provedor WAN 1 | 65001 |
| ISP-02 | Cisco IOSv — provedor WAN 2 | 65002 |
| MT-EDGE-01 | MikroTik CHR, RouterOS 7.7 — borda | 65010 |
| MT-EDGE-02 | MikroTik CHR, RouterOS 7.7 — borda | 65010 |
| MT-CORE | MikroTik CHR, RouterOS 7.7 — gateway LAN e borda direta com ISP-02 | 65020 |
| R5 | Cisco IOSvL2 — switch de acesso USERS/SERVERS | — |
| R10 | Cisco IOSvL2 — switch de acesso LAN-HQ | — |
| FortiGate | Firewall do segmento HQ | — |
| VPC (R5) | Estação da VLAN 20 | — |
| Linux | Servidor/host da VLAN 30 | — |
| VPC (R10) | Estação da LAN-HQ | — |

## 2. Conexões físicas e interfaces

### WAN

| Equipamento A | Interface A | Equipamento B | Interface B |
|---|---|---|---|
| ISP-01 | Ethernet1/0 | MT-EDGE-01 | ether2 |
| ISP-01 | Ethernet1/1 | MT-EDGE-02 | ether2 |
| ISP-02 | Ethernet1/0 | MT-EDGE-01 | ether1 |
| ISP-02 | Ethernet1/1 | MT-EDGE-02 | ether1 |
| ISP-02 | Ethernet1/2 | MT-CORE | ether1 |
| MT-EDGE-01 | ether3 | Cloud/Internet do EVE-NG | — |

### LAN USERS/SERVERS

| Equipamento A | Interface A | Equipamento B | Interface B | Função |
|---|---|---|---|---|
| MT-CORE | ether2 | R5 | Ethernet0/0 | Trunk VLAN 20 e 30 |
| R5 | Ethernet0/1 | VPC | eth0 | Access VLAN 20 |
| R5 | Ethernet0/2 | Linux | eth0 | Access VLAN 30 |

### LAN-HQ / FortiGate

| Equipamento A | Interface A | Equipamento B | Interface B | Função |
|---|---|---|---|---|
| Cloud/Internet do EVE-NG | — | FortiGate | port2 | WAN/Internet |
| FortiGate | port1 | R10 | Ethernet0/0 | LAN-HQ |
| R10 | Ethernet0/1 | VPC-HQ | eth0 | Access LAN-HQ |

R5 e R10 são switches Layer 2. Não executam roteamento inter-VLAN nem DHCP.

## 3. Endereçamento WAN e BGP

| Enlace | Ponta A | Ponta B | Prefixo |
|---|---|---|---|
| ISP-01 E1/0 ↔ EDGE-01 ether2 | 10.250.0.1/30 | 10.250.0.2/30 | 10.250.0.0/30 |
| ISP-01 E1/1 ↔ EDGE-02 ether2 | 10.250.0.5/30 | 10.250.0.6/30 | 10.250.0.4/30 |
| ISP-02 E1/0 ↔ EDGE-01 ether1 | 10.250.0.9/30 | 10.250.0.10/30 | 10.250.0.8/30 |
| ISP-02 E1/1 ↔ EDGE-02 ether1 | 10.250.0.13/30 | 10.250.0.14/30 | 10.250.0.12/30 |
| ISP-02 E1/2 ↔ CORE ether1 | 10.250.0.17/30 | 10.250.0.18/30 | 10.250.0.16/30 |

### ASNs e Router IDs

| Equipamento | ASN | Router ID |
|---|---:|---|
| ISP-01 | 65001 | 10.255.255.101 |
| ISP-02 | 65002 | 10.255.255.102 |
| MT-EDGE-01 | 65010 | 10.255.255.2 |
| MT-EDGE-02 | 65010 | 10.255.255.3 |
| MT-CORE | 65020 | 10.255.255.1 |

### Vizinhanças eBGP previstas

- ISP-01 ↔ MT-EDGE-01: 10.250.0.1 ↔ 10.250.0.2.
- ISP-01 ↔ MT-EDGE-02: 10.250.0.5 ↔ 10.250.0.6.
- ISP-02 ↔ MT-EDGE-01: 10.250.0.9 ↔ 10.250.0.10.
- ISP-02 ↔ MT-EDGE-02: 10.250.0.13 ↔ 10.250.0.14.
- ISP-02 ↔ MT-CORE: 10.250.0.17 ↔ 10.250.0.18.

Os dois MikroTik EDGE pertencem ao AS 65010. O CORE usa AS 65020 para a sessão eBGP direta com ISP-02.

**Estado BGP:** as conexões foram configuradas nos MikroTik e nos ISPs conforme os blocos de configuração registrados em [07-device-configs.md](07-device-configs.md). A sessão do CORE foi exibida como inativa durante uma verificação anterior. O responsável posteriormente informou que as validações estavam corretas, mas ainda não foi anexada saída final de `/routing/bgp/session/print` e `show ip bgp summary`. Portanto, não registrar as cinco sessões como ESTABLISHED sem essas evidências.

## 4. LAN USERS/SERVERS no MT-CORE

| VLAN | Nome | Rede | Gateway |
|---:|---|---|---|
| 20 | USERS | 10.10.20.0/24 | 10.10.20.1 |
| 30 | SERVERS | 10.10.30.0/24 | 10.10.30.1 |

O MT-CORE mantém as interfaces VLAN sobre a bridge BR-LAN e os endereços de gateway indicados acima. DHCP configurado no MT-CORE:

- USERS: pool 10.10.20.100–10.10.20.200.
- SERVERS: pool 10.10.30.100–10.10.30.200.
- DNS entregue: 1.1.1.1 e 8.8.8.8.

O R5 transporta VLAN 20 e VLAN 30 no enlace trunk para o CORE. A configuração de `vlan-filtering` do bridge não deve ser ativada sem antes configurar e validar a tabela `/interface bridge vlan` e o trunk correspondente.

## 5. LAN-HQ / FortiGate

O diagrama identifica o segmento entre FortiGate port1 e R10 como **LAN-HQ: 10.20.0.0/30**.

- FortiGate port1: endereço planejado/configurado nesta documentação como 10.20.0.1/30, sujeito à confirmação por `show system interface`.
- R10 Ethernet0/0: porta access Layer 2.
- R10 Ethernet0/1: porta access Layer 2 para VPC-HQ.
- R10 não possui gateway, DHCP ou roteamento.

A rede /30 possui apenas dois endereços utilizáveis, suficiente para o FortiGate e um único host nessa LAN. Se houver necessidade de mais estações, ampliar o prefixo antes de adicionar hosts.

A port2 do FortiGate está ligada ao Cloud/Internet. O endereçamento e a rota default dependem da configuração da rede externa do EVE-NG e não foram especificados.

## 6. Roteamento e escopo

- BGP eBGP entre cada EDGE e os dois ISPs.
- BGP eBGP entre MT-CORE e ISP-02.
- Não há enlaces físicos diretos entre os EDGE e o CORE na topologia atual.
- O OSPF e os antigos enlaces 10.255.0.0/30 e 10.255.0.4/30 pertenciam à arquitetura anterior e não fazem parte da topologia atual.
- Os anúncios de prefixos e políticas de entrada/saída BGP precisam ser validados separadamente. A existência da configuração de vizinho não comprova anúncio de rotas.
- IPsec para o FortiGate está fora do escopo desta etapa, conforme decisão do responsável pelo laboratório.

## 7. Validação reportada e pendências de evidência

O responsável informou que a validação inicial estava correta. As verificações realizadas incluíram interfaces, endereçamento e conectividade dos enlaces. Para fechar a evidência documental, salvar:

- ISP-01 e ISP-02: `show ip interface brief` e `show ip bgp summary`.
- MT-EDGE-01, MT-EDGE-02 e MT-CORE: `/ip address print` e `/routing/bgp/session/print`.
- R5 e R10: `show vlan brief`, `show interfaces status` e `show mac address-table`.
- MT-CORE: leases DHCP e testes de comunicação das VLANs.
- FortiGate: interfaces e tabela de roteamento.

## 8. Fora da topologia atual

BR01/filiais, Palo Alto, VPNs, HA de firewall e balanceamento não estão implementados neste diagrama. São expansões futuras e não devem ser representadas como funcionais até configuração e teste.
