# Módulo 1 — Fundamentos de Redes

## 🎯 Ideia Principal

O curso **Fundamentos de Redes** ensina a base de como as redes funcionam (inclusive a Internet) e como configurar e resolver problemas em redes simples, especialmente em ambientes **SOHO (Small Office / Home Office)**.

---

# 1️⃣ O que este curso ensina

- Conceitos básicos de redes
- Como dispositivos se conectam
- Como configurar redes simples
- Como diagnosticar problemas de conectividade

### Dispositivos de rede

- Roteadores
- Switches
- Pontos de acesso
- Hosts (computadores, celulares, etc.)

💡 **Analogia:**  
Aprender redes é como aprender as **regras do trânsito** antes de dirigir.

- Estradas = redes  
- Veículos = dispositivos  
- Placas = protocolos  
- Engarrafamento = falhas na rede  

---

# 2️⃣ O que você será capaz de fazer

Ao terminar o curso você poderá:

- Explicar conceitos de comunicação em rede
- Identificar tipos de redes
- Configurar dispositivos móveis em Wi-Fi
- Configurar roteadores sem fio
- Explicar padrões e protocolos
- Entender mídias de rede
- Explicar comunicação Ethernet
- Explicar endereçamento IP
- Entender IPv4 e IPv6
- Configurar servidor DHCP
- Entender funcionamento de roteadores
- Explicar ARP
- Criar uma LAN
- Entender acesso a serviços da Internet
- Usar ferramentas de diagnóstico

---

# 🧠 Analogia de rede (condomínio)

| Elemento | Analogia |
|--------|--------|
| IP | Número do apartamento |
| DHCP | Portaria que entrega crachás |
| DNS | Lista de contatos |
| Roteador | Portão para a rua (Internet) |
| ARP | Interfone para descobrir quem mora em cada apartamento |

---

# 🌐 1.1 Tipos de Rede

Redes funcionam como uma **linguagem universal**, permitindo comunicação entre dispositivos no mundo inteiro.

Isso acontece porque existem **protocolos**.

## Protocolos

Protocolos são **regras de comunicação** que permitem que dispositivos diferentes se entendam.

💡 Analogia:  
Protocolos são como **regras de uma conversa**.

---

# 🧩 Aprender redes é como montar um quebra-cabeça

No começo:

- conceitos parecem confusos
- protocolos parecem muitos

Com o tempo:

- as peças se encaixam
- a visão completa aparece

---

# 🌍 1.1.2 Tudo está online

Hoje quase tudo está conectado à Internet.

Antes:

"Você está online?"

Hoje:

Assume-se que todos estão online.

Dispositivos conectados:

- smartphone
- notebook
- tablet
- smart TV

💡 Analogia:  
Internet virou como **energia elétrica** — só percebemos quando falta.

---

# 🌐 1.1.3 Quem é o dono da Internet?

❌ Ninguém é dono da Internet.

A Internet é uma **rede de redes**.

Ela funciona porque várias redes concordam em usar **protocolos e padrões comuns**.

💡 Analogia:

Internet = sistema de estradas

- cada cidade possui suas ruas
- mas todas seguem regras de trânsito

---

# 📡 Meios de transmissão

Os dados viajam por diferentes meios:

- Fibra óptica
- Cabos de rede
- Redes móveis
- Wi-Fi
- Satélites

💡 Analogia:

| Meio | Analogia |
|----|----|
| Fibra | Trem rápido |
| Wi-Fi | Moto |
| Satélite | Avião |

---

# 🖥️ 1.1.4 Redes locais

Redes podem variar de tamanho.

## Pequenas redes

Exemplo:

- casa
- pequenos escritórios

## Redes médias

- escolas
- empresas

## Redes grandes

- corporações
- Internet

💡 Analogia:

| Rede | Comparação |
|----|----|
| Pequena | Casa |
| Média | Prédio |
| Grande | Cidade |

---

# 🏠 Redes SOHO

**SOHO = Small Office / Home Office**

Funções:

- compartilhar Internet
- compartilhar arquivos
- compartilhar impressoras

---

# 🌍 Internet

A Internet conecta **milhões de redes locais**.

Por isso ela é chamada de:

**Rede de redes**

---

# 📱 1.1.5 Dispositivos móveis

Dispositivos móveis são uma das formas mais comuns de acessar a Internet.

## Exemplos

- Smartphone
- Tablet
- Smartwatch
- Smart glasses

### Smartphone

Funções:

- telefone
- GPS
- câmera
- internet
- aplicativos

💡 Analogia:  
Smartphone é um **canivete suíço digital**.

---

# 🏠 1.1.6 Dispositivos domésticos conectados

Muitos dispositivos da casa podem se conectar à Internet.

Isso faz parte da **IoT**.

## Exemplos

- câmeras
- alarmes
- iluminação
- controle de temperatura
- eletrodomésticos
- Smart TVs
- consoles

💡 Analogia:

Casa inteligente = **central de controle no celular**

