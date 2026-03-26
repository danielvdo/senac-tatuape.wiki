# Velocidade de Internet

A velocidade da internet é sempre medida em *Megabits por segundo (Mb/s)*.  
Para converter para *Megabytes por segundo (MB/s)*, basta dividir por 8.

### Exemplo
600 Mbps/s ÷ 8 = 75 MB/s

Portanto:
> *1 MB/s = 8 MB/s*

## Download e Upload

- *Download* e *Upload* equilibrados são essenciais para *jogos online*.  
- Para *transmissões ao vivo (lives), o **upload* deve ser *alto* para evitar travamentos.  

## Tipo de Conexão

Prefira *fibra óptica, pois oferece **alta estabilidade e velocidade*.  
Entretanto, o desempenho pode variar conforme a *operadora*.

- *Exemplo (Vivo):* utiliza fibra óptica como principal meio de transmissão (WAN).  
- *Problemas na fibra:* responsabilidade da *operadora*.  
- *Problemas na rede interna (LAN):* responsabilidade do *usuário*.


## Velocidades Comuns

- *São Paulo:* velocidades acima de *500 Mb/s* são comuns.  
- *Outras regiões:* *100 Mb/s* já é considerado bom desempenho.

---
# Cabos de Rede (CAT)

“CAT” significa *Categoria*. Cada tipo define velocidade máxima e qualidade de transmissão.


## *CAT5e*
- *Tipo:* cabo mais antigo, porém eficiente.  
- *Significado de “e”*: versão aprimorada do CAT5.  
- *Distância máxima:* 100 metros.  
- *Velocidade máxima:* 1000 Mb/s (1 Gb/s).  
- *Preço médio:* R$ 1,00 por metro.  
- *Características:*
  - Fino e maleável.  
  - 4 pares de fios (8 fios no total).  
  - Fácil de passar em conduítes.


## *CAT6*
- *Tipo:* mais moderno e rápido.  
- *Distância máxima:* 100 metros.  
- *Velocidade máxima:* até 10.000 Mb/s (10 Gb/s).  
- *Preço médio:* R$ 3,00 por metro.  
- *Características:*
  - Cabo mais grosso, com separador plástico interno.  
  - Mais difícil de passar em tubulação.

> Para cabos acima de 100 metros, é necessário usar um *repetidor de sinal*.

---
# Normas Internacionais

### *Padrão 568A*
- Definição internacional para cores e pinagem dos cabos de rede.

### Estrutura dos cabos
- *CAT5e:* 4 pares (8 fios).  
- *1 bit =* unidade básica de informação (base 2 → 0 e 1).  
- *1 byte = 8 bits* (base 8).

---
# Conectores RJ45

Use o conector *compatível com o tipo de cabo*:
- *CAT5e → RJ45 CAT5e*  
- *CAT6 → RJ45 CAT6*

### Pinos e Funções (da esquerda para a direita)
| Pino | Função | Descrição |
|------|---------|-----------|
| 1 e 2 | TX | Transmissor |
| 3 e 6 | RX | Receptor |
| 4 e 5 | Fone / GND | Telefonia ou aterramento |
| 7 e 8 | GND | Aterramento |


## *Resumo*
- 1 MB/s = 8 Mb/s  
- Upload alto é essencial para jogos e lives.  
- Fibra óptica é a melhor opção de conexão.  
- Cabos CAT5e e CAT6 têm funções parecidas, mas o CAT6 é mais rápido e resistente.  
- Use conectores RJ45 corretos para evitar perda de sinal.

---
# Normas de Cabeamento de Rede – 568A, 568B e Crossover

As normas *568A* e *568B* definem a *ordem dos fios* dentro de um conector *RJ45, garantindo **padrão e compatibilidade* na montagem de cabos de rede Ethernet.


## O que são as normas 568A e 568B?

Essas normas padronizam a *disposição dos pares de fios* (de cores diferentes) em cabos de rede *CAT5e, **CAT6* e superiores.

## Norma 568A
- É a mais comum em *instalações residenciais*.
- Utilizada por padrão em *cabos CAT5e*.

