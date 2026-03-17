# Módulo 1 — Fundamentos de Redes

Fundamentos de redes tratam dos conceitos básicos que permitem a comunicação entre dispositivos em uma rede de computadores. 
Uma rede é formada por vários dispositivos conectados que podem compartilhar dados, recursos e serviços.

Entre os principais objetivos de uma rede estão:

- Compartilhamento de arquivos
- Compartilhamento de impressoras
- Comunicação entre usuários
- Acesso à internet
- Centralização de dados

**Rede de computadores** é um conjunto de dispositivos interligados capazes de trocar informações utilizando regras chamadas protocolos.

Dispositivos presentes em uma rede podem incluir:

- Computadores
- Servidores
- Roteadores
- Switches
- Access Points
- Dispositivos móveis


Tipos de Redes

Existem diferentes tipos de redes dependendo do tamanho e da área que cobrem.

**LAN (Local Area Network)**  
Rede local utilizada em ambientes pequenos como casas, escolas ou empresas.

**MAN (Metropolitan Area Network)**  
Rede que cobre uma área maior como uma cidade.

**WAN (Wide Area Network)**  
Rede de longa distância que conecta redes menores.  
A **internet** é o maior exemplo de WAN existente.


Componentes de uma Rede

Para que uma rede funcione corretamente são necessários diversos componentes.

**Dispositivos finais**

São os dispositivos utilizados pelos usuários.

Exemplos:

- Computadores
- Smartphones
- Tablets
- Impressoras de rede


**Dispositivos intermediários**

São responsáveis por encaminhar os dados dentro da rede.

Exemplos:

- **Switch** – conecta dispositivos dentro da mesma rede local.
- **Roteador** – conecta redes diferentes e direciona o tráfego.
- **Access Point** – permite conexão sem fio.


**Meios de transmissão**

São os caminhos pelos quais os dados trafegam.

Podem ser:

- Cabos de rede (Ethernet)
- Fibra óptica
- Redes sem fio (Wi-Fi)


Comunicação em Rede

A comunicação entre dispositivos ocorre através do envio de dados chamados **pacotes**.

Esses pacotes seguem regras chamadas **protocolos de rede**.

Alguns protocolos importantes incluem:

- **IP (Internet Protocol)** – identifica os dispositivos na rede.
- **TCP (Transmission Control Protocol)** – garante entrega confiável dos dados.
- **UDP (User Datagram Protocol)** – comunicação mais rápida porém sem confirmação de entrega.
- **HTTP / HTTPS** – comunicação usada na web.


Endereçamento em Rede

Cada dispositivo conectado a uma rede precisa de um identificador único chamado **endereço IP**.

Existem duas versões principais:

**IPv4**

Formato mais antigo e mais comum.

Exemplo:

192.168.1.1

Possui aproximadamente **4 bilhões de endereços possíveis**.


**IPv6**

Criado para substituir o IPv4 devido à escassez de endereços.

Exemplo:

2001:0db8:85a3:0000:0000:8a2e:0370:7334

Possui um número extremamente grande de combinações de endereços.


Importância das Redes

As redes são fundamentais para o funcionamento da internet e de praticamente todos os sistemas modernos.

Elas permitem:

- Comunicação global
- Compartilhamento de informações
- Serviços online
- Computação em nuvem
- Infraestruturas corporativas

Sem redes de computadores não seria possível utilizar a internet como conhecemos hoje.

----

# Módulo 2 — Protocolos e Comunicação em Redes

Neste módulo são apresentados os **protocolos de rede** e como eles permitem que diferentes dispositivos consigam se comunicar corretamente dentro de uma rede.

Protocolos são **regras e padrões de comunicação** que definem como os dados são enviados, recebidos e interpretados entre computadores.

Sem protocolos, cada dispositivo utilizaria uma forma diferente de comunicação e os sistemas não conseguiriam trocar informações.


Protocolos de Rede

Um protocolo define diversos aspectos da comunicação, como:

- formato das mensagens
- ordem de envio dos dados
- controle de erros
- controle de fluxo
- confirmação de entrega

Essas regras permitem que dispositivos de fabricantes diferentes consigam se comunicar dentro da mesma rede.

Alguns dos protocolos mais importantes incluem:

**IP (Internet Protocol)**  
Responsável pelo **endereçamento e encaminhamento dos pacotes** pela rede.

**TCP (Transmission Control Protocol)**  
Garante que os dados cheguem corretamente ao destino, realizando controle de erros e retransmissão quando necessário.

**UDP (User Datagram Protocol)**  
Protocolo mais simples e rápido que o TCP, porém **não garante a entrega dos dados**.

Ele é utilizado em aplicações que priorizam velocidade, como streaming e jogos online.

**HTTP (Hypertext Transfer Protocol)**  
Protocolo utilizado para comunicação entre **navegadores e servidores web**.

