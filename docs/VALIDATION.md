# Checklist de validação

**Evidências finais ainda precisam ser registradas.**

| Item | Evidência | Estado |
|---|---|---|
| EDGE-01 ↔ ISP-01 | Ping 10.250.0.1 e interfaces | A confirmar |
| EDGE-01 ↔ ISP-02 | Ping 10.250.0.9 e interfaces | A confirmar |
| EDGE-02 ↔ ISP-01 | Ping 10.250.0.5 e interfaces | A confirmar |
| EDGE-02 ↔ ISP-02 | Ping 10.250.0.13 e interfaces | A confirmar |
| CORE ↔ ISP-02 | Ping 10.250.0.17 | A confirmar |
| Sessões BGP | RouterOS: /routing/bgp/session/print; IOS: show ip bgp summary | Evidência pendente |
| Prefixos BGP | Rotas e filtros de entrada/saída | Evidência pendente |
| VLAN 20/30 | /interface bridge vlan print; show vlan brief; show interfaces trunk | A confirmar |
| DHCP | /ip dhcp-server lease print | Testar leases |
| LAN-HQ | Interfaces/rotas FortiGate e ping ao host | A confirmar |
| OSPF | instance, area e interface-template no MikroTik | Não confirmado |
| IPsec | active-peers, installed-sa e diagnose vpn tunnel list | Não estabelecido na última tentativa |

## Coleta OSPF no MikroTik

```routeros
/routing ospf instance print detail
/routing ospf area print detail
/routing ospf interface-template print detail
```

## Comandos úteis

MikroTik:
```routeros
/ip address print detail
/ip route print detail
/routing/bgp/session/print
/ip dhcp-server lease print
```

Cisco IOSv:
```cisco
show ip interface brief
show ip route
show ip bgp summary
```

Cisco IOSvL2:
```cisco
show vlan brief
show interfaces trunk
show interfaces status
show mac address-table
```

FortiGate:
```fortios
get system interface
get router info routing-table all
diagnose vpn ike gateway list
diagnose vpn tunnel list
```

Registrar data/hora, equipamento, comando, resultado esperado, resultado obtido e evidência sanitizada. Nunca incluir PSKs, senhas ou tokens.