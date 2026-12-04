# Enterprise Network HA Lab

Laboratório de redes corporativas no EVE-NG Community, executado sobre VMware Workstation.

## Objetivo

Documentar e validar uma infraestrutura com WAN multi-ISP, roteamento BGP, switching, redes internas e segurança de perímetro.

## Estado atual

- Dois provedores simulados: ISP-01 (AS 65001) e ISP-02 (AS 65002).
- Dois roteadores MikroTik de borda: MT-EDGE-01 e MT-EDGE-02 (AS 65010).
- Um MikroTik de core: MT-CORE (AS 65020).
- R5 e R10 são switches Cisco IOSvL2.
- A LAN USERS/SERVERS está no MT-CORE.
- A LAN-HQ está conectada ao FortiGate.
- BGP está previsto/configurado nos enlaces WAN; as sessões precisam de evidência CLI atualizada.
- OSPF aparece em um desenho antigo, mas não deve ser tratado como parte da topologia atual até confirmação.
- Uma tentativa separada de IPsec entre MT-EDGE-01 e FortiGate está em andamento e ainda não foi validada.

## Documentação principal

| Documento | Conteúdo |
|---|---|
| [Topologia e estado atual](docs/STATE.md) | Visão consolidada, ligações e status |
| [Endereçamento IP](docs/IP-PLAN.md) | Redes, IPs, VLANs e ASNs |
| [Configurações dos equipamentos](docs/CONFIGS.md) | Blocos de configuração registrados |
| [Pendências e testes](docs/VALIDATION.md) | O que falta testar e evidências necessárias |

## Regras

- Separar configuração aplicada, configuração planejada e item pendente.
- Não documentar sessão de roteamento como ativa sem saída de comando que comprove.
- Não armazenar PSKs, senhas, tokens, certificados privados ou arquivos de licença.
- Registrar versão/build exata das imagens e data da evidência.
- Não incluir recursos futuros na topologia atual como se estivessem implementados.

## Plataforma

- EVE-NG Community
- VMware Workstation
- MikroTik CHR RouterOS 7.7
- Cisco IOSv / IOSvL2
- FortiGate: versão em uso no ensaio IPsec deve ser registrada separadamente da imagem inicialmente prevista