**HTTPS**  
Versão segura do HTTP que utiliza **criptografia para proteger os dados transmitidos**. :contentReference[oaicite:1]{index=1}

**DNS (Domain Name System)**  
Responsável por **traduzir nomes de domínio em endereços IP**.

Exemplo:

google.com → 142.250.x.x

**FTP (File Transfer Protocol)**  
Utilizado para **transferência de arquivos entre computadores**.


Camadas de Comunicação

A comunicação em redes ocorre através de um sistema organizado em **camadas**.

Cada camada possui uma função específica e trabalha em conjunto com as outras para permitir a comunicação completa entre dispositivos.

Esse conceito é utilizado no **modelo OSI** e no **modelo TCP/IP**.


Modelo OSI

O **modelo OSI (Open Systems Interconnection)** foi criado para padronizar a comunicação em redes de computadores.

Ele divide o processo de comunicação em **7 camadas**. :contentReference[oaicite:2]{index=2}

As camadas são:

Camada Física  
Responsável pela transmissão de **bits através do meio físico**, como cabos ou sinais sem fio.

Camada de Enlace de Dados  
Responsável pela **transmissão confiável de dados dentro da rede local**, utilizando endereços MAC e controle de erros.

Camada de Rede  
Responsável pelo **endereçamento lógico e roteamento dos pacotes** na rede.

Camada de Transporte  
Responsável por **garantir a entrega correta dos dados entre origem e destino**.

Camada de Sessão  
Responsável por **estabelecer, manter e encerrar sessões de comunicação** entre aplicações.

Camada de Apresentação  
Responsável pela **formatação, compressão e criptografia dos dados**.

Camada de Aplicação  
Interface entre os **programas utilizados pelo usuário e a rede**.


Modelo TCP/IP

O modelo **TCP/IP** é o modelo utilizado na prática pela internet.

Ele possui menos camadas que o OSI, pois algumas funções foram agrupadas.

As principais camadas são:

Aplicação  
Inclui protocolos utilizados diretamente por programas, como:

- HTTP
- FTP
- DNS
- SMTP
- SSH

Transporte  
Responsável pela comunicação entre processos.

Protocolos principais:

- **TCP**
- **UDP**

Internet  
Responsável pelo **endereçamento e roteamento dos pacotes**.

Protocolos importantes:

- IP
- ICMP
- ARP

Acesso à Rede  
Responsável pela comunicação com o **meio físico da rede**, como Ethernet e Wi-Fi.


Encapsulamento de Dados

Quando os dados são enviados pela rede, eles passam por várias camadas.

Cada camada adiciona informações de controle ao pacote.

Esse processo é chamado de **encapsulamento**.

A sequência normalmente é:

Aplicação  
↓  
Transporte  
↓  
Internet  
↓  
Enlace  
↓  
Física

No destino ocorre o processo inverso chamado **desencapsulamento**, onde cada camada remove suas informações até que os dados cheguem à aplicação final.


Importância dos Protocolos

Os protocolos são fundamentais para o funcionamento das redes modernas.

Eles permitem:

- comunicação entre dispositivos diferentes
- transmissão confiável de dados
- organização do tráfego na rede
- funcionamento da internet
- integração de sistemas e aplicações

Sem protocolos padronizados, a comunicação em redes de computadores não seria possível.

----

# Módulo 3 — Endereçamento IP e Sub-redes

Neste módulo são estudados os **conceitos de endereçamento IP**, que permitem identificar cada dispositivo dentro de uma rede.

Todo equipamento conectado a uma rede precisa possuir um **endereço IP único**, que funciona como uma identificação lógica para que os dados sejam enviados ao destino correto.

O endereço IP é utilizado pelos dispositivos de rede, como **roteadores e switches**, para determinar o caminho que os pacotes devem seguir até chegar ao destino.


Endereço IP

Um **endereço IP (Internet Protocol Address)** é um número que identifica um dispositivo em uma rede.

Ele permite que computadores, servidores, celulares e outros equipamentos consigam **enviar e receber informações através da rede**.

Existem duas versões principais de IP utilizadas atualmente:

**IPv4**

O IPv4 é o formato mais antigo e ainda o mais utilizado.

Ele possui **32 bits**, divididos em quatro partes chamadas de octetos.

Cada octeto pode ter valores de **0 até 255**.

Exemplo de endereço IPv4:

192.168.1.1

Esse formato permite aproximadamente **4,3 bilhões de endereços únicos**, o que acabou se tornando insuficiente com o crescimento da internet.

**IPv6**

O IPv6 foi criado para resolver a limitação de endereços do IPv4.

Ele utiliza **128 bits**, permitindo uma quantidade extremamente maior de endereços disponíveis.

Exemplo de endereço IPv6:

2001:0db8:85a3:0000:0000:8a2e:0370:7334