---

# 🌍 1.1.7 Outros dispositivos conectados

Além da casa, vários dispositivos usam Internet.

## Exemplos

### Carros inteligentes

Podem:

- acessar mapas
- enviar alertas
- integrar com smartphone

---

### RFID

Etiquetas que identificam objetos por **radiofrequência**.

Usadas em:

- logística
- estoque
- rastreamento

---

### Sensores e atuadores

Sensor:

mede algo

Exemplo:

- temperatura
- umidade
- vento

Atuador:

executa uma ação

Exemplo:

- ligar irrigação
- abrir válvula

---

# ❤️ Dispositivos médicos conectados

Exemplos:

- marcapassos
- bombas de insulina
- monitores hospitalares

Eles podem:

- enviar dados
- gerar alertas
- ajudar médicos

---

# 📊 1.2 Transmissão de dados

Dados são **informações que circulam pela rede**.

Quando você:

- envia mensagem
- posta foto
- faz upload

Você está transmitindo **dados**.

---

# 📊 Tipos de dados pessoais

## 1️⃣ Dados voluntários

Você fornece conscientemente.

Exemplos:

- cadastro
- fotos
- posts

---

## 2️⃣ Dados inferidos

São deduzidos a partir do comportamento.

Exemplos:

- hábitos de compra
- preferências

---

## 3️⃣ Dados observados

São coletados automaticamente.

Exemplos:

- localização do celular
- sensores

---

# 💻 1.2.2 O Bit

O **bit** é a menor unidade de informação.

Valores possíveis:

0  
1  

Isso é chamado de **binário**.

---

# Byte

1 byte = 8 bits

Exemplo:

01000001 = A  
00111001 = 9  
00100011 = #

---

# ASCII

Tabela que converte **bits em caracteres**.

Exemplo:

01000001 → A

---

# 📡 1.2.3 Transmissão de dados

Para viajar pela rede, os bits viram **sinais físicos**.

## Tipos de mídia

### Cabo de cobre
Usa **eletricidade**.

### Fibra óptica
Usa **luz**.

### Sem fio
Usa **ondas de rádio**.

---

# 🧠 Conceito fundamental

Uma rede precisa de:

- dispositivos
- meios de transmissão
- protocolos
- endereçamento
- serviços de rede

---

# 📌 Resumo final

A Internet é:

**uma rede de redes**

Ela conecta bilhões de dispositivos usando:

- protocolos
- infraestrutura física
- endereçamento IP

Tudo o que enviamos na rede vira **bits (0 e 1)** e viaja através de **cabos, fibra ou ondas de rádio**.

----

# Módulo 2 — Fundamentos de Redes

## 2.0 Introdução

---

# 2.1 Clientes e Servidores

## 2.1.1 Clientes e Servidores

### 🎯 Ideia Principal
Em redes modernas, um mesmo dispositivo (**host**) pode agir como **cliente**, **servidor** ou **os dois**, dependendo do software que está rodando.

- **Servidor** oferece serviços (web, e-mail, arquivos).
- **Cliente** solicita e usa esses serviços.

---

### 1️⃣ O que é um host

Um **host** é qualquer dispositivo conectado à rede capaz de enviar ou receber dados.

Exemplos:
- PC
- notebook
- smartphone
- servidor
- impressora de rede

Um host pode ser:

- **Cliente** → solicita serviços
- **Servidor** → fornece serviços
- **Ambos** → muito comum atualmente

💡 Analogia:  
Um host é como uma pessoa em um grupo: às vezes pede informação e às vezes fornece.

---

### 2️⃣ O que define cliente ou servidor

Quem define a função é **o software que está rodando**.

- Software que fornece serviço → servidor
- Software que solicita serviço → cliente

---

### 3️⃣ O que é um servidor

Um **servidor** é um host que executa software que fornece serviços para outros hosts.

Exemplos:

- Servidor Web → entrega páginas de sites
- Servidor de E-mail → armazena e envia e-mails
- Servidor de Arquivos → armazena arquivos

💡 Analogia:  
Servidor é como uma **lanchonete** que prepara e entrega pedidos.

---

### 4️⃣ O que é um cliente

Um **cliente** é um host com software que solicita serviços de um servidor.

Exemplos de clientes:

- Navegador web
- Aplicativo de e-mail
- Aplicativos de mensagens

💡 Analogia:  
Cliente é quem **faz o pedido**.

---

### 5️⃣ Exemplos práticos

#### Web

Cliente: navegador (Chrome, Edge, Firefox)

Processo:

Cliente → solicita página  
Servidor Web → envia a página

---

#### E-mail

Cliente: aplicativo de e-mail (ex.: Outlook)

Servidor de e-mail:

- armazena mensagens
- envia mensagens
- recebe mensagens

---

### 📌 Resumo

- Host pode ser cliente, servidor ou ambos
- Cliente solicita serviços
- Servidor fornece serviços
- Exemplos clássicos: **Web e E-mail**

