---
## Índice
1. [Sem acesso geral](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/N1---Procedimentos-Internet#sem-acesso-geral)
1. [Sem acesso cabo](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/N1---Procedimentos-Internet#sem-acesso-cabo)
1. [Sem acesso wifi](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/N1---Procedimentos-Internet#sem-acesso-wifi)
1. [Sem acesso/lentidão site específico](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/N1---Procedimentos-Internet#sem-acessolentid%C3%A3o-site-espec%C3%ADfico)
1. [Lentidão geral](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/N1---Procedimentos-Internet#lentid%C3%A3o-geral)
1. [Lentidão cabo](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/N1---Procedimentos-Internet#lentid%C3%A3o-cabo)
1. [Lentidão cabo](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/N1---Procedimentos-Internet#lentid%C3%A3o-wifi)
1. [Instabilidade/Quedas em geral](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/N1---Procedimentos-Internet#instabilidadequedas-em-geral)
1. [Não recebe velocidade contratada](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/N1---Procedimentos-Internet#n%C3%A3o-recebe-velocidade-contratada)
1. [Perguntas que devem ser respondidas para lentidão](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/N1---Procedimentos-Internet#perguntas-que-devem-ser-respondidas-para-lentid%C3%A3o)
1. [Perguntas que devem ser respondidas para sem acesso](https://github.com/Pedro-Krauzer-OneTelecom/Atendimento---Suporte/wiki/N1---Procedimentos-Internet#perguntas-que-devem-ser-respondidas-para-sem-acesso)
---

### Sem acesso geral
1. Validou se é rompimento?
1. Validou se cliente não está bloqueado?
1. Validou se é todos dispositivos ou só um/alguns?
1. Credencial do Cliente está ativa? Está conectada?
1. Efetuado ping dentro do nosso equipamento?
1. Se site específico, efetuado ping e tracert para esse site? Qual site?
1. Testado diretamente em nosso equipamento?
1. Se Huawei, criado WiFi de Teste para validação?
1. Cliente possui DMZ/Redir de Portas?
1. Validado equipamento e link do cliente? Temperatura, sinal da fibra?
1. Equipamento reiniciado?

### Sem acesso cabo
1. Validou equipamento e link do cliente? Temperatura, sinal da fibra?
1. Equipamentos do cliente passam por algum outro equipamento de rede antes de chegar na ONT?
1. Testou direto na ONT?
1. Validou internet funcionando pelo WiFi (Huawei)?
1. Equipamento reiniciado?

### Sem acesso wifi
1. Validou equipamento e link do cliente? Temperatura, sinal da fibra?
1. Validou uptime do equipamento?
1. Se Huawei, efetuado site survey na ONT?
1. Se Huawei, criado WiFi de teste para validar conexão?
1. Sem acesso a todos ou apenas um/alguns dispositivos?
1. Equipamento reiniciado?

### Sem acesso/lentidão site específico
1. Validou equipamento e link do cliente? Temperatura, sinal da fibra?
1. Cliente é CGNAT, DNAT, IP Fixo ou Público Dinâmico?
1. Testou com outra credencial em protocolo diferente (Se CGNAT, testar com IP Fixo ou Público Dinâmico / Se IP Fixo ou Público dinâmico, testar com CGNAT / Se DNAT, testar com um dos outros)?
1. Um dispositovo que não acesso ou está lento, ou é em todos?
1. Efetuado ping e tracert do equipamento do cliente e da nossa ONT?
1. Testado em outro link de internet? 4G, ou outro provedor?
1. Equipamento reiniciado?

### Lentidão geral
1. Validou equipamento e link do cliente? Temperatura, sinal da fibra?
1. Cliente possui DMZ/Redir de Portas?
1. É em um dispositivo ou todos do cliente?
1. Se cabo, testado diretamente em nosso equipamento?
1. Se WiFi, equipmaneto é nosso? Se Huawei, testado com uma rede de testes?
1. Se em um dispositivo, testado com outro?
1. Equipamento reiniciado?

### Lentidão cabo
1. Validou equipamento e link do cliente? Temperatura, sinal da fibra?
1. Cliente possui DMZ/Redir de Portas?
1. Equipamento direto em nossa ONT ou passa por uma rede interna?
1. Testado com outro equipamento?
1. Testado direto na ONT isolando rede interna?
1. Equipamento reiniciado?

### Lentidão wifi
1. Validou equipamento e link do cliente? Temperatura, sinal da fibra?
1. WiFi é de um equipamento do cliente ou é de um equipamento nosso?
1. Validou uptime do equipamento?
1. Se Huawei, efetuado site survey na ONT?
1. Se Huawei, criado WiFi de teste para validar conexão?
1. Sem acesso a todos ou apenas um/alguns dispositivos?
1. Equipamento reiniciado?

### Instabilidade/Quedas em geral
1. Validado equipamento e link do cliente? Temperatura e sinal da fibra?
1. Validado accounting da credencial do cliente?
1. Efetuado ping e tracert do equipamento do cliente e da nossa ONT?
1. Recriado interface WAN da conexão do cliente?
1. Se Parks, efetuado erase/reset na ONT?
1. Equipamento reiniciado?

### Não recebe velocidade contratada
1. Validado equipamento e link do cliente? Temperatura e sinal da fibra?
1. Valiado velocidade correta na credencial do cliente via ASR1002?
1. Efetuado teste com um computador cabeado direto em nossa ONT isolando a rede interna do cliente?
1. Dispositivo do cliente fast ou giga?
1. Se não possui dispositivos cabeados, instruído cliente referente as tecnologias wireless?
1. Reiniciado equipamento?

### Perguntas que devem ser respondidas para lentidão
1. Horário?
1. Quais dispositivos apresentam lentidão?
1. É somente em um site ou em todos?
1. Quantos computadores e/ou dispositivos estão conectados no momento?
1. É só em um computador ou em todos?
1. Cliente tem roteador WiFi?
1. Se Sim:
1. Verificar se lentidão é só na rede WiFi
1. Efetuar testes via cabo direto na ONU, após verificar Taxa de Download e Upload;
1. Se Não:
1. Efetuar testes via cabo direto na ONU, após verificar Taxa de Download e Upload;
1. Qual a banda contratada?
1. Nível de sinal na ONU IP da ONU?
1. Quanto tempo estava autenticado?

### Perguntas que devem ser respondidas para sem acesso
1. Desde qual horário?
1. Se é Parks: LED GPON aceso, apagado ou piscando?
1. Se é Huawei: LED LOSS aceso, piscando ou vermelho?
1. ONU está acessível?
1. Se sim:
1. Qual o nível de sinal?
1. Se há algum outro equipamento desligado (router do cliente, hub ou switch)?
1. Se ONU autentica e desautentica com frequência?
1. Se não:
1. Verificar se o conector da ONU não está quebrado e/ou desconectado
1. Se há algum cabo rompido na estrutura interna/externa do cliente
1. IP da ONU