O IPv6 também traz melhorias como:

- melhor eficiência de roteamento
- autoconfiguração de rede
- maior segurança


Estrutura do Endereço IP

Um endereço IP é dividido em duas partes principais:

**Parte da rede (Network)**  
Identifica a rede à qual o dispositivo pertence.

**Parte do host (Host)**  
Identifica o dispositivo específico dentro da rede.

Essa divisão permite organizar redes grandes em **estruturas hierárquicas**, facilitando o roteamento de dados.


Máscara de Sub-rede

A **máscara de sub-rede** é utilizada para determinar qual parte do endereço IP representa a rede e qual parte representa o host.

Exemplo:

IP: 192.168.1.10  
Máscara: 255.255.255.0

Nesse caso, os três primeiros octetos representam a rede e o último representa o host.

A máscara também pode ser representada no formato **CIDR**.

Exemplo:

192.168.1.10/24

O número **/24** indica que os primeiros 24 bits pertencem à rede.


Sub-redes

Uma **sub-rede (subnet)** é uma divisão de uma rede maior em redes menores.

Esse processo é chamado de **subnetting**.

O uso de sub-redes permite:

- melhor organização da rede
- redução de tráfego desnecessário
- maior controle administrativo
- aumento da segurança

Por exemplo, uma empresa pode dividir sua rede em várias sub-redes:

- rede do setor administrativo
- rede do setor financeiro
- rede do setor de TI
- rede de visitantes


Classes de Endereços IPv4

O IPv4 foi originalmente dividido em **classes de endereços**, que definem o tamanho da rede.

**Classe A**

Faixa:

1.0.0.0 até 126.255.255.255

Utilizada para redes muito grandes.

**Classe B**

Faixa:

128.0.0.0 até 191.255.255.255

Utilizada para redes médias.

**Classe C**

Faixa:

192.0.0.0 até 223.255.255.255

Utilizada para redes menores.

Hoje em dia, o sistema de classes foi substituído pelo **CIDR**, que permite maior flexibilidade na divisão das redes.


Endereços Especiais

Alguns endereços possuem funções específicas dentro das redes.

**Endereço de rede**

Identifica a própria rede.

Exemplo:

192.168.1.0

**Endereço de broadcast**

Utilizado para enviar dados para **todos os dispositivos da rede**.

Exemplo:

192.168.1.255

**Loopback**

Utilizado para testes internos no próprio dispositivo.

Exemplo:

127.0.0.1


Importância do Endereçamento IP

O endereçamento IP é fundamental para o funcionamento das redes modernas.

Ele permite:

- identificação de dispositivos
- comunicação entre redes diferentes
- roteamento de pacotes na internet
- organização da infraestrutura de rede

Sem o endereçamento IP, **a comunicação entre dispositivos na internet não seria possível**.

----

# Módulo 4 — Switching e Redes Locais

Neste módulo são estudados os **conceitos de switching (comutação)** utilizados em redes locais.  
O switching permite conectar vários dispositivos dentro de uma **LAN (Local Area Network)** de forma eficiente.

Em vez de enviar dados para todos os dispositivos da rede, o switch encaminha os pacotes **apenas para o destino correto**, reduzindo tráfego desnecessário e aumentando o desempenho da rede.


Switch

O **switch** é um dispositivo de rede utilizado para conectar vários equipamentos dentro da mesma rede local.

Ele trabalha principalmente na **camada de enlace de dados (camada 2) do modelo OSI**.

Suas principais funções incluem:

- encaminhar quadros de dados para o destino correto  
- reduzir colisões na rede  
- melhorar o desempenho da comunicação  
- permitir a criação de redes locais organizadas  

O switch utiliza uma **tabela MAC (MAC Address Table)** para saber para qual porta deve enviar os dados.


Endereço MAC

O **endereço MAC (Media Access Control)** é um identificador único associado a cada placa de rede.

Esse endereço é gravado no hardware do dispositivo.

Exemplo de endereço MAC:

00:1A:2B:3C:4D:5E

O switch utiliza esses endereços para identificar **qual dispositivo está conectado a cada porta**.


Funcionamento do Switch

Quando um dispositivo envia dados para a rede:

1. O switch recebe o quadro de dados.
2. Ele verifica o **endereço MAC de destino**.
3. Consulta sua **tabela MAC**.
4. Encaminha o quadro apenas para a porta correta.

Caso o endereço ainda não esteja na tabela, o switch pode enviar o quadro para **todas as portas**, processo chamado de **flooding**.


VLAN (Virtual Local Area Network)

Uma **VLAN** é uma rede local virtual que permite dividir uma rede física em **várias redes lógicas**.

Isso significa que dispositivos conectados ao mesmo switch podem pertencer a **redes diferentes**.

Benefícios das VLANs:

- melhor organização da rede
- maior segurança
- redução do tráfego de broadcast
- separação de departamentos dentro de uma empresa

Exemplo de divisão usando VLAN:

VLAN 10 – Administração  
VLAN 20 – Financeiro  
VLAN 30 – TI  
VLAN 40 – Visitantes


Trunk

Um **trunk** é um tipo de conexão entre switches que permite transportar **tráfego de múltiplas VLANs** através de um único link.

Para identificar a qual VLAN cada quadro pertence, é utilizado um processo chamado **VLAN tagging**.


STP (Spanning Tree Protocol)

O **Spanning Tree Protocol (STP)** é utilizado para evitar **loops de rede** em ambientes com múltiplos switches.

Loops podem causar problemas graves como:

- broadcast storms
- sobrecarga na rede
- queda de desempenho

O STP cria uma **topologia lógica sem loops**, desativando temporariamente alguns links redundantes.


Importância do Switching

A tecnologia de switching é fundamental para redes modernas.

Ela permite:

- conectar múltiplos dispositivos de forma eficiente
- melhorar o desempenho das redes locais
- organizar redes corporativas
- implementar segmentação através de VLANs

Sem switches, redes locais grandes teriam **muitos conflitos de tráfego e baixo desempenho**.

----

# Módulo 5 — Roteamento de Redes

Neste módulo são estudados os **conceitos de roteamento**, que permitem a comunicação entre redes diferentes.

Enquanto os switches trabalham principalmente dentro de uma **rede local (LAN)**, os roteadores são responsáveis por conectar **redes distintas**, permitindo que os dados encontrem o caminho correto até o destino.

O processo de decidir qual caminho os dados devem seguir na rede é chamado de **roteamento**.


Roteador

O **roteador (router)** é o dispositivo responsável por encaminhar pacotes de dados entre redes diferentes.

Ele opera principalmente na **camada de rede (camada 3) do modelo OSI**.

Suas principais funções incluem:

- encaminhar pacotes entre redes
- determinar o melhor caminho para os dados
- conectar redes locais à internet
- gerenciar tabelas de roteamento

Os roteadores utilizam **endereços IP** para identificar a origem e o destino dos pacotes.


Tabela de Roteamento

Para encaminhar corretamente os pacotes, o roteador utiliza uma **tabela de roteamento**.

Essa tabela contém informações sobre:

- redes conhecidas
- caminhos disponíveis
- interfaces de saída
- métricas de rota

Com base nessas informações, o roteador consegue decidir **qual caminho o pacote deve seguir** até chegar ao destino.


Roteamento Estático

O **roteamento estático** ocorre quando o administrador da rede configura manualmente as rotas dentro do roteador.

Nesse tipo de configuração:

- as rotas são definidas manualmente
- não há atualização automática
- é mais simples de configurar
- exige manutenção manual quando a rede muda

Esse tipo de roteamento é geralmente utilizado em **redes pequenas ou ambientes controlados**.


Roteamento Dinâmico

No **roteamento dinâmico**, os roteadores utilizam protocolos específicos para **descobrir automaticamente as rotas disponíveis na rede**.

Esses protocolos permitem que os roteadores:

- troquem informações entre si
- atualizem automaticamente suas tabelas de roteamento
- adaptem-se a mudanças na rede

Isso torna a rede mais **flexível e escalável**.


Protocolos de Roteamento

Protocolos de roteamento são utilizados para permitir que os roteadores troquem informações sobre redes e caminhos disponíveis.

Alguns dos protocolos mais conhecidos incluem:

**RIP (Routing Information Protocol)**  
Um dos protocolos mais antigos de roteamento dinâmico.

Ele utiliza o **número de saltos (hops)** para determinar o melhor caminho.

**OSPF (Open Shortest Path First)**  
Protocolo de roteamento mais moderno que utiliza algoritmos para calcular o **caminho mais curto até o destino**.

É muito utilizado em redes corporativas.

**EIGRP (Enhanced Interior Gateway Routing Protocol)**  
Protocolo avançado utilizado principalmente em equipamentos Cisco.

Ele combina características de diferentes métodos de roteamento para melhorar a eficiência da rede.


Métrica de Roteamento

Para escolher o melhor caminho entre diferentes rotas, os protocolos utilizam **métricas**.

Uma métrica é um valor utilizado para comparar rotas possíveis.

Alguns fatores utilizados nas métricas incluem:

- número de saltos
- largura de banda
- atraso na rede
- confiabilidade do link


Importância do Roteamento

O roteamento é essencial para o funcionamento da internet e de redes corporativas.

Ele permite:

- comunicação entre redes diferentes
- interligação de filiais de empresas
- acesso à internet
- escalabilidade da infraestrutura de rede

Sem roteadores e protocolos de roteamento, as redes ficariam isoladas e não seria possível **interligar sistemas em escala global**.

