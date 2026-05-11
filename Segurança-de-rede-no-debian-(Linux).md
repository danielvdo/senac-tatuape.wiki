# Linux Server: NAT, Firewall e Bloqueio de Sites

Este guia mostra como configurar um servidor Linux (Debian) para atuar como:

- Roteador (NAT)  
- Servidor DNS  
- Firewall  
- Bloqueador de sites  

---

# Passo 1 — Instalação do Sistema

## Configuração no VirtualBox

- Ativar **2 placas de rede**:
  - Adaptador 1 → NAT (internet)
  - Adaptador 2 → Rede interna (LAN)

## Instalação do Debian

Selecionar apenas:

- Sistema básico  
- SSH  

---

## Instalação de pacotes adicionais

```bash
apt install vim
apt install linuxlogo
```

## Configuração do banner (opcional)

```bash
cd /etc
ls issue*
cat issue.linuxlogo > issue
```

### Explicação

Isso personaliza a mensagem exibida no login do sistema.

---

# Passo 2 — Configuração de Rede

## Backup do arquivo de rede

```bash
cd /etc/network
cp interfaces interfaces.bkp
```

## Verificar interfaces

```bash
lspci
ip a
```

---

## Configurar IP fixo na rede interna

```bash
nano interfaces
```

Adicionar:

```bash
# LAN
allow-hotplug enp0s8
iface enp0s8 inet static
address 172.16.100.1/24
```

### Explicação

- `enp0s8` → interface da rede interna  
- IP será o **gateway da rede**  

---

## Reiniciar sistema

```bash
reboot
```

## Teste

- Fazer ping do Windows para o IP configurado  

---

# Passo 3 — Configuração de DNS

## Instalar dnsmasq

```bash
apt install dnsmasq
```

## Backup da configuração

```bash
cd /etc
mv dnsmasq.conf dnsmasq.conf.bkp
```

## Editar configuração

```bash
vim dnsmasq.conf
```

Adicionar:

```bash
# LAN
interface=enp0s8
bind-interfaces

# DNS
listen-address=172.16.100.1
server=8.8.8.8
server=8.8.4.4
cache-size=1000
```

### Explicação

- Atua como servidor DNS interno  
- Encaminha consultas para DNS do Google  
- Cache melhora desempenho  

---

# Passo 4 — Configuração de NAT

## Ativar roteamento

```bash
cd /etc/sysctl.d
vim sysctl.conf
```

Adicionar:

```bash
net.ipv4.ip_forward = 1
```

Aplicar:

```bash
sysctl --system
```

### Explicação

Permite que o servidor encaminhe tráfego entre redes (função de roteador).

---

## Configurar Firewall (nftables)

### Iniciar e habilitar

```bash
systemctl start nftables
systemctl enable nftables
```

---

## Backup da configuração

```bash
cd /etc
cp nftables.conf nftables.conf.bkp
```

---

## Editar configuração

```bash
vim nftables.conf
```

Adicionar ao final:

```bash
table ip nat {
  chain postrouting {
    type nat hook postrouting priority 100;
    policy accept;
    oif "enp0s3" masquerade;
  }
}
```

---

## Reiniciar firewall

```bash
systemctl restart nftables
```

Verificar:

```bash
nft list ruleset
```

### Explicação

- `masquerade` → faz NAT  
- Permite que a rede interna acesse a internet  

---

# Passo 5 — Bloqueio de Sites

## Criar lista negra

```bash
cd /etc/dnsmasq.d
vim blacklist.conf
```

Adicionar:

```bash
# Lista negra
address=/netflix.com/0.0.0.0
address=/facebook.com/0.0.0.0
```

---

## Ativar blacklist no DNS

```bash
cd /etc
vim dnsmasq.conf
```

Adicionar:

```bash
# Blacklist
domain-needed
conf-file=/etc/dnsmasq.d/blacklist.conf
```

---

## Reiniciar serviço

