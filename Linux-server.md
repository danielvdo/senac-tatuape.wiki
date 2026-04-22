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

## SSH

Permite acesso remoto ao servidor.

---

## Login

```
login: root
password: (senha definida)
```

---

## Desligar servidor

```bash
shutdown -h now
```

---

## Observação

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

`~` representa o diretório pessoal

Exemplo:

```
/home/usuario
```

---

# Comandos Básicos

```bash
pwd
ls
cd
clear
history
cat arquivo.txt
```

---

# Comandos de Sistema

```bash
shutdown -h now
reboot
```

---

# Gerenciamento de Pacotes

```bash
apt update
apt install nome-do-pacote
```

---

# Diretórios Importantes

- /etc → configurações  
- /home → usuários  
- /root → administrador  

---

# RAID

## RAID 1 (Espelhamento)

- Usa 2 discos  
- Dados são duplicados  
- Alta segurança  

Importante: RAID não substitui backup.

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

# Apache Tomcat no Debian (Servidor de Aplicações Java)

## O que é o Tomcat?

O Tomcat é um servidor de aplicações Java.

Ele executa aplicações web desenvolvidas em Java.

### Analogia

É como um servidor web especializado em Java.

---

## Sistema Operacional

- Debian (Linux)

---

## Preparação do Ambiente

### Passo 1 — Instalar o Linux

- 1 placa de rede  
- Instalar apenas:
  - Sistema básico  
  - Servidor SSH  

Atenção:

- NÃO instalar servidor web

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

VirtualBox:

- Modo Bridge

Testes:

```bash
ping google.com
```

```bash
ping IP_DO_DEBIAN
```

---

### Passo 2 — Instalar Java

```bash
apt install default-jdk
```

Verificar:

```bash
java -version
javac -version
```

---

### Passo 3 — Instalar Tomcat

```bash
apt install tomcat11 tomcat11-admin tomcat11-examples tomcat11-docs
```

Verificar:

```bash
systemctl status tomcat11
```

Acessar:

```
http://IP_DO_SERVIDOR:8080
```

---

### Passo 4 — Criar usuário admin

```bash
cd /etc/tomcat11
cp tomcat-users.xml tomcat-users.xml.bkp
nano tomcat-users.xml
```

Alterar:

```xml
<user username="admin" password="SUA_SENHA" roles="manager-gui,admin-gui"/>
```

Reiniciar:

```bash
systemctl restart tomcat11
```

---

## Acesso

```
http://IP_DO_SERVIDOR:8080
```

- Manager App  
- Login: admin  

---

# MySQL + Deploy Java

## Passo 5 — Instalar MySQL

```bash
apt install gnupg
wget https://dev.mysql.com/get/mysql-apt-config_0.8.36-1_all.deb
dpkg -i mysql-apt-config_0.8.36-1_all.deb
apt update
apt install mysql-server
```

Verificar:

```bash
mysql -V
```

---

## Acessar MySQL

```bash
mysql -u root -p
```

---

## Comandos MySQL

```sql
show databases;
create database agenda;
use agenda;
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

```sql
describe contatos;
select * from contatos;
```

---

## Deploy WAR

Acessar:

```
http://IP_DO_SERVIDOR:8080
```

- Manager App  
- WAR file to deploy  
- Escolher arquivo `.war`  
- Deploy  

---

# Resumo

- Debian instalado  
- IP fixo configurado  
- Java instalado  
- Tomcat instalado  
- MySQL configurado  
- Deploy funcionando  

---

# Conclusão

Servidor pronto para aplicações Java com:

- Banco de dados (MySQL)  
- Servidor de aplicações (Tomcat)  
- Deploy via WAR  

Ambiente real utilizado em empresas.