## Norma 568B
- É a mais usada em *instalações comerciais e profissionais*.
- É *obrigatória* para cabos *CAT6* e superiores.


## Importante

- *Mantenha o mesmo padrão em todo o projeto.*  
  Se o projeto começou com a *norma 568A, continue **tudo em 568A*.  
  Se começou com *568B, mantenha **tudo em T568B*.  
- *Nunca misture as duas normas* no mesmo sistema, pois isso pode causar falhas na comunicação de rede.


## Norma Crossover

A *Norma Crossover* é usada para *conectar dois dispositivos do mesmo tipo diretamente*, sem a necessidade de um switch ou roteador (por exemplo, PC ↔ PC ou switch ↔ switch).

Ela serve como *ferramenta de teste ou ligação direta* entre equipamentos.

## Configuração do Cabo Crossover

- *Em uma ponta:* Norma *568A*  
- *Na outra ponta:* Norma *568B*

Isso faz com que os pares de *transmissão (TX)* e *recepção (RX)* se cruzem, permitindo a comunicação direta.


## Pinagem

| Função | Pinos | Norma 568A | Norma 568B |
|:--------|:------|:------------|:------------|
| *Transmissão (TX)* | 1, 2 | Branco/Verde – Verde | Branco/Laranja – Laranja |
| *Recepção (RX)* | 3, 6 | Branco/Laranja – Laranja | Branco/Verde – Verde |

No *cabo crossover, os fios de **TX e RX* são invertidos entre as pontas, possibilitando a troca direta de dados entre dois dispositivos sem intermediários.

## Dica Final

- Use *568B* em cabos *CAT6* e projetos novos.  
- Mantenha *um único padrão* em todo o cabeamento.  
- Utilize o *crossover* apenas para *testes ou conexões diretas* entre equipamentos.

---
# Cabo Rollover (Console)

O *cabo Rollover* é um tipo especial de cabo de rede usado, principalmente, para *conexões de console* em roteadores, switches e outros equipamentos de rede.  
Ele é diferente do cabo padrão, pois suas conexões são *invertidas (em espelho)*.


## Estrutura do Cabo

- *Norma:* Utiliza a *mesma norma 568B* em ambos os lados.  
- *Diferença:* Em um dos conectores, os fios seguem a *ordem espelhada* da norma 568B.

Ou seja, os pinos são invertidos de ponta a ponta — o *pino 1* de um lado se conecta ao *pino 8* do outro, e assim por diante.


## Conectores

O cabo pode utilizar:

- *RJ45 Passante:*  
  Facilita a montagem do conector, permitindo verificar a posição dos fios antes de crimpá-los.

- *M8V, Jack ou Keystone:*  
  Usados em painéis de rede ou tomadas modulares, garantindo melhor acabamento e organização.


## Dica Técnica

- O *Rollover* é *diferente do Crossover*:  
  - Rollover → fios completamente invertidos (espelhados).  
  - Crossover → apenas alguns fios trocam de posição (1↔3 e 2↔6).  
- É muito utilizado para *configurações diretas* de equipamentos de rede via *porta console*.

---
# Resumo

| Tipo de Cabo | Norma | Conexão | Uso Comum |
|:--------------|:--------|:------------|:-------------|
| Rollover | 568B (espelhado) | Invertido (1↔8, 2↔7...) | Console de switches e roteadores |
| Crossover | 568A ↔ 568B | Parcialmente cruzado | Conexão direta entre PCs ou roteadores |
| Direto (Padrão) | 568B ↔ 568B | Igual nas duas pontas | Conexão PC → Switch/Router |

---
# PROTOCOLOS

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


# PROBLEMAS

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
# Cisco - Comandos Básicos (Router domestico e Switch)

---

### Inicialização do Router

```text
Would you like to enter the initial configuration dialog? [yes/no]: no
Press RETURN to get started!
```

---

### Login no Router

```bash
Router> enable
Router# configure terminal
Router(config)# username cliente privilege 15 secret 123456

Router(config)# line console 0
Router(config-line)# login local
Router(config-line)# exit

Router(config)# exit
Router# write memory
Router# exit
```