---

# 2.1.2 Funções de Clientes e Servidores

### 🎯 Ideia Principal

Qualquer dispositivo que participa da comunicação em rede é um **host**.

No modelo cliente-servidor:

Cliente → solicita  
Servidor → responde

---

## Cliente

Host que solicita serviços.

Exemplos de software cliente:

- Navegador
- Aplicativo de e-mail
- Explorador de arquivos

---

## Servidor

Host que fornece serviços.

Exemplos:

- servidor web
- servidor de e-mail
- servidor de arquivos

Um servidor pode atender **vários clientes ao mesmo tempo**.

---

### Comunicação

Cliente → Internet → Servidor  
Servidor → resposta → Cliente

---

# 2.1.3 Redes Ponto-a-Ponto (P2P)

### 🎯 Ideia Principal

Em redes **P2P (Peer-to-Peer)** os computadores compartilham recursos diretamente entre si **sem servidor dedicado**.

---

## O que é P2P

Cada computador pode ser:

- cliente
- servidor
- ambos

---

## P2P simples

Dois computadores conectados diretamente.

Conexão:

- cabo de rede
- conexão sem fio

---

## P2P com vários computadores

Quando há vários dispositivos, normalmente usa-se:

- **switch**
- **roteador Wi-Fi**

---

## Desvantagem principal

O computador pode ficar mais lento porque:

- usa recursos para si
- atende solicitações de outros

---

## Vantagens

- fácil de configurar
- baixo custo
- simples

---

## Desvantagens

- sem administração central
- menor segurança
- pouca escalabilidade
- desempenho menor

---

# 2.1.4 Aplicações P2P

### 🎯 Ideia Principal

Em aplicações P2P cada dispositivo (**peer**) pode atuar **como cliente e servidor ao mesmo tempo**.

---

## Funcionamento

Cada peer pode:

- solicitar dados
- fornecer dados

---

## O que cada peer precisa

### Interface de usuário

Para o usuário interagir.

Exemplo:

- escolher arquivos
- enviar mensagens

### Serviço em segundo plano

Responsável por:

- responder solicitações
- receber dados
- manter conexões

---

## P2P híbrido

Algumas aplicações usam um **servidor de índice**.

Funcionamento:

1. Peer pergunta ao servidor onde está um recurso
2. Servidor responde com o endereço
3. Peer conecta diretamente ao outro peer

---

### Resumo

- P2P puro → comunicação direta
- P2P híbrido → servidor apenas localiza recursos

---

# 2.1.5 Múltiplas Funções na Rede

### 🎯 Ideia Principal

Um único dispositivo pode:

- rodar vários **servidores**
- rodar vários **clientes**
- atender várias conexões ao mesmo tempo

---

## Servidor atendendo vários clientes

Um servidor pode responder a múltiplas solicitações simultaneamente.

---

## Um computador com vários serviços

Pode rodar simultaneamente:

- servidor web
- servidor de arquivos
- servidor de e-mail

---

## Cliente usando vários serviços

Um computador pode acessar vários serviços ao mesmo tempo:

- e-mail
- navegador web
- streaming
- mensagens

---

# 2.2 Componentes de Rede

---

# 2.2.1 Símbolos de Infraestrutura de Rede

Diagramas de rede usam símbolos para representar equipamentos.

---

## Dispositivos intermediários

Equipamentos que conectam redes.

Exemplos:

- **Roteador**
- **Roteador sem fio**
- **Switch**
- **Access Point**

---

## Dispositivos finais

Equipamentos usados pelo usuário.

Exemplos:

- notebook
- smartphone
- impressora
- telefone IP

---

## Mídias de rede

Meios de transmissão de dados.

- LAN
- WAN
- Wireless
- Cloud

---

# 2.2.2 Infraestrutura de Rede

### 🎯 Ideia Principal

A infraestrutura de rede fornece o caminho para que dados viagem da origem ao destino.

---

## Três categorias principais

### Dispositivos finais

Onde os dados começam ou terminam.

Exemplos:

- computadores
- tablets
- telefones IP
- impressoras

---

### Dispositivos intermediários

Conectam e controlam o tráfego da rede.

Exemplos:

- roteadores
- switches
- firewall
- roteadores Wi-Fi

---

### Meios de rede

Caminho físico ou sem fio dos dados.

Exemplos:

- cabo Ethernet
- fibra óptica
- Wi-Fi

---

# 2.2.3 Dispositivos Finais

### 🎯 Ideia Principal

Dispositivos finais são **hosts na ponta da rede** onde a comunicação começa ou termina.

---

## Exemplos

- computadores
- servidores
- smartphones
- tablets
- impressoras
- câmeras
- telefones IP

---

## Origem e destino

Toda comunicação tem:

- host de origem
- host de destino

---

## Endereços

Cada dispositivo precisa de um endereço único para ser identificado.

Exemplo:

- endereço IP
- endereço MAC

Sem endereço → a rede não sabe onde entregar os dados.