----

# Módulo 6 — Segurança e Serviços de Rede

Neste módulo são apresentados os conceitos relacionados à **segurança de redes** e aos principais **serviços utilizados em ambientes de rede**.

À medida que as redes cresceram e passaram a conectar sistemas críticos, tornou-se necessário implementar mecanismos para **proteger dados, dispositivos e usuários contra ameaças**.


Segurança de Rede

A **segurança de rede** consiste em um conjunto de práticas, tecnologias e políticas utilizadas para proteger uma infraestrutura de rede.

Seu objetivo principal é garantir três princípios fundamentais:

**Confidencialidade**  
Garantir que apenas usuários autorizados tenham acesso às informações.

**Integridade**  
Garantir que os dados não sejam alterados durante a transmissão.

**Disponibilidade**  
Garantir que os serviços e sistemas estejam disponíveis quando necessários.


Firewall

O **firewall** é um dos principais mecanismos de segurança utilizados em redes.

Ele funciona como um **filtro de tráfego**, controlando quais dados podem entrar ou sair da rede.

As principais funções do firewall incluem:

- bloquear acessos não autorizados
- permitir apenas tráfego permitido pelas regras
- monitorar conexões de rede
- proteger redes internas contra ataques externos


VPN (Virtual Private Network)

Uma **VPN** permite criar uma conexão segura através da internet.

Ela cria um **túnel criptografado** entre dois pontos da rede.

Isso permite que usuários acessem redes corporativas de forma segura mesmo estando em locais remotos.

Principais benefícios da VPN:

- proteção de dados transmitidos
- acesso remoto seguro
- privacidade na comunicação


Criptografia

A **criptografia** é utilizada para proteger informações durante a transmissão de dados.

Ela transforma dados legíveis em um formato codificado que só pode ser interpretado por quem possui a chave correta.

Alguns protocolos que utilizam criptografia incluem:

- **HTTPS**
- **SSH**
- **TLS**
- **IPsec**


Serviços de Rede

Além da infraestrutura física, as redes também utilizam diversos **serviços responsáveis por fornecer funcionalidades específicas**.

Entre os principais serviços estão:

**DNS (Domain Name System)**  
Responsável por converter nomes de domínio em endereços IP.

Exemplo:

google.com → endereço IP correspondente.


**DHCP (Dynamic Host Configuration Protocol)**  
Responsável por **atribuir automaticamente endereços IP aos dispositivos da rede**.

Isso facilita a administração da rede e evita conflitos de endereços.


**NAT (Network Address Translation)**  
Permite que vários dispositivos de uma rede local utilizem **um único endereço IP público** para acessar a internet.

Esse recurso é amplamente utilizado em roteadores domésticos.


Boas Práticas de Segurança

Para manter uma rede segura, algumas práticas são recomendadas:

- utilizar **senhas fortes**
- manter sistemas e dispositivos atualizados
- limitar acessos administrativos
- utilizar firewalls e antivírus
- monitorar o tráfego da rede
- realizar backups periódicos


Importância da Segurança em Redes

A segurança é um dos aspectos mais importantes da infraestrutura de TI moderna.

Sem mecanismos de proteção adequados, redes podem sofrer diversos problemas, como:

- invasões
- roubo de dados
- interrupção de serviços
- ataques cibernéticos

Por isso, a implementação de **políticas de segurança e ferramentas de proteção** é essencial para garantir o funcionamento seguro das redes.

----

# Módulo 7 — Redes Sem Fio (Wireless)

Neste módulo são apresentados os conceitos relacionados às **redes sem fio (wireless)**, que permitem a comunicação entre dispositivos sem a necessidade de cabos físicos.

As redes sem fio utilizam **ondas de rádio** para transmitir dados entre dispositivos conectados à rede.  
Esse tipo de tecnologia é amplamente utilizado em ambientes domésticos, empresariais e públicos.

O padrão mais comum utilizado em redes sem fio é o **Wi-Fi**, baseado nos padrões **IEEE 802.11**.


Rede Wireless

Uma **rede wireless** é uma rede que utiliza sinais de rádio para permitir a comunicação entre dispositivos.

Em vez de utilizar cabos Ethernet, os dispositivos se conectam através de **antenas e transmissores de sinal**.

Esse tipo de rede oferece diversas vantagens:

- mobilidade para os usuários  
- facilidade de instalação  
- redução de cabos físicos  
- maior flexibilidade de expansão  


Access Point

O **Access Point (AP)** é o dispositivo responsável por fornecer acesso à rede sem fio.

Ele funciona como uma **ponte entre a rede cabeada e os dispositivos wireless**.

Suas principais funções incluem:

- transmitir sinal Wi-Fi
- conectar dispositivos móveis à rede
- gerenciar conexões sem fio
- integrar a rede wireless com a rede local


