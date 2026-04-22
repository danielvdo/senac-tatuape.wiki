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

---

# Apache Tomcat no Debian (Servidor de Aplicações Java)

## O que é o Tomcat?

O Tomcat é um servidor de aplicações Java.

Ele é utilizado para executar aplicações web desenvolvidas em Java.

Analogia:

O Tomcat é como um servidor web especializado em Java, responsável por rodar sistemas feitos nessa linguagem.

---

## Sistema Operacional

Servidor utilizado:

- Debian (Linux)

---

## Preparação do Ambiente

### Passo 1 — Instalar o Linux (Debian)

Durante a instalação:

- Utilizar apenas 1 placa de rede
- Instalar apenas:
  - Sistema básico
  - Servidor SSH

Atenção:

- NÃO instalar o serviço de servidor web

Instalar linuxlogo:

```bash
apt install linuxlogo
```

Configurar (opcional):

```bash
cd /etc
cat issue.linuxlogo > issue
```

Configurar IP fixo:

```bash
cd /etc/network
nano interfaces
```

Exemplo:

```bash
iface enp0s3 inet static
    address 192.168.X.X
    netmask 255.255.255.0
    gateway 192.168.X.1
```

Reiniciar rede:

```bash
systemctl restart networking
```

Configurar rede no VirtualBox:

- Modo: Bridge (Adaptador em Ponte)

Testes:

```bash
ping google.com
```

No PC real:

```bash
ping IP_DO_DEBIAN
```

---

## Passo 2 — Instalar Java

Instalar o Java (JDK):

```bash
apt install default-jdk
```

Verificar instalação:

```bash
java -version
javac -version
```

---

## Passo 3 — Instalar Apache Tomcat

Instalar o Tomcat:

```bash
apt install tomcat11 tomcat11-admin tomcat11-examples tomcat11-docs
```

Verificar se está funcionando:

```bash
systemctl status tomcat11
```

Acessar no navegador:

```text
http://IP_DO_SERVIDOR:8080
```

---

## Passo 4 — Criar usuário admin no Tomcat

Acessar diretório de configuração:

```bash
cd /etc/tomcat11
```

Criar backup:

```bash
cp tomcat-users.xml tomcat-users.xml.bkp
```

Editar arquivo:

```bash
nano tomcat-users.xml
```

Localizar linha:

```xml
<user username="admin" password="<must-be-changed>" roles="manager-gui"/>
```

Alterar para:

```xml
<user username="admin" password="SUA_SENHA" roles="manager-gui,admin-gui"/>
```

Salvar e sair.

Reiniciar o Tomcat:

```bash
systemctl restart tomcat11
```

---

## Acessar painel de administração

No navegador:

```text
http://IP_DO_SERVIDOR:8080
```

- Entrar em: Manager App (manager webapp)
- Fazer login com:
  - Usuário: admin
  - Senha: definida anteriormente
---
# MySQL (Oracle) + Deploy de Aplicação Java no Tomcat

## Passo 5 — Instalar o Banco de Dados MySQL

### Instalar dependências

```bash
apt install gnupg
```

---

### Baixar repositório oficial do MySQL

Acessar:

- mysql.com → Downloads → MySQL Community → MySQL APT Repository
- Copiar o link em: "No thanks, just start my download"

Baixar com wget:

```bash
wget https://dev.mysql.com/get/mysql-apt-config_0.8.36-1_all.deb
```

Verificar arquivo:

```bash
ls
```

Instalar pacote:

```bash
dpkg -i mysql-apt-config_0.8.36-1_all.deb
```

---

### Instalar MySQL Server

```bash
apt update
apt install mysql-server
```

Durante a instalação:

- Definir senha do usuário root do MySQL (administrador do banco)

---

### Verificar instalação

```bash
mysql -V
```

Se mostrar a versão → instalado corretamente

---

## Acessar o MySQL

Entrar no terminal do MySQL:

```bash
mysql -u root -p
```

- Digitar a senha definida

---

## Comandos Básicos do MySQL

Ver bancos de dados:

```sql
show databases;
```

Criar banco:

```sql
create database agenda;
```

Selecionar banco:

```sql
use agenda;
```

Ver tabelas:

```sql
show tables;
```

Criar tabela:

```sql
create table contatos(
 idcon int primary key auto_increment,
 nome varchar(30) not null,
 fone varchar(15) not null,
 email varchar(30)
);
```

Descrever tabela:

```sql
describe contatos;
```

Consultar dados:

```sql
select * from contatos;
```

---

## Exemplo de Aplicação Java (Agenda de Contatos)

Aplicação:

- Sistema simples de agenda
- Conecta no banco MySQL

Banco utilizado:

- agenda

Tabela:

- contatos

---

## Deploy de Aplicação WAR no Tomcat

### Acessar o Tomcat

No navegador:

```text
http://IP_DO_SERVIDOR:8080
```

---

### Acessar Manager

- Clicar em: Manager App (manager webapp)
- Fazer login com usuário admin

---

### Enviar arquivo WAR

Na seção:

- WAR file to deploy

Passos:

- Clicar em: Escolher ficheiro
- Selecionar arquivo `.war`
- Clicar em Deploy

---

## Conclusão

Com isso, o servidor está completo para aplicações web Java:

- Banco de dados (MySQL)
- Servidor de aplicações (Tomcat)
- Deploy via arquivo WAR

Isso representa um ambiente real utilizado em sistemas corporativos.

---

## Resumo

- Debian instalado
- IP fixo configurado
- Java instalado
- Tomcat instalado
- Acesso web funcionando
- Usuário admin configurado
- MySQL instalado e configurado
- Banco criado
- Tabela criada
- Aplicação Java preparada
- Deploy realizado via Tomcat

---

## Conclusão

O servidor está pronto para executar aplicações Java utilizando o Apache Tomcat.

Agora é possível gerenciar aplicações remotamente e fazer deploy de sistemas web.

O servidor está completo para aplicações web Java:

- Banco de dados (MySQL)
- Servidor de aplicações (Tomcat)
- Deploy via arquivo WAR

Isso representa um ambiente real utilizado em sistemas corporativos.