---

# 2.3 Opções de Conectividade com ISP

---

# 2.3.1 Serviços ISP

### 🎯 Ideia Principal

Um **ISP (Internet Service Provider)** é o provedor que conecta sua rede à Internet.

---

## Função do ISP

Conectar:

Sua rede → Internet

---

## Exemplos de ISP

- provedores de cabo
- operadoras telefônicas
- redes celulares
- provedores independentes

---

## Serviços oferecidos

Além do acesso à internet, ISPs podem oferecer:

- contas de e-mail
- hospedagem de sites
- armazenamento em nuvem
- segurança
- backup

---

## Exemplos de serviços

- hospedagem web
- hospedagem FTP
- hospedagem de aplicações
- suporte técnico
- VoIP
- colocation

---

## Interconexão de ISPs

A Internet funciona porque muitos ISPs se conectam entre si.

Dados podem passar por **várias redes diferentes** até chegar ao destino.

---

## Backbone da Internet

O backbone é a infraestrutura principal da Internet.

Características:

- alta capacidade
- longas distâncias
- uso de **fibra óptica**

---

## Cabos submarinos

Para conectar continentes são usados **cabos de fibra óptica submarinos** que transportam enormes quantidades de dados.

---

### 📌 Resumo

- ISP conecta sua rede à Internet
- ISPs se interconectam globalmente
- Backbone usa principalmente fibra óptica
- Cabos submarinos conectam continentes

----

# Módulo 3

---

# 3.1 Redes Wireless

## 3.1.1 Tipos de redes sem fio

### 🎯 Ideia Principal
Um smartphone consegue usar várias redes sem fio diferentes, cada uma com alcance, frequência e regras próprias. No mesmo aparelho podem funcionar ao mesmo tempo:

- rede celular  
- Bluetooth  
- Wi-Fi  
- NFC (campo próximo)  
- GPS (sinais de satélite para localização)

---

### 1️⃣ Rede Celular (Operadora)

É a rede usada para:

- fazer ligações
- usar dados móveis (4G/5G)

Funciona através de **torres da operadora**, cobrindo grandes áreas.

O celular troca automaticamente de torre conforme você se move.

💡 **Analogia:**  
Como antenas de rádio espalhadas pela cidade. Conforme você anda, o sinal passa de uma antena para outra.

---

### 2️⃣ Bluetooth (curto alcance)

Usado para conectar dispositivos próximos:

- fones de ouvido
- caixas de som
- smartwatch
- teclado ou mouse

Tem alcance pequeno e baixo consumo de energia.

💡 **Analogia:**  
Uma conversa sussurrada entre dispositivos próximos.

---

### 3️⃣ Wi-Fi (rede local sem fio)

Rede sem fio comum em:

- casas
- escolas
- empresas

Conecta dispositivos a um **roteador** que fornece acesso à internet.

💡 **Analogia:**  
Como as ruas de um bairro que levam até uma rodovia (Internet).

---

### 4️⃣ NFC (Comunicação de Campo Próximo)

Tecnologia de distância extremamente curta.

Usada principalmente para:

- pagamento por aproximação
- pareamento rápido

💡 **Analogia:**  
Encostar um crachá no leitor.

---

### 5️⃣ GPS (localização por satélites)

Recebe sinais de satélites e calcula a posição do aparelho.

Permite:

- navegação
- mapas
- localização precisa

💡 **Analogia:**  
Como vários faróis no céu que ajudam o celular a descobrir sua posição.

---

### 6️⃣ Tudo ao mesmo tempo

O smartphone pode:

- navegar no Wi-Fi
- usar Bluetooth no fone
- usar GPS para mapa
- manter rede celular ativa

💡 **Analogia:**  
Como ouvir música, falar ao telefone e usar mapa ao mesmo tempo.

---

### 🧩 Conceito Fundamental

Rede sem fio não é uma única tecnologia.  
O smartphone possui **vários rádios internos**, cada um responsável por um tipo de comunicação.

---

### 📌 Resumo

| Tecnologia | Função |
|---|---|
| Celular | ligações e dados móveis |
| Bluetooth | acessórios próximos |
| Wi-Fi | rede local e internet |
| NFC | pagamento por aproximação |
| GPS | localização |

---

# 3.1.2 Interações de telefone celular com redes diferentes

### 🎯 Ideia Principal
O celular interage com várias redes para realizar tarefas do dia a dia como:

- ligações
- internet
- localização
- pagamentos

Isso acontece porque ele possui **vários rádios internos**.

---

### 1️⃣ Conversas (voz)

Permite ligar para:

- celulares
- telefones fixos
- empresas

Usa a rede da operadora.

💡 Analogia: walkie-talkie conectado às torres da operadora.

---

### 2️⃣ Dados móveis

Internet quando não há Wi-Fi.

Utiliza a infraestrutura da operadora.

💡 Analogia: rodovia da operadora para chegar à Internet.

---