SSID

O **SSID (Service Set Identifier)** é o nome da rede Wi-Fi.

Esse nome é exibido quando um dispositivo procura redes disponíveis para conexão.

Exemplo de SSID:

- RedeCasa
- WiFi_Empresa
- Senac_WiFi


Padrões Wi-Fi

As redes sem fio utilizam diferentes padrões definidos pelo **IEEE 802.11**.

Alguns dos padrões mais conhecidos incluem:

**802.11a**  
Opera na frequência de 5 GHz.

**802.11b**  
Opera na frequência de 2.4 GHz.

**802.11g**  
Também utiliza 2.4 GHz e oferece maior velocidade que o 802.11b.

**802.11n**  
Permite maior velocidade e melhor alcance.

**802.11ac**  
Opera principalmente em 5 GHz e oferece velocidades mais altas.

**802.11ax (Wi-Fi 6)**  
Tecnologia mais recente com maior eficiência e desempenho.


Segurança em Redes Wi-Fi

As redes sem fio precisam de mecanismos de segurança para impedir acessos não autorizados.

Alguns métodos de segurança incluem:

**WEP (Wired Equivalent Privacy)**  
Um dos primeiros métodos de segurança para Wi-Fi, atualmente considerado inseguro.

**WPA (Wi-Fi Protected Access)**  
Criado para melhorar a segurança em relação ao WEP.

**WPA2**  
Versão mais segura e amplamente utilizada por muitos anos.

**WPA3**  
Versão mais recente que oferece maior proteção contra ataques.


Interferência e Alcance

O sinal de redes sem fio pode sofrer interferências devido a diversos fatores:

- paredes e obstáculos físicos
- outros dispositivos eletrônicos
- redes Wi-Fi próximas
- distância do roteador

Por isso, o posicionamento correto do **roteador ou access point** é importante para garantir uma boa cobertura de sinal.


Importância das Redes Sem Fio

As redes wireless se tornaram essenciais na infraestrutura moderna de redes.

Elas permitem:

- mobilidade para usuários
- conexão de dispositivos móveis
- expansão rápida de redes
- integração com tecnologias como IoT

Com o crescimento do uso de dispositivos móveis e da internet das coisas, as **redes sem fio continuam evoluindo para oferecer maior velocidade, segurança e estabilidade**.

----

# Módulo 8 — Monitoramento e Gerenciamento de Redes

Neste módulo são apresentados os conceitos relacionados ao **monitoramento e gerenciamento de redes**, que são essenciais para garantir o funcionamento adequado da infraestrutura de rede.

Em redes corporativas, é importante acompanhar constantemente o desempenho dos dispositivos, identificar falhas rapidamente e garantir que os serviços continuem disponíveis.


Gerenciamento de Rede

O **gerenciamento de rede** consiste no conjunto de práticas e ferramentas utilizadas para controlar, monitorar e manter uma rede de computadores funcionando corretamente.

As principais atividades de gerenciamento incluem:

- monitoramento de dispositivos de rede  
- identificação de falhas ou problemas  
- análise de desempenho da rede  
- configuração de equipamentos  
- controle de segurança  


Monitoramento de Rede

O **monitoramento de rede** permite acompanhar o funcionamento dos dispositivos e identificar possíveis problemas antes que eles causem interrupções.

Entre as informações normalmente monitoradas estão:

- uso de largura de banda  
- disponibilidade de servidores  
- tráfego de rede  
- status de roteadores e switches  
- latência da rede  


SNMP

O **SNMP (Simple Network Management Protocol)** é um protocolo utilizado para coletar informações e gerenciar dispositivos de rede.

Ele permite que administradores monitorem equipamentos como:

- roteadores  
- switches  
- servidores  
- impressoras de rede  

O SNMP funciona através de três componentes principais:

**Gerente (Manager)**  
Sistema responsável por monitorar e coletar informações dos dispositivos.

**Agente (Agent)**  
Software instalado no dispositivo que envia informações ao gerente.

**MIB (Management Information Base)**  
Base de dados que armazena informações sobre os dispositivos monitorados.


Logs de Rede

Os **logs de rede** são registros gerados pelos dispositivos e sistemas que documentam eventos ocorridos na rede.

Esses registros ajudam a:

- identificar falhas
- analisar problemas de segurança
- rastrear atividades na rede
- diagnosticar erros de configuração


Ferramentas de Monitoramento

Existem diversas ferramentas utilizadas para monitorar redes de computadores.

Algumas das mais comuns incluem:

- sistemas de monitoramento de rede
- analisadores de tráfego
- ferramentas de diagnóstico
- sistemas de alerta automático

Essas ferramentas permitem que administradores identifiquem problemas rapidamente e tomem ações corretivas.


Importância do Gerenciamento de Redes

O gerenciamento eficiente de redes é fundamental para garantir a estabilidade e segurança da infraestrutura de TI.

