# Índice
1. [Mostra o MACADDRESS dos dispositivos conectados por cabo na Huawei](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/Comandos-Huawei-(Resumido-PuTTy)#mostra-o-macaddress-dos-dispositivos-conectados-por-cabo-na-huawei)
1. [Verificar equipamento](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/Comandos-Huawei-(Resumido-PuTTy)#verificar-equipamento)
1. [Verificar sinal](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/Comandos-Huawei-(Resumido-PuTTy)#verificar-sinal)
1. [Pesquisa o sinal pelo ID específico do cliente](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/Comandos-Huawei-(Resumido-PuTTy)#pesquisa-o-sinal-pelo-id-espec%C3%ADfico-do-cliente)
---

### Mostra o MACADDRESS dos dispositivos conectados por cabo na Huawei

```
display macaddress
Efetua ping dentro da ONU Huawei
ping <DESTINO>
Exemplo ping uol.com.br
ou ping 8.8.8.8
```

### Verificar equipamento
Acessar OLT, digitar o comando

```
enable
Após digitar um dos comandos abaixo
display ont info by-sn <SERIAL>
Pesquisa a ONT do cliente pelo Serial
display ont info by-desc <DESCRIPTION>
Pesquisa a ONT pela descrição, (Nome_Sobrenome_Contrato / exemplo: William_Mendes_50146946)
Se esses comandos não mostrar o serial significa duas coisas: ONT é Bridge (Validar modelo) ou ela está resetada.
```

### Verificar sinal
Acessar OLT, digitar o comando

```
enable
Digitar o comando abaixo
config
interface gpon X/x
Exemplo: interface gpon 0/1
Após digitar um dos comandos abaixo
display ont optical-info <PON> <ID>
```

### Pesquisa o sinal pelo ID específico do cliente

```
display ont optical-info <PON> all
Pesquisa o sinal de todas as ONT's dessa PON
display ont info <PON> <ID>
Mesma informação do comando "display ont info by-sn <SERIAL>
display ont info <PON> all
Pesquisa as informações de todas as ONT's da PON (Serial / Se está online / Descrição delas)
```