# Índice
1. [Verificar ONUs para provisionar](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/_new#verificar-onus-para-provisionar)
1. [Acessar a Interface da ONU](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/_new#acessar-a-interface-da-onu)
1. [Adicionando as Gemports](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/_new#adicionando-as-gemports)
1. [Comentário para o chamado](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/_new#coment%C3%A1rio-para-o-chamado)
---
### Verificar ONUs para provisionar
``display ont autofind all``

### Acessar a Interface da ONU

```
EDITANDO **PON** E **SERIAL**
ont add <***PON***> sn-auth <***SERIAL***> omci ont-lineprofile-id 20 ont-srvprofile-id 20
SAIR DA INTERFACE
quit
```

### Adicionando as Gemports

```
MUDANDO APENAS **INTERFACE**, **PON** E **ID** DA ONU
service-port vlan 52 gpon X/x/XX ont <**ID**> gemport 1 multi-service user-vlan 52 rx-cttr 10 tx-cttr 10
service-port vlan 50 gpon X/x/XX ont <**ID**> gemport 2 multi-service user-vlan 50 rx-cttr 11 tx-cttr 11
service-port vlan 25 gpon X/x/XX ont <**ID**> gemport 3 multi-service user-vlan 25 rx-cttr 10 tx-cttr 10
```

### Comentário para o chamado

```
ONU SN: SERIAL_DA_ONU
Patrimônio: ONE 0000
Cidade: Cidade
SSID: Nome_da_Wifi
Senha: Senha_da_Wifi
ppp username: pppoe_user
ppp password: pppoe_password
IP: 10.140.0.0
Rx optical power: -20.00
Tx optical power: -20.00
Metragem: 0m
```