Ele permite:

- detectar problemas rapidamente
- melhorar o desempenho da rede
- reduzir tempo de indisponibilidade
- manter a segurança dos sistemas
- planejar melhorias na infraestrutura

Em ambientes corporativos, o monitoramento contínuo da rede é essencial para garantir que **serviços e aplicações permaneçam disponíveis para os usuários**.

----

# Módulo 9 — Inter-VLAN

Inter-VLAN é a **comunicação entre VLANs diferentes**.

Por padrão, dispositivos em VLANs diferentes **não conseguem se comunicar**.

Para permitir essa comunicação é necessário utilizar um **roteador ou switch de camada 3**.


Router-on-a-Stick

É um método usado para permitir comunicação entre VLANs utilizando **um único cabo** entre o switch e o roteador.

Esse cabo utiliza uma **porta trunk**, que transporta várias VLANs ao mesmo tempo.

Cada VLAN é configurada em uma **subinterface no roteador**.

Exemplo:

interface g0/0.10  
encapsulation dot1Q 10  
ip address 192.168.10.1 255.255.255.0  

interface g0/0.20  
encapsulation dot1Q 20  
ip address 192.168.20.1 255.255.255.0  


Gateway da VLAN

Cada VLAN precisa de um **gateway padrão**.

O gateway é o IP do roteador responsável por:

- comunicação entre VLANs  
- acesso a outras redes  

Exemplo:

VLAN 10 → gateway 192.168.10.1  
VLAN 20 → gateway 192.168.20.1  


Resumo

VLANs são redes separadas  
dispositivos de VLANs diferentes não se comunicam  
Inter-VLAN permite comunicação entre VLANs  
Router-on-a-Stick usa trunk entre switch e roteador  


# Módulo 10 — STP (Spanning Tree Protocol)

O **STP** é um protocolo usado em switches para evitar **loops na rede**.

Um loop acontece quando existem vários caminhos entre switches, fazendo os dados circularem sem parar.

Isso pode causar:

- lentidão  
- tráfego excessivo  
- queda da rede  


Como o STP funciona

Os switches trocam informações entre si.

Um switch é escolhido como **Root Bridge (switch principal)**.

O STP calcula o melhor caminho até o Root Bridge.

Caminhos extras são **bloqueados** para evitar loops.

Se um link falhar, o STP ativa automaticamente outro caminho.


Vantagens do STP

- evita loop na rede  
- mantém a rede estável  
- permite redundância  
- melhora a confiabilidade  


Resumo

STP evita loops em redes com switches  
escolhe um switch principal  
bloqueia caminhos redundantes  
ativa outro caminho em caso de falha  


# Módulo 11 — EtherChannel

O **EtherChannel** é uma tecnologia que agrupa várias portas físicas em uma única **conexão lógica**.

Isso aumenta:

- velocidade da rede  
- redundância  
- estabilidade  

Exemplo:

4 portas de 1Gbps podem funcionar como uma conexão de **4Gbps**.


Vantagens do EtherChannel

- aumenta a largura de banda  
- evita loops  
- melhora o desempenho  
- permite redundância  


Protocolos usados

**PAgP**  
Protocolo proprietário da Cisco.

**LACP**  
Padrão aberto (IEEE 802.3ad), compatível com vários fabricantes.


Exemplo de configuração

interface range fastEthernet 0/1 - 4  
channel-group 1 mode active  


Resumo

EtherChannel junta várias portas  
aumenta velocidade e redundância  
usa PAgP ou LACP  


# Módulo 12 — WLAN (Rede sem fio)

WLAN significa **Wireless Local Area Network**.

É uma rede local que utiliza **Wi-Fi**, sem necessidade de cabos.


Dispositivos comuns

- notebook  
- celular  
- tablet  
- smart TV  


Access Point

O **Access Point (AP)** permite a conexão Wi-Fi.

Função:

- transmitir sinal  
- conectar dispositivos wireless  


SSID

O **SSID** é o nome da rede Wi-Fi.

Exemplo:

Rede_Casa  
Internet_Empresa  


Segurança

**WEP** → antigo e inseguro  
**WPA** → mais seguro  
**WPA2 / WPA3** → mais seguros e atuais  


Resumo

WLAN é rede sem fio  
usa Wi-Fi  
AP transmite sinal  
SSID é o nome da rede  
WPA2/WPA3 protegem a rede  


# Módulo 13 — Segurança de Rede

Segurança de rede protege dados contra **acessos não autorizados**.

Baseada em três princípios:

- **confidencialidade**  
- **integridade**  
- **disponibilidade**  


Firewall

O **firewall** controla o tráfego da rede.

Funções:

- permitir conexões seguras  
- bloquear acessos suspeitos  
- proteger contra ataques  


Tipos de ataques

