# Enterprise Network HA Lab

Laboratório de infraestrutura corporativa, segurança e alta disponibilidade desenvolvido no EVE-NG Community.

## Objetivo

Projetar, implementar e validar conectividade WAN redundante, roteamento, switching, segmentação, firewalls e serviços internos em ambiente isolado.

## Plataforma e equipamentos atuais

- EVE-NG Community em VMware Workstation
- ISP-01 e ISP-02: Cisco IOSv
- MT-EDGE-01, MT-EDGE-02 e MT-CORE: MikroTik CHR RouterOS 7.7
- R5 e R10: Cisco IOSvL2 (switches Layer 2)
- FortiGate-VM 7.6.6
- Ubuntu Server/Linux para serviços auxiliares
- VPCs para testes de conectividade

## Topologia atual

- WAN com dois provedores simulados (AS 65001 e AS 65002).
- Dois MikroTik EDGE no AS 65010, cada um conectado aos dois ISPs.
- MikroTik CORE no AS 65020, conectado diretamente ao ISP-02.
- BGP eBGP entre os EDGE e os ISPs e entre CORE e ISP-02.
- LAN USERS (VLAN 20) e SERVERS (VLAN 30) no MT-CORE, com R5 como switch de acesso.
- Segmento LAN-HQ separado, com FortiGate e R10 como switch Layer 2.
- IPsec para FortiGate permanece fora do escopo desta etapa.

## Documentação

- [Estado atual WAN + HQ](docs/06-current-state.md)
- [Configurações registradas](docs/07-device-configs.md)
- [Topologia atual com endereçamento](topology/current-hq.md)
- [Plano de endereçamento](docs/03-ip-plan.md)
- [Arquitetura](docs/01-architecture.md)
- [Inventário](docs/02-inventory.md)
- [Licenciamento](docs/04-licensing.md)
- [Plano de implementação](docs/05-implementation-plan.md)
- [Topologia inicial](topology/phase-1-wan.md)

## Estado da validação

O responsável reportou validação inicial de interfaces, endereçamento e conectividade dos enlaces. As evidências finais de estado BGP, anúncios de prefixos e testes ponta a ponta ainda devem ser registradas com saídas CLI.

## Regras do repositório

- Não versionar senhas, chaves privadas, tokens, certificados privados ou arquivos de licença.
- Sanitizar endereços e nomes derivados de ambientes reais.
- Registrar versão/build de cada imagem e evidência de cada teste.
- Não considerar recurso disponível até validar na imagem e licença efetivamente utilizadas.