```bash
systemctl restart dnsmasq
```

### Explicação

- Sites bloqueados apontam para `0.0.0.0`  
- Isso impede o acesso  

---

# Funcionamento Geral

Este servidor agora atua como:

- Gateway da rede  
- Servidor DNS  
- Firewall  
- Filtro de conteúdo  

---

# Conclusão

Com essa configuração, o servidor:

- Controla o acesso à internet  
- Protege a rede interna  
- Permite bloquear sites indesejados  
- Atua como infraestrutura de rede  

---

# Resumo

- 2 placas de rede: NAT (internet) + LAN  
- IP fixo configurado na rede interna  
- DNS configurado com dnsmasq  
- NAT ativado com ip_forward  
- Firewall configurado com nftables  
- Bloqueio de sites via blacklist  

Esse tipo de configuração é comum em:

- Empresas  
- Escolas  
- Ambientes controlados de rede  

Permite segurança, controle e gerenciamento do tráfego de rede.

---

````markdown id="wikidebiannat02"
# Debian Server: NAT, DNS e Bloqueio de Sites

Este guia apresenta a configuração completa de:

- Rede entre Windows e Debian  
- DNS local com `dnsmasq`  
- NAT no Debian  
- Firewall com `nftables`  
- Bloqueio de sites e redes sociais  

---

# Estrutura da Rede

## Interfaces de Rede

### WAN (Internet)

```text
enp0s3
```

Representa a placa conectada à internet.

---

### LAN (Rede Interna)

```text
enp0s8
```

Representa a rede local interna.

---

## Observação

As placas podem variar dependendo do ambiente.

Exemplo:

- VirtualBox  
- VMware  
- Máquina física  

É possível inverter as placas caso necessário.

---

# Configuração do Windows

## Acessar Configurações de Rede

Caminho:

```text
Rede e Internet
→ Configurações avançadas de rede
→ Selecionar adaptador
→ Mais opções do adaptador
→ Editar
```

---

# Desativar IPv6

Desmarcar:

```text
Protocolo IP Versão 6 (TCP/IPv6)
```

---

# Configurar IPv4

Selecionar:

```text
Protocolo IP Versão 4 (TCP/IPv4)
```

Configurar:

- Endereço IP  
- Gateway  
- DNS  

### Importante

O gateway deve ser o IP do servidor Debian.

---

# Testes no Windows

## Verificar rede

No CMD:

```cmd
ipconfig
```

---

## Testar comunicação

```cmd
ping IP_DO_DEBIAN
```

### Objetivo

Verificar:

- Comunicação com Debian  
- Gateway correto  
- DNS funcionando  

---

# Configuração do DNS no Debian

## Instalar dnsmasq

```bash
apt install dnsmasq
```

---

## Verificar status

```bash
systemctl status dnsmasq
```

---

## Backup da configuração

```bash
cd /etc
mv dnsmasq.conf dnsmasq.conf.bkp
```

---

## Editar configuração

```bash
nano dnsmasq.conf
```

Adicionar:

```bash
# LAN
interface=enp0s8
bind-interfaces

# DNS
listen-address=192.168.x.1
server=8.8.8.8
server=8.8.4.4
cache-size=1000
```

---

# Explicação da Configuração

## interface=enp0s8

Define a interface da rede local.

---

## listen-address

IP do servidor DNS interno.

---

## server=8.8.8.8

Encaminha consultas para DNS do Google.

---

## cache-size

Armazena consultas DNS em cache para melhorar desempenho.

---

# Verificar Configuração do Sistema

```bash
sysctl --system
```

### Explicação

Mostra configurações do kernel e do módulo netfilter.

---

# Configuração do NAT

## Ativar Encaminhamento de Pacotes

```bash
cd /etc/sysctl.d
nano sysctl.conf
```

Adicionar:

```bash
# NAT
net.ipv4.ip_forward=1
```

Salvar e aplicar:

```bash
sysctl --system
```

---

# Explicação

Essa configuração transforma o Debian em um roteador.

Ele passa tráfego entre:

- Rede interna (LAN)  
- Internet (WAN)  

---

# Configuração do Firewall

## Verificar status

```bash
systemctl status nftables
```

---

## Iniciar e habilitar firewall

```bash
systemctl start nftables
systemctl enable nftables
```

---

# Backup da configuração

```bash
cd /etc
cp nftables.conf nftables.conf.bkp
```

---

# Editar configuração

```bash
nano nftables.conf
```

Adicionar ao final:

```bash
table ip nat {
  chain postrouting {
    type nat hook postrouting priority 100;
    policy accept;
    oif "enp0s3" masquerade;
  }
}
```

---

# Explicação do NAT

## masquerade

Permite que computadores da rede interna saiam para internet utilizando o IP do servidor.

---

# Reiniciar Firewall

```bash
systemctl restart nftables
```

Verificar:

```bash
systemctl status nftables
nft list ruleset
```

---

# Bloqueio de Sites e Redes Sociais

## Criar Lista Negra

```bash
cd /etc/dnsmasq.d
nano blacklist.conf
```

Adicionar:

```bash
# Lista negra
address=/netflix.com/0.0.0.0
address=/facebook.com/0.0.0.0
address=/roblox.com/0.0.0.0
```

---

# Explicação

O endereço:

```text
0.0.0.0
```

faz com que o site seja bloqueado.

---

# Ativar Blacklist

Editar:

```bash
cd /etc
nano dnsmasq.conf
```

Adicionar:

```bash
# Blacklist
domain-needed
conf-file=/etc/dnsmasq.d/blacklist.conf
```

---

# Reiniciar Serviço DNS

```bash
systemctl restart dnsmasq
```

---

# Funcionamento da Lista Negra

- Sites na lista → bloqueados  
- Sites fora da lista → liberados  

---

# Objetivo do Bloqueio

Ajuda a:

- Evitar acesso indevido  
- Bloquear redes sociais  
- Impedir jogos de aposta  
- Restringir conteúdos inadequados  
- Aumentar segurança da rede  

---

# Padrão Utilizado na Blacklist

Normalmente é utilizado:

```text
address=/site.com/0.0.0.0
```

---

# Integração com Windows Server

## Configurar Interface de Rede

No Windows Server:

- Desativar IPv6  
- Configurar IPv4  

---

# Configurar Gateway

O gateway deve apontar para o servidor Debian.

---

# Configuração do DNS do Windows Server

## Abrir Gerenciador DNS

1. Abrir Gerenciador DNS  
2. Botão direito no nome do servidor  
3. Propriedades  

---

# Aba Interfaces

Selecionar:

```text
Em todos os endereços IP
```

---

# Encaminhadores

1. Ir em **Encaminhadores**  
2. Desmarcar:

```text
Usar dicas de raiz se encaminhadores não estiverem disponíveis
```

3. Excluir encaminhadores antigos  
4. Adicionar IP do Debian  

---

# Resultado Final

O Windows Server utilizará o Debian como:

- Gateway  
- DNS  
- Firewall  
- Filtro de conteúdo  

---

# Conclusão

Com essa estrutura, o Debian passa a controlar o acesso da rede.

Ele atua como:

- Servidor DNS  
- Firewall  
- Gateway NAT  
- Sistema de bloqueio de sites  

---

# Resumo

- Debian conectado com 2 placas de rede  
- Windows configurado com IPv4 manual  
- dnsmasq usado como DNS local  
- NAT ativado com `ip_forward`  
- Firewall configurado com `nftables`  
- Sites bloqueados via blacklist DNS  
- Windows Server usando Debian como encaminhador DNS  

Esse modelo é muito utilizado em:

- Empresas  
- Laboratórios  
- Escolas  
- Ambientes corporativos controlados
````
