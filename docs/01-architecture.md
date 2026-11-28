# 01 — Arquitetura

## Objetivo
Simular acesso seguro e resiliente aos serviços da sede (HQ) a partir de duas filiais e usuários remotos.

## Domínios
1. WAN: dois provedores simulados e dois roteadores de borda.
2. Campus: switches L2, VLANs, enlaces redundantes e camada L3.
3. Segurança: cenário Fortinet e cenário Palo Alto independentes.
4. Data center: DNS/DHCP, dois servidores web e HAProxy.
5. Filiais: BRANCH-01 e BRANCH-02 com VPN IPsec para HQ.

## Decisões de arquitetura
- BGP entre os roteadores de borda e os ISPs (multi-AS).
- OSPF para roteamento interno da sede, após definir precisamente os limites L3.
- IPsec site-to-site para filiais.
- Acesso remoto VPN será implementado somente após validar suporte/licenciamento da imagem.
- LACP e STP para redundância L2, se suportados pelas imagens.
- HSRP/VRRP e HA de firewall dependem de suporte e licença; não presumir disponibilidade.
- HAProxy será o balanceador de aplicações.

## Princípio de comparação
O cenário Fortinet e o cenário Palo Alto serão executados separadamente, preservando a mesma lógica de redes e requisitos sempre que possível. Isso permite comparar políticas, NAT, VPN, roteamento e operação.

## Limites conhecidos
A topologia final depende da versão e do feature set das imagens IOSv/IOSvL2, da modalidade de licença FortiGate e da versão/licença Palo Alto. Não iniciar HA de firewall antes de confirmar os requisitos.
