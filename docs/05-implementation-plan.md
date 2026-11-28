# 05 — Plano de implementação

## Fase 0 — Preparação (atual)
- [ ] Confirmar CPU, núcleos e threads do host.
- [ ] Confirmar RAM total e RAM atribuída à VM EVE-NG.
- [ ] Confirmar espaço livre e tipo de armazenamento.
- [ ] Confirmar nested virtualization.
- [ ] Inventariar imagens, versões e checksums.
- [ ] Validar licenças e limites.
- [ ] Criar diagrama de portas/interfaces.

## Fase 1 — WAN e BGP
- [ ] Adicionar ISP-01, ISP-02, EDGE-01 e EDGE-02 no EVE-NG.
- [ ] Conectar os quatro enlaces conforme plano de IP.
- [ ] Configurar endereços e testar ping em cada enlace.
- [ ] Configurar eBGP e validar vizinhanças.
- [ ] Anunciar somente prefixos de laboratório.
- [ ] Testar retirada de um enlace e convergência.

## Fase 2 — Switching e campus
- [ ] Adicionar CORE-01/02 e ACCESS-01/02.
- [ ] Configurar VLANs e trunks.
- [ ] Configurar STP.
- [ ] Configurar EtherChannel/LACP se suportado.
- [ ] Validar loops e convergência.

## Fase 3 — Roteamento interno
- [ ] Fechar desenho L3 e gateways.
- [ ] Configurar OSPF nas interfaces de trânsito definidas.
- [ ] Validar adjacências e rotas.
- [ ] Documentar redistribuição, se necessária.

## Fase 4 — Segurança e filiais
- [ ] Implementar cenário Fortinet.
- [ ] Implementar cenário Palo Alto separadamente.
- [ ] Configurar políticas mínimas e NAT.
- [ ] Implementar IPsec site-to-site.
- [ ] Testar acesso remoto somente se suportado/licenciado.

## Fase 5 — Serviços e validação
- [ ] Implantar DNS/DHCP.
- [ ] Implantar dois backends web.
- [ ] Configurar HAProxy e health checks.
- [ ] Testar falhas de WAN, VPN, switching e backend.
- [ ] Registrar evidências e atualizar documentação.

## Controle de mudança
Cada etapa deve registrar data, arquivos alterados, comandos relevantes, resultado esperado, resultado obtido e evidência. Nunca armazenar segredos no Git.
