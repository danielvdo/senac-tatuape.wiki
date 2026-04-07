### Servidores no Mundo Corporativo

Servidores são computadores que fornecem serviços para outros dispositivos (clientes).

Serviços:
- Arquivos
- Sites
- Banco de dados
- Autenticação
- Aplicações
- E-mail

Analogia:
Servidor = restaurante atendendo vários clientes.

---

### Servidores de Rede

Tipos:
- Arquivos → documentos
- Web → sites
- E-mail → mensagens
- Banco de dados → sistemas

---

### Data Center

Local com vários servidores

Infraestrutura:
- Refrigeração
- Energia redundante
- Segurança
- Internet rápida

---

### Linux Server

Muito usado por ser:
- Estável
- Seguro
- Flexível

---

### Kernel

Núcleo do sistema:
- Controla hardware
- Gerencia memória
- Processos

---

### Distribuições Linux

- RHEL → corporativo
- Ubuntu → fácil
- Debian → estável

---

### Linux no Mercado

Usado em:
- Servidores
- Nuvem
- Internet

---

### Instalação Debian (Resumo)

Graphical Install  
Configurar idioma, rede e senha root  
Selecionar:
- SSH
- Utilitários padrão  

---

### Tipos de Usuário

```bash
$ → usuário comum
# → root
```

---

### Diretório

```bash
~ → /home/usuario
```

---

### Comandos Básicos

```bash
ls
cd
pwd
clear
history
cat arquivo
```

---

### Sistema

```bash
shutdown -h now
reboot
```

---

### Pacotes

```bash
apt update
apt install pacote
```

---

### Diretórios

```bash
/etc
/home
/root
```

---

### Rede

```bash
ip a
```

---

### Serviços (systemd)

```bash
systemctl status serviço
systemctl start serviço
systemctl stop serviço
systemctl restart serviço
```

---

### SSH

```bash
ssh usuario@ip
```

```bash
su
```

---

### Servidor Web (Apache)

```bash
apt install apache2
systemctl start apache2
```

---

### IP Fixo

```bash
nano /etc/network/interfaces
```

---

### DNS

```bash
nano /etc/systemd/resolved.conf
```

---

### Testes

```bash
ip a
ping google.com
```

---

### Criar Site

```bash
cd /var/www/html
nano index.html
```

---

### Frases pra decorar

Servidor → fornece serviço  
Linux → base dos servidores  
SSH → acesso remoto  
systemctl → serviços  
apt → instalar  
Apache → site  

---

### Conclusão Geral

Este conteúdo cobre os fundamentos essenciais de administração Linux no ambiente corporativo.

Você aprendeu:
- Conceito de servidores
- Estrutura Linux
- Comandos principais
- Gerenciamento de serviços
- Acesso remoto (SSH)
- Configuração de rede
- Criação de servidor web

Com esse conhecimento, já é possível:
- Administrar um servidor básico
- Trabalhar com infraestrutura de TI
- Entender ambientes reais de empresas

Este é o ponto de partida para áreas como:
- Suporte técnico
- Administração de sistemas
- Redes
- Segurança da informação