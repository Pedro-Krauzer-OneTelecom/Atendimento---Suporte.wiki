# Índice
1. [Mostrar as configurações](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/Comandos-Parks-(Resumido)#mostrar-as-configura%C3%A7%C3%B5es)
1. [Mostrar aparelhos conectados](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/Comandos-Parks-(Resumido)#mostrar-aparelhos-conectados)
1. [Mostrar se há um cabo conectado na lan 1 ou 2](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/Comandos-Parks-(Resumido)#mostrar-se-h%C3%A1-um-cabo-conectado-na-lan-1-ou-2)
1. [Mostra o SERIAL do Parks](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/Comandos-Parks-(Resumido)#mostra-o-serial-do-parks)
1. [Mostra o tempo que a ONU está ligada](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/Comandos-Parks-(Resumido)#mostra-o-tempo-que-a-onu-est%C3%A1-ligada)
1. [Mostra a versão do Parks](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/Comandos-Parks-(Resumido)#mostra-a-vers%C3%A3o-do-parks)
1. [Mostra as linhas registradas](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/Comandos-Parks-(Resumido)#mostra-as-linhas-registradas)
1. [Mostra ligações em andamento](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/Comandos-Parks-(Resumido)#mostra-liga%C3%A7%C3%B5es-em-andamento)
1. [Mostra sinal dBm](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/Comandos-Parks-(Resumido)#mostra-sinal-dbm)
1. [Linha Muda apenas de um lado na Parks, rodar comandos abaixo](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/Comandos-Parks-(Resumido)#linha-muda-apenas-de-um-lado-na-parks-rodar-comandos-abaixo)
1. [Mais comandos Parks disponíveis no site](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/Comandos-Parks-(Resumido)#mais-comandos-parks-dispon%C3%ADveis-no-site)
1. [Redirecionamento de Portas](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/Comandos-Parks-(Resumido)#redirecionamento-de-portas)
1. [Parks, shopping outlet NH - problema de telefone](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/Comandos-Parks-(Resumido)#parks-shopping-outlet-nh---problema-de-telefone)
1. [Parks ivoti](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/Comandos-Parks-(Resumido)#parks-ivoti)
1. [Configurar DMZ](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/Comandos-Parks-(Resumido)#configurar-dmz)
1. [Trocar usuário PPPoE](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/Comandos-Parks-(Resumido)#trocar-usu%C3%A1rio-pppoe)

---

### Mostrar as configurações

```
show running-config
```

### Mostrar aparelhos conectados

```
show arp
```

### Mostrar se há um cabo conectado na lan 1 ou 2
(substitua o "x" pelo número da porta)

```
show interface giga-ethernet0/0/x
```

### Mostra o SERIAL do Parks

```
show inventory
```

### Mostra o tempo que a ONU está ligada

```
show uptime
```

### Mostra a versão do Parks

```
show version
```

### Mostra as linhas registradas

```
show sip-ua register status
```

### Mostra ligações em andamento

```
show sip dialogs
```

### Mostra sinal dBm

```
show gpon power-level
```

### Linha Muda apenas de um lado na Parks, rodar comandos abaixo
(Pode copiar todas as 9 linhas do script abaixo e colar direto na ONT)

```
conf t
ip route default 10.130.3.1 voip
no ip route 172.16.0.0/12 10.140.0.254
interface virtual-ethernet0/0/0.69
ip address dhcp
no multicast
no shutdown
end
copy r s
```

### Mais comandos Parks disponíveis no site
https://atendimentoparks.freshdesk.com/support/login
- E-mail: suporte@onetelecom.net.br
- Senha 12345678

### Redirecionamento de Portas

```
config terminal
!
nat-rule REDIR tcp any any eq 10619 change-destination-to 192.168.1.74 port 8080
nat-rule REDIR tcp any any eq ***** change-destination-to ***.***.*.* port *****
!
interface pppoe1
ip nat REDIR in
!
end
!
copy running-config startup-config
```

### Parks, shopping outlet NH - problema de telefone
Efetuar reload

```
user: brgroup
senha: @tca123
Digitar comando abaixo e na pergunta digita N
reload
```

### Parks ivoti
Usuário	brgroup sem senha

### Configurar DMZ

```
conf t
!
nat-rule DMZ ip any any change-destination-to 10.1.1.56
!
interface pppoe1
ip nat DMZ in
!
end
!
copy r s 
```

### Trocar usuário PPPoE

- Algumas vezes, por necessidade ou carater de teste, precisamos modificar o usuário ou a senha de autenticação do PPPoE Client da ONU.
- Para evitar de refazer toda a configuração, segue abaixo um exemplo para mudar somente o usuário e senha do PPPoE:

```
conf t
!
interface pppoe1
ppp username teste
ppp password 1234
!
end
copy r s
```

### OBSERVAÇÕES: Cuidas as VLANs, deve manter 52 se 52 ou 25 para 25.

```
conf t
no interface pppoe1
!
no interface virtual-ethernet0/0/0.25
!
interface virtual-ethernet0/0/0.52
no multicast
pppoe 1
no shutdown
!
!
!
interface pppoe1
ip access-group bloqueio in
ip address negotiated
ip nat masquerade out
ipv6 address autoconfig
ipv6 address dhcp pd Platina
ipv6 enable
multicast
ppp authentication pap
ppp ipcp default-route
ppp ipcp dns-request
ppp password tognG57LhAA
ppp username 95252045000160_4351
no shutdown
!
!
!
end
copy r s
```