# Windows Server

O Windows Server é um sistema operacional da Microsoft voltado para empresas.

---

## O que é Windows Server?

Serve para:
- Controlar vários computadores
- Armazenar dados
- Rodar serviços
- Funcionar 24h

Analogia:  
É o “cérebro da empresa”.

---

## Funções do Windows Server

### Gerenciamento de Usuários
- Criar contas
- Definir permissões
- Controlar logins

Ferramenta:
- Active Directory

---

### Compartilhamento de Arquivos
- Pastas compartilhadas
- Controle de acesso
- Armazenamento centralizado

---

### Serviços de Rede
- DHCP → distribui IP
- DNS → resolve nomes
- Servidor Web
- Impressão

---

### Segurança
- Controle de acesso
- Políticas de senha
- Firewall
- Auditoria

---

### Virtualização
- Hyper-V
- Máquinas virtuais
- Vários sistemas no mesmo servidor

---

### Aplicações
- ERP
- Banco de dados
- Sistemas internos

---

## Diferença: Windows x Windows Server

Windows comum:
- Uso pessoal
- 1 usuário
- Interface simples

Windows Server:
- Uso empresarial
- Vários usuários
- Gerencia rede

---

## Onde é usado?
- Empresas
- Escolas
- Hospitais
- Bancos
- Data centers

---

## Versões

### Windows Server Standard
- Pequenas/médias empresas
- Recursos limitados

### Windows Server Datacenter
- Completo
- Grandes empresas
- Alta virtualização

---

## Windows Server 2022
- Mais seguro
- Melhor desempenho
- Suporte atualizado

---

## Instalação

Passos:
- Iniciar ISO
- Escolher idioma
- Avançar

Selecionar:
Datacenter (com interface gráfica)

---

## NIC Teaming

Une placas de rede

Vantagens:
- Mais velocidade
- Redundância
- Melhor desempenho

Configuração:
- Modo → Alternar independente
- Balanceamento → Dinâmico

---

## Configurar IP

```text
IP: 192.168.32.10
Máscara: 255.255.255.0
Gateway: 192.168.32.1
```

---

## Alterar Nome do Servidor

Exemplo:
```text
SRVDaniel
```

---

## Observação

Se algo não aplicar:
- Reiniciar o servidor

---

## Conclusão

O Windows Server permite:
- Controle da rede
- Segurança
- Organização
- Serviços centralizados

---

# RAID 1 e RAID 5 — Conceitos e Configuração

## RAID 1 — Espelhamento (Mirror)

O RAID 1 é um sistema de espelhamento de dados.

Isso significa que:

- Dois discos rígidos (HDs ou SSDs) trabalham em conjunto;
- Tudo que é gravado em um disco é copiado automaticamente para o outro;
- Se um disco falhar, o outro continua funcionando normalmente.

### Objetivo do RAID 1

O principal objetivo é aumentar a segurança dos dados.

### Importante

RAID **não substitui backup**.  
Ele complementa o backup, oferecendo redundância e maior proteção.

### Quantidade de discos

O RAID 1 funciona em pares:

- mínimo: 2 discos
- normalmente sempre em múltiplos de 2

Exemplo:

```text
2 discos = 1 espelho
4 discos = 2 pares espelhados
```

---

## MBR e GPT

Antes de configurar RAID, é importante entender o tipo de partição:

### MBR (Master Boot Record)

- suporta até 2 TB por disco
- tecnologia mais antiga

### GPT (GUID Partition Table)

- suporta discos maiores que 2 TB
- mais moderno
- recomendado atualmente

---

## Discos Dinâmicos no Windows

Dependendo da versão do Windows:

- versões antigas podem exigir conversão manual para disco dinâmico;
- versões mais novas geralmente fazem isso automaticamente.

---

## Como criar RAID 1 no Windows

1. Abrir o **Gerenciamento de Disco**
2. Clicar com botão direito no disco principal
3. Selecionar:
```text
Adicionar Espelho
```
4. Escolher o segundo disco
5. Confirmar configuração

### Atenção

Durante o processo:

❌ Evite marcar formatação rápida sem necessidade, especialmente em ambientes corporativos, pois isso pode causar falhas ou inconsistências.

---

## Se um disco falhar no RAID 1

Se um HD apresentar defeito:

1. Remova o disco com falha;
2. Instale um novo disco;
3. Refaça o espelhamento;

O sistema sincronizará automaticamente os dados do disco saudável para o novo.

---

# RAID 5 — Paridade Distribuída

O RAID 5 utiliza paridade para proteger dados.

### Requisitos mínimos

- mínimo de 3 discos

---

## Como funciona o RAID 5

No RAID 5:

- os dados são distribuídos entre os discos;
- informações de paridade também são distribuídas;
- se 1 disco falhar, os dados podem ser reconstruídos.

### Exemplo:

Se houver 5 discos:

```text
4 armazenam dados
1 armazena paridade distribuída
```

Mas essa paridade não fica fixa em apenas um disco — ela é alternada entre todos.

---

## Vantagens do RAID 5

- maior desempenho de leitura
- tolerância à falha de 1 disco
- melhor aproveitamento de espaço

---

## Desempenho

RAID 5 oferece:

- leitura rápida
- gravação eficiente
- equilíbrio entre velocidade e segurança

---

## Se houver falha em RAID 5

Se um disco falhar:

1. Substitua o disco defeituoso;
2. Vá ao Gerenciamento de Disco;
3. Clique com botão direito;
4. Selecione:

```text
Reparar Volume
```

O sistema iniciará a reconstrução automaticamente.

---

## Observação Importante

Durante a reconstrução:

- o desempenho pode ficar reduzido;
- não desligue o servidor.

---

## Resumo Comparativo

| Tipo RAID | Mínimo de Discos | Segurança | Velocidade | Tolerância a Falhas |
|--------|------------------|------------|-------------|----------------------|
| RAID 1 | 2                | Alta       | Média       | 1 disco por espelho |
| RAID 5 | 3                | Alta       | Alta leitura | 1 disco |

---

## Conclusão

### RAID 1:
Ideal para máxima segurança simples.

### RAID 5:
Ideal para equilíbrio entre desempenho, espaço e redundância.

Ambos aumentam proteção, mas nunca substituem backup externo.