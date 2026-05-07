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