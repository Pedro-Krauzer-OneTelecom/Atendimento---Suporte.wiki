#### Abaixo uma tabela de fácil entendimento que mostra portas utilizadas nos serviços mais comuns que trafegam em nossa rede.

| Ação | Interface | Ponto_IP | Protocolo | Origem | Destino | Porta      | Descrição |
| ---- | --------- | -------- | --------- | ------ | ------- | ---------- | --------- |
| Pass | LAN       | IPv4     | ICMP      | LAN    | ANY     | *          | PING      |
| Pass | LAN       | IPv4     | TCP       | LAN    | ANY     | 21         | FTP       |
| Pass | LAN       | IPv4/6   | UDP       | LAN    | ANY     | 53         | DNS       |
| Pass | LAN       | IPv4/6   | TCP       | LAN    | ANY     | 80         | HTTP      |
| Pass | LAN       | IPv4/6   | UDP       | LAN    | ANY     | 123        | NTP       |
| Pass | LAN       | IPv4/6   | TCP       | LAN    | ANY     | 442        | HTTPS     |
| Pass | LAN       | IPv4     | TCP       | LAN    | ANY     | 110        | POP3      |
| Pass | LAN       | IPv4     | TCP       | LAN    | ANY     | 143        | IMAP4     |
| Pass | LAN       | IPv4     | TCP       | LAN    | ANY     | 465        | SMTP/SSL  |
| Pass | LAN       | IPv4     | TCP       | LAN    | ANY     | 587        | SMTP/TLS  |
| Pass | LAN       | IPv4     | TCP       | LAN    | ANY     | 993        | IMAP4/SSL |
| Pass | LAN       | IPv4     | TCP       | LAN    | ANY     | 995        | POP3/SSL  |
| Pass | LAN       | IPv4     | UDP       | LAN    | ANY     | 1194       | OPEN VPN  |
| Pass | LAN       | IPv4     | TCP       | LAN    | ANY     | 3306       | MySQL     |
| Pass | LAN       | IPv4     | UDP       | LAN    | ANY     | 3478-3481  | SKYPE     |
| Pass | LAN       | IPv4     | TCP/UDP   | LAN    | ANY     | 5938       | T Viewer  |