Resultado:

```text
User Access Verification

Username: cliente
Password: 123456
```
---
### Configuração de Senha no Switch

```bash
SW(config)# enable secret senha123
SW(config)# enable password senha123

Switch(config)# line console 0
Switch(config-line)# password 654321
Switch(config-line)# login
```

Resultado:

```text
User Access Verification

Password: 654321
```
---

### Configuração de remover senha no Switch

```
SW(config)# no enable secret senha123
```
ou

```
SW(config)# no enable password senha123
```
---

### Configuração de Router (SP - 192.168.0.1)

```bash
Router> enable
Router# configure terminal
Router(config)# hostname RouterSP

RouterSP(config)# interface fastEthernet 0/0
RouterSP(config-if)# description Porta LAN de SP
RouterSP(config-if)# ip address 192.168.0.1 255.255.255.0 (IP do são paulo)
RouterSP(config-if)# no shutdown
RouterSP(config-if)# exit

RouterSP(config)# interface serial 0/0
RouterSP(config-if)# description Porta WAN que liga SP ao RJ
RouterSP(config-if)# ip address 100.100.10.1 255.0.0.0 (IP do são paulo que vai para o rio)
RouterSP(config-if)# no shutdown
RouterSP(config-if)# clock rate 256000
RouterSP(config-if)# bandwidth 256 (se caso tive duvida sobre bandwidth pode coloca bandwidth "?" para mostra o maximo que pode)
RouterSP(config-if)# exit

RouterSP(config)# router rip
RouterSP(config-router)# network 192.168.0.0 (coloca os IPs que estão no roteador)
RouterSP(config-router)# network 100.100.10.0 
RouterSP(config-router)# end

RouterSP# show running-config
RouterSP# copy running-config startup-config
RouterSP# reload

(OBS: não esquece de coloca o gateway nos computador exemplo: se for 192.168.0.10, deve coloca 192.168.0.1 no gateway do computador)
```
---
### Configurar Ethernet e IP no Router

```bash
Router# configure terminal
Router(config)# hostname ROperadora

ROperadora(config)# interface gigabitEthernet 0/0
ROperadora(config-if)# ip address 192.168.0.2 255.255.255.0
ROperadora(config-if)# no shutdown
```

Status esperado:

```text
LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to up
LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to up
```

---

### Configurar DHCP

```bash
ROperadora(config-if)# exit

ROperadora(config)# ip dhcp excluded-address 192.168.0.2

ROperadora(config)# ip dhcp pool operadora
ROperadora(dhcp-config)# network 192.168.0.0 255.255.255.0
ROperadora(dhcp-config)# default-router 192.168.0.2
ROperadora(dhcp-config)# dns-server 8.8.8.8
```

---

### Resetar Router

```bash
ROperadora# erase startup-config
ROperadora# reload
```

---

### Criar e Nomear VLAN

```bash
Switch# configure terminal

Switch(config)# vlan 10
Switch(config-vlan)# name NOMEdaVLAN

Switch(config-vlan)# end
```

ou

```
CTRL + Z
```

---

### Colocar Portas Ethernet na VLAN

```bash
Switch(config)# interface range fastEthernet 0/1-10

Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 10

Switch(config-if-range)# end
```

---

### Configurar Trunk (Switch ↔ Switch / Router)

```bash
Switch(config)# interface g0/1
Switch(config-if)# switchport mode trunk
Switch(config-if)# end
```

ou

```
CTRL + Z
```
---

### Configuração de EtherChannel

```bash
SW-A(config)# interface range gigabitEthernet 0/1-2
SW-A(config-if-range)# channel-group 1 mode active

SW-B(config)# interface range gigabitEthernet 0/1-2
SW-B(config-if-range)# channel-group 1 mode passive
```
---

### Modos de EtherChannel (LACP e PAgP)

LACP (padrão IEEE 802.3ad):

```bash
active   -> Inicia a negociação
passive  -> Apenas responde
```

Funciona:
- active + active
- active + passive

Não funciona:
- passive + passive

PAgP (Cisco):

