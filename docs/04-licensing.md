# 04 — Matriz de imagens e licenciamento

| Componente | Situação conhecida | Validação necessária |
|---|---|---|
| EVE-NG Community | Selecionado | Requisitos do host e compatibilidade |
| VMware Workstation | Selecionado | Versão e virtualização aninhada |
| Cisco IOSv/IOSvL2 | Imagens disponíveis segundo o usuário | Origem autorizada, versão e feature set |
| FortiGate 7.6.6 | Imagem disponível | Tipo de licença, limites e quantidade de instâncias permitidas |
| Palo Alto VM-Series | Imagem sem licença | Versão/build e possibilidade de trial/entitlement oficial |
| Ubuntu Server | Gratuito | Baixar imagem oficial |
| HAProxy | Open source | Versão do pacote |

## Regra
Não contornar licenciamento, não usar chaves não autorizadas e não presumir que imagem bootável significa produto licenciado.

Antes de planejar funcionalidades, registrar:
- Modalidade e validade da licença.
- vCPU/RAM permitidas.
- Quantidade de interfaces.
- Limites de políticas, rotas, VPN e throughput, quando aplicável.
- Recursos indisponíveis sem subscrição.
- Permissão para múltiplas instâncias.

## Gate de implementação
Uma funcionalidade só será considerada implementável quando a imagem inicializar e o recurso for confirmado na versão/licença disponível.
