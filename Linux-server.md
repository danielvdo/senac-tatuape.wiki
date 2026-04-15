# Linux Server — Administração de Servidores

## Servidores no Mundo Corporativo

No ambiente corporativo, servidores são computadores especializados que fornecem serviços para outros dispositivos da rede (clientes).

Esses serviços podem incluir:

- Armazenamento de arquivos
- Hospedagem de sites
- Banco de dados
- Autenticação de usuários
- Aplicações empresariais
- E-mail corporativo

### Analogia

Um servidor funciona como uma central de serviços.  
Assim como um restaurante atende vários clientes ao mesmo tempo, o servidor atende vários computadores na rede.

---

## Servidores de Rede

Um servidor de rede é responsável por disponibilizar recursos para outros dispositivos conectados.

Exemplos comuns:

- Servidor de arquivos → armazena documentos da empresa
- Servidor web → hospeda sites e aplicações
- Servidor de e-mail → gerencia correios eletrônicos
- Servidor de banco de dados → guarda informações de sistemas

### Exemplo prático

Quando um funcionário abre um arquivo compartilhado da empresa, ele está acessando um servidor de arquivos.

---

## Data Center

Um data center é um local projetado para armazenar e operar grandes quantidades de servidores.

Infraestrutura:

- Sistemas de refrigeração
- Energia redundante
- Internet de alta velocidade
- Segurança física
- Monitoramento constante

### Analogia

Funciona como uma grande biblioteca digital.

---

## Linux Server

Grande parte dos servidores no mundo utiliza Linux porque ele é:

- Estável
- Seguro
- Flexível
- Muito usado no mercado corporativo

---

## O que é Linux?

Linux é baseado em um kernel.

### Kernel

Responsável por:

- Controlar hardware
- Gerenciar memória
- Gerenciar processos
- Controlar dispositivos

### Analogia

Se o sistema operacional fosse um carro, o kernel seria o motor.

Linux é open source (código aberto).

---

## Distribuições Linux

Uma distribuição Linux é um sistema completo construído sobre o kernel Linux.

Inclui:

- Interface gráfica (opcional)
- Programas básicos
- Ferramentas administrativas
- Gerenciador de pacotes

### Distribuições populares

#### Debian
- Muito estável
- Livre
- Atualizações cuidadosas

#### Ubuntu Server
- Fácil de usar
- Muito popular
- Grande comunidade

#### Red Hat Enterprise Linux (RHEL)
- Corporativo
- Suporte profissional
- Pago

---

# Instalação do Debian Server

A seguir está um exemplo de instalação do Debian Server.

---

## Passo 1 — Iniciar a instalação

Selecione:

```text
Graphical Install
```

Isso inicia o instalador com interface gráfica.

---

## Passo 2 — Configurações iniciais

Durante a instalação você irá configurar:

- Idioma
- Região
- Teclado
- Rede

### Observação

Na parte de nome de domínio, você pode deixar em branco e configurar depois, se necessário.

---

## Passo 3 — Senha do administrador

Durante a instalação será definida a senha do usuário root.

O root é o administrador do sistema e possui acesso total ao servidor.

### Importante

Guarde essa senha com segurança.

---

## Passo 4 — Particionamento de disco

Selecione:

```text
Assistido - usar disco inteiro e configurar LVM
```

### O que é LVM?

LVM (Logical Volume Manager) permite gerenciar discos de forma mais flexível.

### Analogia

É como dividir um grande armário em várias gavetas que podem ser aumentadas ou diminuídas conforme necessário.

---

## Passo 5 — Esquema de Partições

Selecione:

```text
Partições /home, /var e /tmp separadas
```

Isso melhora a organização e segurança do sistema.

### Função de cada diretório

- `/home` → arquivos dos usuários  
- `/var` → logs e dados variáveis do sistema  
- `/tmp` → arquivos temporários  

---

## Passo 6 — Gerenciador de Pacotes

Quando aparecer:

```text
Ler mídia de instalação adicional
```

Selecione:

```text
Não
```

---

## Resumo

Ao final dessa etapa você terá:

- Sistema Debian instalado
- Partições organizadas
- Estrutura preparada para servidor

---

## Próximo passo

Após a instalação, recomenda-se:

- Instalar servidor SSH
- Configurar rede (IP fixo)
- Atualizar o sistema

---

## Usuários no Linux

### Usuário comum

Símbolo:

```bash
$
```

Permissões limitadas.

### Root

Símbolo:

```bash
#
```

Administrador total do sistema.

---

