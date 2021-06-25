# Índice
1. [Verificar ONUs para provisionar](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/Huawei-Provisionamento-(Resumido)#verificar-onus-para-provisionar)
1. [Acessar a Interface da ONU](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/Huawei-Provisionamento-(Resumido)#acessar-a-interface-da-onu)
1. [Adicionando as Gemports](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/Huawei-Provisionamento-(Resumido)#adicionando-as-gemports)
1. [Modificar a descrição da ONU](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/Huawei-Provisionamento-(Resumido)#modificar-a-descri%C3%A7%C3%A3o-da-onu)
1. [Comentário para o chamado](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/Huawei-Provisionamento-(Resumido)#coment%C3%A1rio-para-o-chamado)
1. 

---
### Verificar ONUs para provisionar

```
display ont autofind all
```

### Acessar a Interface da ONU
- Editando *PON* e *SERIAL*

```
ont add <PON> sn-auth <SERIAL> omci ont-lineprofile-id 20 ont-srvprofile-id 20
```

- Sair da Interface

```
quit
```

### Adicionando as Gemports
- Mudando apenas *INTERFACE*, *PON* e *ID* da ONU

```
service-port vlan 52 gpon X/x/XX ont <ID> gemport 1 multi-service user-vlan 52 rx-cttr 10 tx-cttr 10
service-port vlan 50 gpon X/x/XX ont <ID> gemport 2 multi-service user-vlan 50 rx-cttr 11 tx-cttr 11
service-port vlan 25 gpon X/x/XX ont <ID> gemport 3 multi-service user-vlan 25 rx-cttr 10 tx-cttr 10
```

### Modificar a descrição da ONU
- A descrição tem que conter, primeiramente, o nome do cliente e o número de contrato.

```
ont modify PON ID desc DESCRICAO
```

### Comentário para o chamado

```
{quote}
{code}
          ONU SN : SERIAL_DA_ONU
      Patrimônio : ONE 0000
          Cidade : MUNICIPIO
            SSID : NOME_DA_WIFI
           Senha : SENHA_DA_WIFI
    ppp username : PPPOE_DO_CONTRATO
    ppp password : SENHA_DA_PPPOE
     Endereço IP : ENDEREÇO_ATRIBUIDO
Rx optical power : -00.00
Tx optical power : -00.00
        Metragem : 00m
{code}
{quote}
```

### Deletando ONU da OLT

```
display ont info by-sn SERIAL_DA_ONU
display service-port port X/X/X ont ID

Deletear todas services ports uma por uma com o comando abaixo:
undo service-port INDEX_SERVICE_PORT

após deletar todas as services ports, acessar a interface na qual a ONT está provisionada:
interface gpon X/X

Após acessar a interface pode excluir a ONT:
ont delete PON ID
```