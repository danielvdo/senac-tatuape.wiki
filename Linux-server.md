### Servidores no Mundo Corporativo

No ambiente corporativo, servidores são computadores especializados que fornecem serviços para outros dispositivos da rede (clientes).

Esses serviços podem incluir:
- Armazenamento de arquivos
- Hospedagem de sites
- Banco de dados
- Autenticação de usuários
- Aplicações empresariais
- E-mail corporativo

Analogia:
Um servidor funciona como uma central de serviços. Assim como um restaurante atende vários clientes ao mesmo tempo, o servidor atende vários computadores na rede.

---

### Servidores de Rede

Um servidor de rede é responsável por disponibilizar recursos para outros dispositivos conectados.

Exemplos comuns:
- Servidor de arquivos → armazena documentos da empresa  
- Servidor web → hospeda sites e aplicações  
- Servidor de e-mail → gerencia correios eletrônicos  
- Servidor de banco de dados → guarda informações de sistemas  

Exemplo prático:
Quando um funcionário abre um arquivo compartilhado da empresa, ele está acessando um servidor de arquivos.

---

### Data Center

Um data center é um local projetado para armazenar e operar grandes quantidades de servidores.

Infraestrutura:
- Sistemas de refrigeração
- Energia redundante
- Internet de alta velocidade
- Segurança física
- Monitoramento constante

Analogia:
Funciona como uma grande biblioteca digital.

---

### Linux Server

Grande parte dos servidores utiliza Linux.

Motivos:
- Estável
- Seguro
- Flexível
- Muito usado no mercado

---

### O que é Linux?

O Linux é baseado em um kernel.

### Kernel

Responsável por:
- Controlar hardware
- Gerenciar memória
- Gerenciar processos
- Controlar dispositivos

Analogia:
O kernel é como o motor de um carro.

Linux é open source (código aberto).

---

### Distribuições Linux

Uma distribuição Linux é um sistema completo baseado no kernel.

Inclui:
- Interface gráfica (opcional)
- Programas básicos
- Ferramentas administrativas
- Gerenciador de pacotes

---

### Distribuições populares

Red Hat Enterprise Linux (RHEL)
- Corporativo
- Suporte profissional
- Pago

Ubuntu Server
- Gratuito e versão Pro
- Fácil de usar
- Popular

Debian
- Muito estável
- Totalmente livre
- Atualizações mais lentas

Curiosidade:
Ubuntu foi baseado no Debian.

---

### Android

O Android também usa kernel Linux.

---

### Linux no Mercado Corporativo

Vantagens:
- Baixo consumo
- Alta estabilidade
- Segurança
- Personalização

Usado em:
- Servidores web
- Nuvem
- Supercomputadores
- Internet

---

### Instalação do Debian Server

### Passo 1 — Início
Selecionar:
Graphical Install

---

### Passo 2 — Configuração inicial
Configurar:
- Idioma
- Região
- Teclado
- Rede

Domínio pode ficar em branco.

---

### Passo 3 — Senha root
Definir senha do administrador.

---

### Passo 4 — Particionamento

Selecionar:
Assistido - usar disco inteiro e configurar LVM

LVM:
Gerenciamento flexível de discos.

---

### Passo 5 — Partições

Selecionar:
Partições /home, /var e /tmp separadas

Funções:
- /home → usuários  
- /var → logs  
- /tmp → temporários  

---

### Passo 6 — Pacotes

Selecionar:
- Não (mídia adicional)
- Mirror padrão

Proxy:
Deixar em branco

Participação:
Selecionar Não

Software:
- Servidor SSH
- Utilitários padrão

---

### SSH

Permite acesso remoto ao servidor.

Analogia:
Controle remoto seguro.

---

### Finalização

Seguir com "Sim" nas confirmações.

Sistema será reiniciado.

---

### Login

```text
login: root
password: (senha definida)
```

---

### Desligar Servidor

```bash
shutdown -h now
```

---

### Observação

Servidores geralmente ficam sempre ligados.

Infraestrutura:
- Energia redundante
- Geradores
- Nobreaks

---

### Conclusão

Servidores são essenciais para empresas.

Permitem:
- Armazenar dados
- Executar sistemas
- Manter serviços online
- Conectar usuários

Linux (Debian, Ubuntu, RHEL) é base fundamental dessa infraestrutura.

---

### Tipos de Usuário no Linux (Debian)

Usuário comum ($)
- Permissões limitadas
- Acessa arquivos pessoais
- Executa programas

