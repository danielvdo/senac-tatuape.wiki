# Infraestrutura de Servidores Linux (Guia Wiki)

Este documento apresenta os principais conceitos, ferramentas e práticas utilizadas em servidores no ambiente corporativo, com foco em Linux.

---

# Servidores no Mundo Corporativo

Um servidor é um computador responsável por fornecer serviços para outros dispositivos (clientes) dentro de uma rede.

## Principais serviços

- Armazenamento de arquivos  
- Hospedagem de sites  
- Banco de dados  
- Autenticação de usuários  
- Aplicações empresariais  
- E-mail corporativo  

### Explicação

O servidor funciona como um fornecedor de recursos.  
Sempre que um usuário acessa um sistema, arquivo ou site, existe um servidor atendendo essa requisição.

---

# Servidores de Rede

Um servidor de rede disponibiliza recursos para outros dispositivos conectados.

## Exemplos

- Servidor de arquivos → armazena documentos  
- Servidor web → hospeda sites  
- Servidor de e-mail → gerencia mensagens  
- Servidor de banco de dados → armazena dados  

### Exemplo prático

Ao abrir um arquivo compartilhado na empresa, você está acessando um servidor de arquivos.

---

# Data Center

Um data center é um ambiente físico onde ficam concentrados vários servidores.

## Infraestrutura

- Sistemas de refrigeração  
- Energia redundante  
- Internet de alta velocidade  
- Segurança física  
- Monitoramento constante  

### Explicação

Servidores precisam funcionar continuamente.  
O data center garante estabilidade e disponibilidade.

---

# Linux Server

O Linux é amplamente utilizado em servidores.

## Vantagens

- Estabilidade  
- Segurança  
- Flexibilidade  
- Código aberto  

---

# O que é o Kernel

O kernel é o núcleo do sistema operacional.

## Funções

- Controlar hardware  
- Gerenciar memória  
- Gerenciar processos  
- Controlar dispositivos  

### Explicação

O kernel faz a comunicação entre o software e o hardware.

---

# Distribuições Linux

Uma distribuição Linux é um sistema completo baseado no kernel.

## Inclui

- Interface gráfica (opcional)  
- Programas básicos  
- Ferramentas administrativas  
- Gerenciador de pacotes  

## Principais distribuições

### Debian
- Muito estável  
- Atualizações seguras  

### Ubuntu Server
- Fácil de usar  
- Muito popular  

### RHEL
- Uso corporativo  
- Suporte profissional  

---

# Linux no Mercado Corporativo

O Linux é amplamente utilizado em:

- Servidores web  
- Computação em nuvem  
- Supercomputadores  
- Infraestrutura da internet  

### Explicação

Ele é preferido por empresas devido à confiabilidade e possibilidade de personalização.

---

# Instalação do Debian Server

## Etapas principais

1. Selecionar Graphical Install  
2. Configurar idioma, rede e teclado  
3. Definir senha do root  
4. Configurar disco com LVM  
5. Instalar apenas:
   - SSH  
   - Utilitários padrão  

---

# Tipos de Usuário

## Usuário comum

- Permissões limitadas  
- Uso diário  

## Root (Administrador)

- Controle total do sistema  

### Explicação

O usuário root possui acesso completo e deve ser utilizado com cuidado.

---

# Diretórios Importantes

- /etc → arquivos de configuração  
- /home → diretórios dos usuários  
- /root → diretório do administrador  

---

# Comandos Básicos

```bash
pwd        # mostra diretório atual
ls         # lista arquivos
cd         # muda diretório
clear      # limpa tela
history    # histórico de comandos
cat arquivo.txt  # mostra conteúdo
```

---

# Gerenciamento de Pacotes

```bash
apt update
apt install nome-do-pacote
```

### Explicação

O APT é utilizado para instalar e atualizar softwares no sistema.

---

# Rede no Linux

## Comandos úteis

```bash
ip a
ping google.com
```

### Explicação

- ip a mostra informações de rede  
- ping testa conectividade  

---

# Serviços no Linux

Gerenciados com:

```bash
systemctl
```

## Exemplos

```bash
systemctl status ssh
systemctl start ssh
systemctl stop ssh
systemctl restart ssh
```

### Explicação

Serviços são processos que executam tarefas em segundo plano.

---

# SSH (Acesso Remoto)

O SSH permite acessar o servidor remotamente de forma segura.

### Explicação

É possível administrar o servidor à distância através da rede.

---

# Servidor Web (Apache)

## Instalação

```bash
apt install apache2
```

## Controle

```bash
systemctl start apache2
systemctl stop apache2
```

---

# WordPress e LAMP

## LAMP

- Linux  
- Apache  
- MySQL/MariaDB  
- PHP  

### Explicação

Esse conjunto permite a criação e execução de sites dinâmicos.

---

# Apache Tomcat (Java)

Servidor responsável por executar aplicações Java.

## Instalação

```bash
apt install default-jdk
apt install tomcat11
```

## Acesso

```
http://IP:8080
```

---

# MySQL (Banco de Dados)

## Instalação

```bash
apt install mysql-server
```

## Comandos básicos

```sql
SHOW DATABASES;
CREATE DATABASE agenda;
USE agenda;
```

---

# Deploy de Aplicações Java

Um arquivo .war contém uma aplicação Java pronta.

## Etapas

1. Acessar o Tomcat  
2. Fazer upload do arquivo  
3. Executar deploy  

---

# Conclusão

Essa infraestrutura permite:

- Hospedar aplicações web  
- Gerenciar bancos de dados  
- Executar sistemas Java  
- Administrar servidores remotamente  

## Resumo

- Linux → sistema base  
- Apache → servidor web  
- MySQL → banco de dados  
- Tomcat → aplicações Java  

Essa estrutura é amplamente utilizada em ambientes corporativos.