```bash
desirable -> Inicia a negociação
auto      -> Apenas responde
```

Funciona:
- desirable + desirable
- desirable + auto

Não funciona:
- auto + auto

Resultado:

```text
Switch# show etherchannel
```

ou

```
Switch# show interfaces etherchannel
```
---

### Mostrar Informações da VLAN

```bash
Switch# show vlan brief
```

---

### Ver Configuração Atual

```bash
Switch# show running-config
```

ou

```bash
Switch# show run
```

---

### Salvar Configuração

```bash
Switch# write memory
```

ou

```bash
Switch# wr
```

Resultado:

```text
Building configuration...
[OK]
```
---

# IPv4 e Comunicação em Rede Local

## 1. IPv4 — Conceito Básico
O **IPv4 (Internet Protocol versão 4)** é o protocolo responsável por identificar dispositivos em uma rede por meio de endereços numéricos.

* **Capacidade:** Aproximadamente 4,3 bilhões de endereços.
* **Uso:** Essencial para redes locais (LAN).
* **Compatibilidade:** Windows 10, Windows 11 e sistemas legados.

> **Analogia:** O IPv4 funciona como o **número de uma casa**. Sem ele, não é possível entregar cartas (dados) corretamente.

---

## 2. Rede Local com Cabo Cross Over
Uma rede simples pode ser criada ligando **dois computadores diretamente**.

* **Cabo Cross Over:** Cruza os sinais de envio e recebimento.
* **Vantagem:** Dispensa o uso de roteadores ou switches para conexões ponto a ponto.



[Image of ethernet crossover cable wiring diagram]


---

## 3. Configurando IPv4 Manualmente no Windows

### Acessar as Configurações de Rede
1. Na barra de tarefas, clique em **“Exibir conexões de rede”**.
2. Clique com o botão direito em **Ethernet** → **Propriedades**.

### Configurar o IPv4
1. Selecione **Protocolo IP versão 4 (IPv4)** → **Propriedades**.
2. Marque **“Usar o seguinte endereço IP”**.
3. Preencha:
    * **Endereço IP:** `192.168.0.X` (X entre 1 e 254).
    * **Máscara de sub-rede:** `255.255.255.0`.
    * **Gateway:** Deixe em branco.

### Desativar o IPv6 (Opcional)
* Desmarque a opção **Protocolo IP versão 6 (IPv6)** na lista para simplificar a comunicação.

---

## 4. Conectando e Testando a Rede

### Exemplo de Configuração
* **PC 1:** `192.168.0.10`
* **PC 2:** `192.168.0.20`

### Liberando o Firewall (Ping)
1. Vá em **Windows Defender Firewall** → **Configurações Avançadas**.
2. Em **Regras de Entrada**, habilite:
    * `Compartilhamento de Arquivos e Impressoras (Solicitação de Eco – ICMPv4-In)`

---

## 5. Comandos de Rede (Prompt de Comando)

| Comando | Descrição |
| :--- | :--- |
| `ipconfig` | Exibe IP, máscara e gateway. |
| `ipconfig /all` | Mostra detalhes como o Endereço MAC. |
| `ipconfig /release` | Libera o endereço IP atual. |
| `ipconfig /renew` | Solicita um novo IP ao DHCP. |
| `ping <IP>` | Testa a conexão entre os dispositivos. |
| `ping -t <IP>`| Testa a conexão entre os dispositivos até cancelar (CTRL+C). |


## Conclusão
Com o IPv4 configurado e o firewall ajustado, a rede local está pronta para testes e compartilhamento de arquivos de forma segura e direta.

----

# Sobre Dynamic Host Configuration Protocol (DHCP)


### O que é DHCP?
O **DHCP** é um protocolo de serviço que automatiza a configuração de rede. Em vez de você ir em cada computador configurar o IP manualmente, o servidor DHCP (geralmente o roteador) "empresta" um endereço disponível para o dispositivo assim que ele se conecta.

## Estrutura e Distribuição de IPs

Ao configurar um servidor DHCP ou analisar uma rede, os endereços seguem uma hierarquia específica:

### 1. Endereço de Rede (`192.168.0.0`)
* **Função:** Identifica a rede em si.
* **Uso:** Nenhum dispositivo pode usar este IP; ele serve apenas para fins de roteamento e identificação lógica da "rua" onde os dispositivos moram.

### 2. Gateway Padrão (`192.168.0.1`)
* **Função:** É a "porta de saída" da rede.
* **Uso:** Geralmente é o endereço do seu **roteador**. Sempre que um computador quer acessar a internet ou outra rede, ele envia os dados para este endereço.

### 3. Escopo/Range do DHCP (`192.168.0.2` até `192.168.0.254`)
* **Função:** IPs disponíveis para os dispositivos.
* **Uso:** São os endereços que o servidor DHCP pode distribuir para computadores, celulares, TVs e impressoras.
* **Nota:** Se você configurar um IP manualmente (IP Estático), escolha um dentro desta faixa para garantir que ele consiga navegar.

### 4. Máscara de Sub-rede (`255.255.255.0`)
* **Função:** Define o tamanho da rede.
* **Uso:** Esta máscara específica (conhecida como /24) indica que os três primeiros números do IP devem ser iguais (`192.168.0`) para que os aparelhos se comuniquem, permitindo até 254 dispositivos na mesma rede.

### 5. Endereço de Broadcast (`192.168.0.255`)
* **Função:** Comunicação em massa.
* **Uso:** Quando um dispositivo precisa enviar uma informação para **todos** os outros na rede ao mesmo tempo, ele envia para este endereço. Também não pode ser atribuído a um computador específico.

---

## Resumo Visual da Configuração

| Item | Endereço / Valor | Observação |
| :--- | :--- | :--- |
| **Rede** | `192.168.0.0` | Identificador da rede (reservado) |
| **Gateway** | `192.168.0.1` | IP do Roteador |
| **Primeiro IP DHCP** | `192.168.0.2` | Primeiro dispositivo conectado |
| **Último IP DHCP** | `192.168.0.254` | Último dispositivo possível |
| **Broadcast** | `192.168.0.255` | Aviso para todos (reservado) |
| **Máscara** | `255.255.255.0` | Máscara padrão de Classe C |

---
**OBS:** Ao configurar o DHCP no seu roteador, certifique-se de que o Gateway (`.1`) não esteja dentro da lista de IPs que o DHCP distribui, para evitar conflitos de endereço IP na rede!

---

# Configuração do roteador

- para entra no site do roteador é só colocar `192.168.0.1` e você vai para o site do roteador para configurar ele
- você pode coloca senha ou troca, pode deixa os ip variando ou fixo

---

## Configuração DHCP no Windows (Cliente)

1- Na barra de tarefas, pesquise por “Exibir conexões de rede”

2- Clique com o botão direito em Ethernet → Propriedades

3- Selecione Protocolo IP Versão 4 (TCP/IPv4) → Propriedades

4- Marque:
* Obter um endereço IP automaticamente
* Obter o endereço dos servidores DNS automaticamente

5- Clique em OK e feche todas as janelas

---

## Renovando o IP no Windows

Abra o **Prompt de Comando (CMD)** e digite:

``ipconfig /release``

``ipconfig /renew``

* O computador libera o IP antigo
* Solicita um novo IP ao servidor DHCP
* Após isso, você já terá um novo endereço IP

**Analogia:**

É como devolver uma senha antiga e pegar uma nova na recepção.

### AVISO IMPORTANTE 
**Cuidado** ao configurar o roteador, a responsabilidade da configuração é sua, se caso da algum der algum problema, reseta ou chame um tecnico 

Tudo isso serve para não dá problemas no **IP**, exemplos:

* Montar redes corretamente
* Evitar conflitos de IP
* Gerenciar dispositivos com mais controle e eficiência

----

# IPv4 e IPv6
Tem a mesma função mas o IPv4 é mais usado para em casas e o outro é mais em empresas

## IPS do IPv4
<img width="386" height="147" alt="IPV4 - endereços privados" src="https://github.com/user-attachments/assets/120cbb12-9c81-4f78-ac53-70709ea33e28" />