**Phishing** → enganar usuário  
**Malware** → software malicioso  
**DoS** → derrubar serviços  


Boas práticas

- usar senhas fortes  
- manter sistemas atualizados  
- usar firewall e antivírus  
- limitar acessos  


Resumo

segurança protege dados  
firewall controla tráfego  
existem vários ataques  
boas práticas aumentam proteção  


# Módulo 14 — ACL (Access Control List)

ACL é usada para **controlar o tráfego da rede**.

Pode:

- permitir  
- bloquear  
- restringir acesso  


Tipos de ACL

**ACL Padrão**  
Filtra pelo IP de origem.

**ACL Estendida**  
Filtra por:

- IP origem  
- IP destino  
- protocolo  
- portas  


Funcionamento

O roteador analisa o pacote  
compara com regras  
decide permitir ou bloquear  


Exemplo

access-list 1 permit 192.168.1.0 0.0.0.255  


Resumo

ACL controla tráfego  
pode permitir ou bloquear  
padrão usa IP origem  
estendida usa mais critérios  


# Módulo 15 — Monitoramento de Rede

Monitoramento acompanha o funcionamento da rede.

Permite verificar:

- desempenho  
- falhas  
- dispositivos ativos  


SNMP

O **SNMP** gerencia dispositivos como:

- roteadores  
- switches  
- servidores  


Coleta dados como:

- uso de CPU  
- tráfego  
- status  


Logs

Logs registram eventos:

- erros  
- acessos  
- atividades  


Ferramentas

- sistemas de monitoramento  
- analisadores de tráfego  
- diagnóstico  


Resumo

monitoramento acompanha rede  
SNMP gerencia dispositivos  
logs registram eventos  
ferramentas detectam problemas  


# Módulo 16 — Troubleshooting de Rede

Troubleshooting é o processo de **identificar e resolver problemas**.


Passos

- identificar o problema  
- analisar causa  
- testar soluções  
- resolver  
- verificar funcionamento  


Comandos

**ping** → testa conexão  
**tracert** → mostra caminho  
**ipconfig** → mostra configuração  


Problemas comuns

- cabo desconectado  
- IP errado  
- conflito de IP  
- falha no DNS  


Resumo

troubleshooting resolve problemas  
usa comandos de diagnóstico  
problemas comuns envolvem IP e conexão  


# Módulo 17 — Comandos para Solução de Problemas

Os sistemas possuem ferramentas CLI para diagnosticar redes.


Comandos principais

**ipconfig** → mostra IP  
**ping** → testa conexão  
**netstat** → conexões ativas  
**tracert** → caminho dos pacotes  
**nslookup** → consulta DNS  


ipconfig

Mostra:

- IP  
- máscara  
- gateway  

ipconfig /all mostra detalhes completos.


ipconfig /release e /renew

/release → libera IP  
/renew → solicita novo IP  


ping

Testa comunicação entre dispositivos.

Exemplo:

ping 192.168.1.1  


Resultados

Sucesso → conexão ok  
Timeout → sem resposta  
Falha → erro local  


Dica

Se IP responde e nome não, o problema é **DNS**.


# Conclusão Geral

Ao longo dos módulos, foram apresentados os principais conceitos fundamentais de redes de computadores, desde os **conceitos básicos até práticas avançadas de configuração, segurança e diagnóstico**.

Inicialmente, foram abordados os fundamentos das redes, incluindo dispositivos, tipos de redes e formas de comunicação. Em seguida, foram estudados os **protocolos de rede e modelos de comunicação**, que permitem a troca de informações entre sistemas diferentes.

Também foram explorados conceitos essenciais como **endereçamento IP, sub-redes e roteamento**, que garantem a identificação dos dispositivos e o encaminhamento correto dos dados na rede.

Na parte prática, foram apresentados temas como **switching, VLANs, Inter-VLAN, STP e EtherChannel**, que permitem melhorar o desempenho, organização e redundância das redes.

Além disso, foram estudadas as **redes sem fio (WLAN)**, ampliando a mobilidade e conectividade dos dispositivos, e também os principais conceitos de **segurança de rede**, fundamentais para proteger dados e sistemas contra ameaças.

Por fim, foram abordadas técnicas de **monitoramento e troubleshooting**, utilizando ferramentas e comandos como **ping, ipconfig, tracert e nslookup**, que são essenciais para identificar e resolver problemas de rede.

De forma geral, todos esses conceitos trabalham juntos para garantir que as redes sejam:

- eficientes  
- seguras  
- estáveis  
- escaláveis  

O conhecimento desses fundamentos é essencial para qualquer profissional de TI, pois as redes são a base do funcionamento da internet e dos sistemas modernos.

Sem esses conceitos, não seria possível garantir a comunicação entre dispositivos e o funcionamento das aplicações utilizadas no dia a dia.