### 3️⃣ Wi-Fi

Conexão com redes locais como:

- casa
- escola
- cafés
- empresas

💡 Analogia: ruas do bairro que levam até a internet.

---

### 4️⃣ Localização (GPS)

Usado em:

- mapas
- navegação
- encontrar lugares próximos

💡 Analogia: bússola digital inteligente.

---

### 5️⃣ Pagamentos por aproximação

O celular pode pagar compras aproximando do terminal.

💡 Analogia: crachá digital.

---

### 🧩 Conceito Fundamental

O smartphone é **multi-rede**.

Ele usa a rede mais adequada para cada tarefa.

---

### 📌 Resumo

| Função | Tecnologia |
|---|---|
| ligações | rede celular |
| internet fora de casa | dados móveis |
| internet local | Wi-Fi |
| localização | GPS |
| pagamento | NFC |

---

# 3.1.3 Outras redes sem fio

### 🎯 Ideia Principal

Além da rede celular, o smartphone usa:

- GPS
- Wi-Fi
- Bluetooth
- NFC

Cada uma com finalidade diferente.

---

### 1️⃣ GPS

Usa satélites para calcular posição.

Precisão geralmente de **alguns metros**.

---

### 2️⃣ Wi-Fi

Conecta à rede local através de um **Access Point (AP)**.

Pode ser:

- doméstico
- empresarial
- hotspot público

---

### 3️⃣ Bluetooth

Tecnologia de curto alcance e baixo consumo.

Usada para:

- áudio
- acessórios
- dispositivos vestíveis

---

### 4️⃣ NFC

Comunicação de curtíssima distância.

Muito usada para:

- pagamentos
- autenticação rápida

---

### 🧩 Conceito Fundamental

O smartphone possui vários rádios especializados:

| Tecnologia | Função |
|---|---|
| GPS | localização |
| Wi-Fi | rede local |
| Bluetooth | acessórios |
| NFC | comunicação por aproximação |

---

# 3.2 Conectividade de dispositivo

---

# 3.2.1 Dispositivos Móveis e Wi-Fi

### 🎯 Ideia Principal

Dispositivos móveis permitem trabalhar e se comunicar de qualquer lugar.  
Sempre que possível é recomendado usar **Wi-Fi**, pois pode economizar dados móveis e bateria.

---

### 1️⃣ Mobilidade

Com Wi-Fi é possível:

- estudar
- enviar trabalhos
- acessar conteúdo
- participar de aulas online

Tudo sem cabo de rede.

---

### 2️⃣ Vantagens do Wi-Fi

- não usa dados móveis
- pode consumir menos bateria
- normalmente é mais estável

---

### 3️⃣ Segurança no Wi-Fi

Especialmente importante em redes públicas.

Cuidados principais:

- não enviar senha em texto simples
- usar VPN para dados sensíveis
- proteger rede doméstica
- usar WPA2 ou WPA3

---

### 📌 Resumo

Boas práticas:

- usar Wi-Fi sempre que possível
- usar criptografia
- usar VPN em redes públicas
- manter rede doméstica protegida

---

# 3.2.2 Configurações de Wi-Fi

### 🎯 Ideia Principal

Android e iOS possuem processo semelhante para conectar ao Wi-Fi.

Passos básicos:

1. ligar Wi-Fi
2. escolher rede
3. digitar senha

---

### Funcionamento

Quando você sai do alcance do Wi-Fi:

- o celular tenta outro Wi-Fi
- se não encontrar usa dados móveis

---

### Reconexão automática

O celular lembra redes usadas anteriormente.

Quando você volta ao local, ele reconecta automaticamente.

---

# 3.2.3 Configurar Conectividade Wi-Fi Manualmente

### 🎯 Ideia Principal

Quando a rede não aparece na lista, pode ser necessário configurar manualmente.

---

### Possíveis motivos

- SSID oculto
- auto-conexão desligada
- erro na senha
- tipo de segurança incorreto

---

### SSID

SSID = **nome da rede Wi-Fi**

Deve ser digitado exatamente igual ao roteador.

---

### Conectar manualmente (Android)

1. Configurações  
2. Wi-Fi  
3. Adicionar rede  
4. Digitar SSID  
5. Escolher segurança  
6. Digitar senha  
7. Conectar

---

### Conectar manualmente (iOS)

1. Configurações  
2. Wi-Fi  
3. Outra rede  
4. Digitar SSID  
5. Escolher segurança  
6. Digitar senha  
7. Conectar

---

# 3.2.5 Configuração de Bluetooth em laptop Windows

### 🎯 Ideia Principal

Para usar Bluetooth em um laptop:

1. ligar Bluetooth
2. colocar dispositivo em modo de emparelhamento
3. adicionar dispositivo no Windows

---

### Caminhos para acessar Bluetooth

1️⃣ Central de Ações  
2️⃣ Painel de Controle  
3️⃣ Configurações → Dispositivos → Bluetooth

---

### Processo de conexão