## Diretório do Usuário

```bash
~
```

Exemplo:

```bash
/home/usuario
```

---

## Comandos Básicos Linux

```bash
pwd
ls
cd /
cd /home
cd ..
cd ~
clear
history
cat arquivo.txt
ip a
```

---

## Comandos de Sistema

```bash
shutdown -h now
reboot
```

---

## Gerenciamento de Pacotes (APT)

```bash
apt update
apt install nome-do-pacote
```

Exemplo:

```bash
apt install linuxlogo
linuxlogo
```

---

## Diretórios Importantes

```bash
/etc
/home
/root
/lost+found
```

---

## Informações do Sistema

### hostname

```bash
hostname
```

Mostra nome do servidor.

### hostnamectl

```bash
hostnamectl
```

Mostra:

- Hostname
- Sistema operacional
- Kernel
- Arquitetura

---

## Serviços no Linux (systemd)

### Verificar status

```bash
systemctl status ssh
```

### Iniciar serviço

```bash
systemctl start ssh
```

### Parar serviço

```bash
systemctl stop ssh
```

### Reiniciar serviço

```bash
systemctl restart ssh
```

---

## SSH — Acesso Remoto

SSH permite acessar o servidor remotamente.

### Instalar SSH

```bash
apt install openssh-server
systemctl start ssh
```

### Verificar SSH

```bash
systemctl status ssh
```

### Acesso remoto

```bash
ssh usuario@ip
```

---

## Apache + PHP

Apache é o servidor web.

PHP processa páginas dinâmicas.

### Instalar Apache + PHP

```bash
apt install apache2 php
```

### Reiniciar Apache

```bash
systemctl restart apache2
```

---

## MariaDB / MySQL

MariaDB armazena:

- usuários
- posts
- senhas
- configurações

### Instalar MariaDB

```bash
apt install mariadb-server
```

### Verificar status

```bash
systemctl status mariadb
```

---

## WordPress + LAMP

LAMP significa:

- Linux
- Apache
- MariaDB
- PHP

---

## Criar Banco WordPress

Entrar no banco:

```bash
mariadb
```

Criar banco:

```sql
CREATE DATABASE wordpress;
```

Criar usuário:

```sql
CREATE USER 'admin'@'localhost' IDENTIFIED BY '123@senac';
```

Permissões:

```sql
GRANT ALL PRIVILEGES ON wordpress.* TO 'admin'@'localhost';
FLUSH PRIVILEGES;
```

Sair:

```sql
quit
```

---

## Instalar phpMyAdmin

```bash
apt install phpmyadmin
systemctl restart apache2
```

---

## Instalar WordPress

```bash
cd /var/www
wget https://wordpress.org/latest.tar.gz
tar -xzvf latest.tar.gz
rsync -avP wordpress/ /var/www/html/
chown -R www-data:www-data /var/www/html
```

---

## Configurar IP Fixo

Editar:

```bash
nano /etc/network/interfaces
```

Exemplo:

```bash
iface enp0s3 inet static
address 10.26.44.222
netmask 255.255.255.0
gateway 10.26.44.1
```

---

## Configurar DNS

```bash
nano /etc/systemd/resolved.conf
```

Adicionar:

```bash
[Resolve]
DNS=8.8.8.8 8.8.4.4
```

Reiniciar:

```bash
systemctl restart systemd-resolved
```

---

## Testes

### Ver IP

```bash
ip a
```

### Testar DNS

```bash
ping google.com
```

### Testar servidor web

```text
http://10.26.44.222
```

---

## Criar Página HTML

```bash
cd /var/www/html
rm index.html
nano index.html
```

Exemplo HTML:

```html
<!DOCTYPE html>
<html>
<head>
<title>Hello World</title>
</head>
<body>
<h1>Hello World</h1>
<p>SEUNOME</p>
</body>
</html>
```

---

## Comandos Essenciais para Trabalho

```bash
pwd
ls
cd
ip a
apt update
apt install
systemctl status
systemctl restart
nano
shutdown -h now
reboot
ssh usuario@ip
```

---

## Resumo WordPress + LAMP

Você configurou:

- Debian Linux
- Apache
- MariaDB
- PHP
- phpMyAdmin
- WordPress

---

## Conclusão Geral

Aprender Linux Server é essencial para:

- Administrar servidores
- Hospedar sites
- Configurar redes
- Gerenciar usuários
- Instalar sistemas corporativos

Com Debian + Apache + MariaDB + PHP + WordPress,
você domina uma base real usada no mercado profissional.