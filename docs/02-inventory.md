# 02 — Inventário técnico

| ID | Plataforma | Qtd. prevista | Papel | Estado |
|---|---|---:|---|---|
| ISP-01 | Cisco IOSv | 1 | Provedor WAN 1 | Planejado |
| ISP-02 | Cisco IOSv | 1 | Provedor WAN 2 | Planejado |
| EDGE-01 | Cisco IOSv | 1 | Borda 1 | Planejado |
| EDGE-02 | Cisco IOSv | 1 | Borda 2 | Planejado |
| CORE-01 | Cisco IOSvL2 | 1 | Switching central | Planejado |
| CORE-02 | Cisco IOSvL2 | 1 | Switching central redundante | Planejado |
| ACCESS-01 | Cisco IOSvL2 | 1 | Acesso | Planejado |
| ACCESS-02 | Cisco IOSvL2 | 1 | Acesso redundante | Planejado |
| L3-01 | Cisco IOSv | 1 | Roteamento interno | Planejado |
| L3-02 | Cisco IOSv | 1 | Roteamento interno redundante | Planejado |
| FGT-HQ-01 | FortiGate 7.6.6 | 1 | Firewall HQ cenário A | Licença a validar |
| FGT-BR01 | FortiGate 7.6.6 | 1 | Firewall filial 1 cenário A | Licença a validar |
| FGT-BR02 | FortiGate 7.6.6 | 1 | Firewall filial 2 cenário A | Licença a validar |
| PA-HQ-01 | Palo Alto VM-Series | 1 | Firewall HQ cenário B | Versão/licença a validar |
| SRV-DNS-DHCP | Ubuntu Server | 1 | Serviços de rede | Planejado |
| SRV-WEB-01/02 | Ubuntu Server | 2 | Backends web | Planejado |
| SRV-LB-01 | Ubuntu Server + HAProxy | 1 | Balanceador | Planejado |
| PC-USER-01..04 | VPCS ou Linux | 4 | Clientes de teste | Planejado |

A quantidade é inventário lógico máximo, não recomendação para ligar todos os nós simultaneamente. Dimensionar após confirmar CPU, RAM disponível para a VM EVE, armazenamento e consumo real de cada imagem.

## Registro obrigatório por imagem
- Nome exato do arquivo e checksum.
- Fabricante, versão e build.
- Origem e direito de uso.
- RAM, vCPU e interfaces atribuídas.
- Resultado do boot.
- Recursos/ comandos testados.
- Tipo de licença e limitações observadas.