1. ligar Bluetooth  
2. colocar acessório em modo de emparelhamento  
3. adicionar dispositivo  
4. selecionar o nome do dispositivo  
5. confirmar conexão

---

### Após o primeiro pareamento

O Windows geralmente reconecta automaticamente.

---

# 3.2.6 Conectividade Simples com Bluetooth

### 🎯 Ideia Principal

Bluetooth permite conexão simples e sem fio entre dispositivos próximos.

---

### Características

- curto alcance
- baixo consumo de energia
- conexão automática após pareamento
- pode conectar vários dispositivos

---

### Exemplos de uso

- fone de ouvido
- teclado ou mouse
- sistema de som
- alto-falante portátil
- compartilhamento de internet

---

### Piconet

Um dispositivo pode coordenar até **8 dispositivos Bluetooth**.

---

# 3.2.7 Pareamento Bluetooth

### 🎯 Ideia Principal

Pareamento é quando dois dispositivos criam uma relação de confiança para se conectar.

---

### Etapas do pareamento

1. ativar Bluetooth
2. colocar dispositivo em modo detectável
3. procurar dispositivos
4. selecionar dispositivo
5. confirmar PIN (se necessário)

---

### Informações fornecidas pelo dispositivo

Durante a descoberta ele anuncia:

- nome
- tipo de dispositivo
- serviços disponíveis
- capacidades técnicas

---

### PIN

O PIN confirma que você deseja conectar os dispositivos.

Exemplos comuns:
- 0000
- 1234

Após o primeiro pareamento normalmente não é necessário digitar novamente.

---

### 🧩 Conceito Fundamental

Pareamento = cadastrar dispositivo  
Conexão = usar o dispositivo

Depois de pareado, o dispositivo costuma reconectar automaticamente quando estiver próximo.

Isso é possível porque possuem diferentes tecnologias de comunicação sem fio integradas:

- Wi-Fi
- Bluetooth
- NFC
- GPS
- Rede celular

----

# Módulo 4 — Equipamentos de Rede

---

# 4.1 Introdução aos Equipamentos de Rede

## 🎯 Ideia Principal

Equipamentos de rede são dispositivos usados para conectar computadores e permitir a comunicação entre eles.

Eles fazem parte da **infraestrutura da rede** e garantem que os dados cheguem ao destino correto.

Esses equipamentos podem ser classificados em dois tipos:

- equipamentos **passivos**
- equipamentos **ativos**

---

# 4.2 Equipamentos Passivos

## 🎯 Ideia Principal

Equipamentos passivos não processam sinais nem precisam de energia elétrica.  
Eles apenas **organizam ou conduzem a conexão física da rede**.

---

## Exemplos

### Patch Panel

Painel usado para organizar cabos de rede em racks.

Funções:

- organizar cabeamento
- facilitar manutenção
- permitir mudanças na rede

💡 Analogia:  
Como um **quadro de distribuição de cabos**.

---

### Rack

Estrutura metálica usada para armazenar equipamentos de rede.

Pode conter:

- switches
- roteadores
- patch panels
- servidores

💡 Analogia:  
Uma **estante para equipamentos de rede**.

---

### Cabos de rede

Transportam os dados entre os dispositivos.

Tipos comuns:

- cabo de par trançado (Ethernet)
- fibra óptica
- cabo coaxial

---

# 4.3 Equipamentos Ativos

## 🎯 Ideia Principal

Equipamentos ativos **processam sinais e controlam o tráfego de dados** na rede.

Eles precisam de **energia elétrica** para funcionar.

---

# 4.4 Repetidor

## Função

Amplificar o sinal da rede para aumentar o alcance.

Quando o sinal enfraquece, o repetidor:

1. recebe o sinal
2. regenera o sinal
3. retransmite o sinal

💡 Analogia:  
Como um **alto-falante que repete a mensagem mais alto**.

---

# 4.5 Hub

## 🎯 Ideia Principal

O hub conecta vários dispositivos na rede.

Porém ele **não sabe para quem enviar os dados**, então envia para todos.

Funcionamento:

1. recebe dados
2. envia para todas as portas

Problema:

- gera muito tráfego
- baixa eficiência

Por isso é considerado **tecnologia antiga**.

---

# 4.6 Bridge

## 🎯 Ideia Principal

A bridge conecta dois segmentos de rede e ajuda a controlar o tráfego.

Funções:

- dividir redes
- reduzir colisões
- filtrar tráfego

Ela analisa **endereços MAC** para decidir para onde enviar dados.

---

# 4.7 Switch

## 🎯 Ideia Principal

O switch é uma evolução da bridge e é o equipamento mais comum em redes locais.

Funções:

- conectar dispositivos em uma LAN
- encaminhar dados corretamente
- reduzir colisões

Funcionamento:

1. lê endereço MAC
2. consulta tabela interna
3. envia apenas para o destino correto

💡 Analogia:  
Como um **porteiro que sabe exatamente em qual apartamento entregar a encomenda**.