Usuário root (#)
- Administrador do sistema
- Instala programas
- Altera configurações
- Acesso total

---

### Diretório do Usuário

```bash
~
```

Representa o diretório pessoal  
Exemplo:
```bash
/home/usuario
```

---

### Sair da Sessão

```bash
exit
```

---

### Atalhos do Terminal

Autocompletar:
```bash
TAB
```

Histórico:
- ↑ comando anterior  
- ↓ comando mais recente  

---

### Informações de Rede

```bash
ip a
```

Mostra:
- IP → inet  
- MAC Address → link/ether  

---

### Comandos Básicos

```bash
pwd        # diretório atual
ls         # listar arquivos
cd /       # raiz
cd /home   # pasta home
cd ..      # voltar
cd ~       # diretório pessoal
clear      # limpar tela
history    # histórico
cat arquivo.txt
```

---

### Comandos de Sistema

```bash
shutdown -h now   # desligar
reboot            # reiniciar
```

---

### Gerenciamento de Pacotes (APT)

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

### Diretórios Importantes

```bash
/etc        # configurações
/home       # usuários
/root       # root
/lost+found # recuperação
```

---

### Exemplo Prático (linuxlogo)

```bash
apt install linuxlogo
cd /etc
ls
cat issue.linuxlogo > issue
```

---

### Windows no Corporativo

Windows 11 Enterprise LTSC:
- Estável
- Longo suporte
- Poucas atualizações

---

### Frase pra decorar

$ → usuário comum  
# → root  
~ → pasta pessoal  
ip a → rede  
apt → instalar  
shutdown → desligar  
/etc → configs  
/home → usuários

---

### Comandos e Serviços no Linux (Debian)

Este guia apresenta comandos importantes para administração de servidores Linux.

---

### Informações do Sistema

```bash
hostname
```
Mostra o nome do computador na rede.

```bash
hostnamectl
```
Mostra:
- Hostname
- Sistema operacional
- Kernel
- Arquitetura

---

### Gerenciamento de Serviços (systemd)

```bash
systemctl status nome-do-servico
systemctl start nome-do-servico
systemctl stop nome-do-servico
systemctl restart nome-do-servico
```

Exemplo:
```bash
systemctl status ssh
```

---

### Serviços (Resumo)

Serviços são processos em segundo plano (daemons)

Exemplos:
- SSH
- Web (nginx/apache)
- Banco de dados
- Arquivos

---

### SSH (Acesso Remoto)

SSH permite acessar o servidor remotamente.

Estrutura:
Cliente → Servidor

---

### Conectar via SSH (Linux)

```bash
ssh usuario@ip
```

---

### Cliente SSH (Windows)

PuTTY:
- Leve
- Gratuito
- Simples

Porta padrão:
```text
22
```

---

### Login no Servidor

```text
login as: usuario
password: ****
```

---

### Acesso Root

```bash
su
```
ou
```bash
su -
```

---

### Verificar SSH

```bash
systemctl status ssh
```

---

### Instalar SSH

```bash
apt install openssh-server
systemctl start ssh
```

---

### Frase pra decorar

hostname → nome do servidor  
hostnamectl → info completa  
systemctl → serviços  
ssh → acesso remoto  
su → virar root

---

### Instalação Debian — Servidor Web

---

### Instalação do Debian (Modo Servidor Web)

Nome de domínio:
```text
domain.com.br
```

Outras opções:
- Mídia adicional → NÃO
- Proxy → em branco
- Perguntas → Sim

Seleção de software:
- Servidor Web
- Servidor SSH
- Utilitários padrão

---

### Definir IP Fixo

Exemplo:
```text
IP: 10.26.44.222/24
Gateway: 10.26.44.1
```

---

### Configurar Rede

```bash
cd /etc/network
cp interfaces interfaces.bkp
nano interfaces
```

Alterar:
```bash
iface enp0s3 inet dhcp
```

Para:
```bash
iface enp0s3 inet static
    address 10.26.44.222
    netmask 255.255.255.0
    gateway 10.26.44.1
```

Comentar:
```bash
#auto enp0s3
```

Salvar:
```text
Ctrl + O
Enter
Ctrl + X
```

---

### Configurar DNS

```bash
apt install systemd-resolved
systemctl status systemd-resolved
```

```bash
cd /etc/systemd
cp resolved.conf resolved.conf.bkp
nano resolved.conf
```

Configurar:
```bash
[Resolve]
DNS=8.8.8.8 8.8.4.4
```

Reiniciar:
```bash
systemctl restart systemd-resolved
```

---

### Reiniciar Rede

```bash
systemctl restart networking
```
ou
```bash
reboot
```

---

### Testes

```bash
ip a
```

```bash
ping google.com
```

Windows:
```bash
ping 10.26.44.222
```

Navegador:
```text
http://10.26.44.222
```

---

### Gerenciar Apache

```bash
systemctl stop apache2
systemctl start apache2
```

---

### Criar Página Web

```bash
cd /var/www/html
rm index.html
nano index.html
```

HTML:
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

Salvar:
```text
Ctrl + O
Enter
Ctrl + X
```

---

### Resultado

Acessar:
```text
http://10.26.44.222
```

---

### Resumo

Configurado:
- Servidor Debian
- IP fixo
- DNS
- Apache
- Página web

---

### Frase pra decorar

IP fixo → rede  
DNS → internet  
Apache → site  
HTML → página