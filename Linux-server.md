# Servidores no Mundo Corporativo

No ambiente corporativo, servidores são computadores especializados que fornecem serviços para outros dispositivos da rede (clientes).

## Serviços comuns

- Armazenamento de arquivos  
- Hospedagem de sites  
- Banco de dados  
- Autenticação de usuários  
- Aplicações empresariais  
- E-mail corporativo  

### Analogia
Um servidor funciona como uma central de serviços. Assim como um restaurante atende vários clientes ao mesmo tempo, o servidor atende vários computadores na rede.

---

# Servidores de Rede

Um servidor de rede disponibiliza recursos para outros dispositivos conectados.

## Exemplos

- Servidor de arquivos → armazena documentos  
- Servidor web → hospeda sites e aplicações  
- Servidor de e-mail → gerencia e-mails  
- Servidor de banco de dados → guarda informações  

### Exemplo prático
Quando um funcionário acessa um arquivo compartilhado, ele está utilizando um servidor de arquivos.

---

# Data Center

Um data center é um ambiente projetado para armazenar e operar vários servidores.

## Infraestrutura

- Sistemas de refrigeração  
- Energia redundante  
- Internet de alta velocidade  
- Segurança física  
- Monitoramento constante  

### Analogia
Funciona como uma grande biblioteca digital.

---

# Linux Server

Grande parte dos servidores utiliza Linux devido a:

- Estabilidade  
- Segurança  
- Flexibilidade  
- Amplo uso no mercado  

---

# O que é Linux?

Linux é um sistema operacional baseado em um kernel.

## Kernel

Responsável por:

- Controle de hardware  
- Gerenciamento de memória  
- Gerenciamento de processos  
- Controle de dispositivos  

### Analogia
O kernel é o motor do sistema operacional.

Linux é open source (código aberto).

---

# Distribuições Linux

Uma distribuição Linux é um sistema completo baseado no kernel.

Inclui:

- Interface gráfica (opcional)  
- Programas básicos  
- Ferramentas administrativas  
- Gerenciador de pacotes  

## Distribuições populares

### Red Hat Enterprise Linux (RHEL)

- Uso corporativo  
- Suporte profissional  
- Licença paga  

### Ubuntu Server

- Fácil de usar  
- Popular  
- Versões gratuita e Pro  

### Debian

- Muito estável  
- Totalmente livre  
- Atualizações mais conservadoras  

---

# Android

O Android utiliza o kernel Linux.

---

# Linux no Mercado Corporativo

Utilizado em:

- Servidores web  
- Computação em nuvem  
- Supercomputadores  
- Infraestrutura da internet  

---

# Instalação do Debian Server

## Passo 1 — Início

Selecionar:

Graphical Install

---

## Passo 2 — Configurações iniciais

Configurar:

- Idioma  
- Região  
- Teclado  
- Rede  

Domínio: opcional

---

## Passo 3 — Senha root

Definir senha do administrador.

---

## Passo 4 — Particionamento

Selecionar:

Assistido - usar disco inteiro e configurar LVM

### LVM

Permite gerenciamento flexível de discos.

---

## Passo 5 — Partições

Selecionar:

- /home  
- /var  
- /tmp  

---

## Passo 6 — Software

Selecionar:

- Servidor SSH  
- Utilitários padrão  

---

# SSH

Permite acesso remoto ao servidor.

---

# Login

login: root  
password: (senha definida)

---

# Desligar servidor

shutdown -h now

---

# Observação

Servidores normalmente permanecem ligados continuamente.

Infraestrutura inclui:

- Energia redundante  
- Geradores  
- Nobreaks  

---

# Tipos de Usuário no Linux

## Usuário comum

- Permissões limitadas  
- Acesso a arquivos pessoais  

## Usuário root

- Controle total do sistema  
- Instala programas  
- Altera configurações  

---

# Diretório do Usuário

~ representa o diretório pessoal

Exemplo:

/home/usuario

---

# Comandos Básicos

pwd  
ls  
cd  
clear  
history  
cat arquivo.txt  

---

# Comandos de Sistema

shutdown -h now  
reboot  

---

# Gerenciamento de Pacotes

apt update  
apt install nome-do-pacote  

---

# Diretórios Importantes

/etc → configurações  
/home → usuários  
/root → administrador  

---

# RAID

## RAID 1 (Espelhamento)

- Usa 2 discos  
- Dados são duplicados  
- Alta segurança  

Importante: RAID não substitui backup.

---

## RAID 5 (Paridade)

- Mínimo de 3 discos  
- Melhor desempenho  
- Tolerância a falha de 1 disco  

---

# Tipos de Rede

## Workgroup

- Sem servidor central  
- Configuração individual  
- Baixa segurança  

## Cliente-Servidor (Active Directory)

- Controle centralizado  
- Login único  
- Alta segurança  

---

# Active Directory

Servidor se torna um Controlador de Domínio (DC).

Funções:

- Gerenciar usuários  
- Controlar acesso  
- Organizar rede  

---

# DHCP

Distribui IP automaticamente na rede.

---

# Windows Server

Sistema operacional da Microsoft para servidores.

## Funções

- Gerenciar usuários  
- Controlar rede  
- Fornecer serviços  

---

# WordPress e LAMP

## LAMP

- Linux  
- Apache  
- MariaDB/MySQL  
- PHP  

## WordPress

Sistema para criação de sites e blogs.

---

# Conclusão

Servidores são fundamentais para:

- Armazenamento de dados  
- Execução de sistemas  
- Disponibilidade de serviços  
- Organização da rede  

Linux e Windows Server são as principais tecnologias utilizadas no ambiente corporativo.