---

# 4.8 Roteador

## 🎯 Ideia Principal

O roteador conecta **redes diferentes**.

Exemplo:

Rede da casa → Internet.

Funções:

- encaminhar pacotes entre redes
- escolher melhor caminho
- fornecer acesso à internet

Também pode oferecer:

- DHCP
- Wi-Fi
- firewall

---

# 4.9 Modem

## 🎯 Ideia Principal

O modem conecta a rede doméstica ao provedor de internet (ISP).

Função principal:

converter sinais da rede para sinais usados pela operadora.

Exemplo:

- cabo
- fibra
- DSL

💡 Analogia:  
Como um **tradutor entre sua rede e a rede da operadora**.

---

# 4.10 Gateway

## 🎯 Ideia Principal

Um gateway conecta redes que usam **protocolos diferentes**.

Ele traduz dados entre sistemas distintos.

Exemplo:

- rede interna → internet
- sistemas com protocolos diferentes

---

# 4.11 Transceiver

## 🎯 Ideia Principal

Um transceiver é um dispositivo que **transmite e recebe sinais**.

Funções:

- converter tipos de sinal
- permitir diferentes tipos de mídia

Exemplo:

fibra óptica ↔ cabo Ethernet.

---

# 📌 Resumo do Módulo

| Equipamento | Função |
|---|---|
| Repetidor | amplifica sinal |
| Hub | envia dados para todos |
| Bridge | conecta segmentos |
| Switch | encaminha dados corretamente |
| Roteador | conecta redes diferentes |
| Modem | conecta à internet |
| Gateway | traduz protocolos |
| Transceiver | converte sinais |

---

# 🧠 Conceito Final

Uma rede funciona porque vários equipamentos trabalham juntos:

- dispositivos finais
- equipamentos ativos
- equipamentos passivos
- cabos e meios de transmissão

Esses elementos formam a **infraestrutura de rede**.

----

# Módulo 5 — Serviços de Rede

---

# 5.1 Serviços de Rede

## 🎯 Ideia Principal

Serviços de rede são funções executadas por servidores para permitir que dispositivos comuniquem-se e utilizem recursos da rede.

Eles ajudam a:

- identificar dispositivos
- localizar serviços
- atribuir endereços IP
- acessar sites e aplicações

Esses serviços são fundamentais para o funcionamento da internet e das redes locais.

---

# 5.2 DNS (Domain Name System)

## 🎯 Ideia Principal

O DNS é responsável por **traduzir nomes de domínio em endereços IP**.

Computadores se comunicam usando IP, mas humanos usam nomes.

Exemplo:

www.google.com

O DNS traduz para algo como:

142.250.190.14


---

## Funcionamento

1. usuário digita o endereço do site
2. o computador consulta o servidor DNS
3. o DNS retorna o endereço IP
4. o navegador conecta ao servidor

---

## Analogia

DNS funciona como **uma lista telefônica da internet**.

Você procura o nome → recebe o número.

---

# 5.3 DHCP (Dynamic Host Configuration Protocol)

## 🎯 Ideia Principal

O DHCP atribui automaticamente configurações de rede aos dispositivos.

Sem DHCP seria necessário configurar manualmente cada computador.

---

## Informações fornecidas pelo DHCP

- endereço IP
- máscara de rede
- gateway padrão
- servidor DNS

---

## Funcionamento

Quando um dispositivo entra na rede:

1. envia pedido DHCP
2. servidor DHCP responde
3. endereço IP é atribuído automaticamente

---

## Vantagens

- configuração automática
- menos erros humanos
- gerenciamento centralizado

---

# 5.4 NAT (Network Address Translation)

## 🎯 Ideia Principal

NAT permite que **vários dispositivos compartilhem um único IP público**.

Isso é muito usado em redes domésticas.

---

## Exemplo

Na sua casa podem existir vários dispositivos:

- notebook
- celular
- videogame
- smart TV

Todos usam **um único IP público** na internet.

O roteador usa NAT para traduzir os endereços internos.

---

## Analogia

Como um **porteiro de prédio**.

Todos os moradores usam o mesmo endereço do prédio,  
mas o porteiro sabe qual apartamento receberá a encomenda.

---

# 5.5 Servidores Web

## 🎯 Ideia Principal

Servidores web armazenam e entregam páginas da internet.

Quando você acessa um site:

1. navegador envia solicitação
2. servidor responde com a página

---

## Protocolos usados

- HTTP
- HTTPS

---

## Exemplo de acesso

Cliente (navegador)
↓
Servidor Web
↓
Página HTML enviada


---

# 5.6 Servidores de E-mail

## 🎯 Ideia Principal

Servidores de e-mail permitem enviar e receber mensagens eletrônicas.

---

## Protocolos comuns

| Protocolo | Função |
|---|---|
| SMTP | enviar e-mails |
| POP3 | baixar e-mails |
| IMAP | sincronizar e-mails |

---

