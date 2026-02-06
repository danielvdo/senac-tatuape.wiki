### PROTOCOLOS

**ICMP** (PING) ---> teste de rede entre máquinas

**HTTP** (HyperText Transfer Protocol) - protocolo de internet não seguro

**HTTPS** (HyperText Transfer Protocol Secure) - protocolo de internet seguro

**TCP** (Transmission Control Protocol) ---> protocolo que vai e vem - se encarrega de entregar o pacote, garante que o site vai abrir por completo

**UDP** ---> pacotes que acontece em tempo real, entrega de forma rápida

**SMTP** --> protocolo  que enviar e-mails

**IMAP** --> protocolo que recebe e-mails

**DHCP** --> ele entrega IP para maquinas (computador) 

**DNS** ---> ele converte IP para nome ou inverso

**TFTP** (Trivial File Transfer Protocol) ---> protocolo de transferência de arquivo

**NTP** (Network Time Protocol) ---> sincroniza horário das maquinas (computador)

**SSH** (secure shell) ---> acesso remoto seguro a outro computador

**POP3** (post Office Protocol 3) ---> Receber Emails

---
### IPS SOBRE ELES

**IP fixo** ---> você configura manualmente, numero por numero

**IP dinamico** ---> configura automaticamente

**Conflito de IP** ---> quando o IP não reconhece

**DCP** ---> DCP entra os pacotes em segurança

---
### Portas

**HTTP/HTTPS** --> vai para porta 80 (que é a internet) ---- TCP

**SMTP/IMAP/POP3** --- porta 143 - TCP

**TFTP** ---> porta 69 --- TCP (para ele entregar os arquivos)

**DNS** ---> porta 53 ---- UDP/TCP

**SSH** ---> porta 22 ---- TCP

---

### PROBLEMAS

**CAMADAS OSI**

1- **Física** (Cabo, Wifi)

2- **Enlance** (Ethernet)

3- **Rede** (Ip,ICMP, Ping)

4- **Transporte** (TCP/UDP)

5- **Sessão** (Logon)

6- **Apresentação** (Imagens, Textos)

7- **Aplicação** (Https, DNS, SMTP) 

**OBS**: Estamos trabalhando mais 3,4 e 7

**Dicas:** primeiro fazer ping antes de fazer qualquer coisa para saber quais maquinas não está ping funcionando

---
### Exemplo de codigo para configurar o roteador 

``` Would you like to enter the initial configuration dialog? [yes/no]: no
Press RETURN to get started!

Router>
Router>enable
Router#configure terminal
Enter configuration commands, one per lin. End with CNTL/Z
Router(config) #username cliente privilege 15 secret 123456
Router(config) #line console 0
Router(config-line) #login local
Router(config-line) #exit
Router(config) #exit
Router#write memory
Router#exit

Router con0 is now available

Press RETURN to get started

User Access Verification

Username: cliente
Password: 

Router#configure terminal
Enter configuration commands, one per lin. End with CNTL/Z
Router(config) #hostname ROperadora
ROperadora(config) #interface gigabitEthernet 0/0
ROperadora(config-if) #ip address 192.168.0.2 255.255.255.0
ROperadora(config-if) #no shutdown

ROperadora(config-if) #
LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to up

LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to up

ROperadora(config-if) #exit
ROperadora(config) #ip dhcp excluded-address 192.168.0.2
ROperadora(config) #ip dhcp pool operadora
ROperadora(dhcp-config) #network 192.168.0.0 255.255.255.0
ROperadora(dhcp-config) #default-router 192.168.0.2
ROperadora(dhcp-config) #dns-server 8.8.8.8
ROperadora(dhcp-config) #
```