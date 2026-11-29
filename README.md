# Enterprise Network HA Lab

Laboratório de infraestrutura corporativa, segurança e alta disponibilidade desenvolvido no EVE-NG Community.

## Objetivo
Projetar, implementar e validar conectividade WAN redundante, roteamento, switching, segmentação, firewalls, VPNs e serviços internos em ambiente isolado.

## Plataforma
- EVE-NG Community em VMware Workstation
- Cisco IOSv e IOSvL2
- FortiGate-VM 7.6.6
- Palo Alto VM-Series (versão/licenciamento a validar)
- Ubuntu Server para serviços auxiliares

## Cenários
- **A — Fortinet:** FortiGate como plataforma de segurança.
- **B — Palo Alto:** cenário comparativo independente. Não encadear os dois fabricantes por padrão.

## Fases
1. Validar host, imagens e licenças.
2. Montar WAN multi-AS e validar BGP.
3. Montar switching e VLANs.
4. Implementar OSPF e integração com segurança.
5. Implementar VPNs de filiais e acesso remoto.
6. Implantar serviços e balanceamento.
7. Executar testes de falha e documentar evidências.

## Documentação
- [Estado atual WAN + HQ](docs/06-current-state.md)
- [Configurações registradas](docs/07-device-configs.md)
- [Topologia atual com endereçamento](topology/current-hq.md)
- [Arquitetura](docs/01-architecture.md)
- [Inventário](docs/02-inventory.md)
- [Endereçamento](docs/03-ip-plan.md)
- [Licenciamento](docs/04-licensing.md)
- [Plano de implementação](docs/05-implementation-plan.md)
- [Topologia inicial](topology/phase-1-wan.md)

## Regras do repositório
- Não versionar senhas, chaves privadas, tokens, certificados privados ou arquivos de licença.
- Sanitizar endereços e nomes derivados de ambientes reais.
- Registrar versão/build de cada imagem e evidência de cada teste.
- Não considerar recurso disponível até validar na imagem e licença efetivamente utilizadas.

**Status:** planejamento e preparação da Fase 0. Endereçamento e quantidades são baseline preliminar e serão ajustados após validação técnica.