## Funcionamento simplificado

1. usuário envia e-mail
2. servidor SMTP envia mensagem
3. servidor de destino recebe
4. destinatário acessa pelo POP3 ou IMAP

---

# 5.7 Servidores de Arquivo

## 🎯 Ideia Principal

Permitem compartilhar arquivos entre dispositivos da rede.

---

## Exemplos de uso

- empresas
- escolas
- redes domésticas

Usuários podem:

- enviar arquivos
- baixar arquivos
- acessar pastas compartilhadas

---

# 5.8 Serviços de Rede na Infraestrutura

Uma rede moderna normalmente possui vários serviços ao mesmo tempo.

Exemplo de rede empresarial:

- servidor DNS
- servidor DHCP
- servidor Web
- servidor de arquivos
- servidor de e-mail

Esses serviços trabalham juntos para manter a rede funcionando.

---

# 📌 Resumo do Módulo

| Serviço | Função |
|---|---|
| DNS | traduz nomes em IP |
| DHCP | atribui IP automaticamente |
| NAT | compartilha IP público |
| Web Server | hospeda sites |
| Mail Server | envia e recebe e-mails |
| File Server | compartilha arquivos |

---

# 🧠 Conceito Final

Serviços de rede tornam possível que dispositivos:

- encontrem outros dispositivos
- recebam endereços IP
- acessem sites
- troquem mensagens
- compartilhem arquivos

Eles são essenciais para o funcionamento da internet e das redes corporativas.

----

# Módulo 6 — Segurança de Redes

---

# 6.1 Segurança em Redes

## 🎯 Ideia Principal

Segurança de redes envolve proteger:

- dispositivos
- dados
- usuários
- serviços

contra acessos não autorizados, ataques ou falhas.

A segurança é essencial para manter a **confidencialidade, integridade e disponibilidade** das informações.

---

# 6.2 Tipos de ameaças

## 🎯 Ideia Principal

Uma ameaça é qualquer situação que possa comprometer a segurança da rede.

---

## Principais ameaças

### Malware

Programas maliciosos criados para causar danos.

Tipos comuns:

- vírus
- worms
- trojans
- spyware
- ransomware

---

### Ataques de rede

Tentativas de explorar falhas na rede.

Exemplos:

- ataque de negação de serviço (DoS)
- interceptação de dados
- acesso não autorizado

---

### Engenharia social

Quando o atacante manipula pessoas para obter informações.

Exemplo:

- phishing
- mensagens falsas
- e-mails fraudulentos

---

# 6.3 Firewall

## 🎯 Ideia Principal

Firewall é um sistema que controla o tráfego entre redes.

Ele permite ou bloqueia conexões de acordo com regras de segurança.

---

## Funcionamento

1. dispositivo tenta acessar a rede
2. firewall analisa a solicitação
3. decide permitir ou bloquear

---

## Tipos de firewall

| Tipo | Descrição |
|---|---|
| Firewall de rede | protege toda a rede |
| Firewall de host | protege um computador específico |

---

# 6.4 Criptografia

## 🎯 Ideia Principal

Criptografia protege dados transformando informações em códigos.

Somente quem possui a chave correta pode ler os dados.

---

## Exemplo

Quando você acessa um site seguro: **https://**

O **HTTPS** utiliza criptografia para proteger a comunicação.

---

## Benefícios

- protege dados sensíveis
- impede interceptação
- aumenta segurança da comunicação

---

# 6.5 Autenticação

## 🎯 Ideia Principal

Autenticação verifica a identidade do usuário.

---

## Métodos comuns

### Senha

Método mais simples e comum.

---

### Autenticação em dois fatores (2FA)

Combina duas formas de verificação:

- senha
- código temporário
- biometria

---

### Biometria

Identificação através de características físicas.

Exemplos:

- impressão digital
- reconhecimento facial

---

# 6.6 Boas práticas de segurança

## 🎯 Ideia Principal

A segurança da rede depende tanto da tecnologia quanto do comportamento dos usuários.

---

## Boas práticas

- usar senhas fortes
- manter sistemas atualizados
- evitar redes Wi-Fi desconhecidas
- utilizar antivírus
- usar firewall
- realizar backups regularmente

---

# 6.7 Atualizações e patches

Fabricantes lançam atualizações para corrigir falhas de segurança.

Essas correções são chamadas de **patches**.

Manter sistemas atualizados ajuda a evitar ataques.

---

# 📌 Resumo do Módulo

| Conceito | Função |
|---|---|
| Segurança de rede | proteger dados e dispositivos |
| Malware | software malicioso |
| Firewall | controla tráfego da rede |
| Criptografia | protege dados |
| Autenticação | verifica identidade |
| Boas práticas | reduzem riscos |

---

# 🧠 Conceito Final

Uma rede segura depende da combinação de:

- tecnologias de proteção
- configuração correta dos sistemas
- comportamento responsável dos usuários

Segurança não é apenas um produto, mas **um processo contínuo**.