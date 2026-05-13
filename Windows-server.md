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

---

# Tipos de Rede — Workgroup vs Cliente-Servidor (Active Directory)

Este guia explica os dois principais modelos de rede:

- Workgroup (Grupo de Trabalho)
- Cliente-Servidor (Active Directory)

---

## Rede Workgroup (Grupo de Trabalho)

### O que é?

É uma rede simples e descentralizada, onde cada computador funciona de forma independente.

---

### Características

- Usuários e senhas ficam em cada computador
- Não existe servidor central
- Cada máquina precisa ser configurada separadamente
- Indicado para redes pequenas (até ~20 computadores)

---

### Analogia

É como um grupo de pessoas sem chefe:  
cada um cuida do seu próprio trabalho.

---

### Desvantagens

- Difícil de gerenciar
- Pouca segurança
- Não escala bem

---

## Rede Cliente-Servidor (Active Directory)

### O que é?

É uma rede centralizada, onde existe um servidor que controla tudo.

Esse servidor roda o Active Directory (AD) no Windows Server.

---

### Características

- Usuários centralizados
- Login único em qualquer máquina
- Controle de acesso
- Alta segurança
- Ideal para empresas

---

### Analogia

É como uma empresa com um chefe (servidor):

- Controla quem entra
- Define permissões
- Organiza tudo

---

## Active Directory (AD)

Ao instalar o AD, o servidor se torna um:

### Controlador de Domínio (Domain Controller - DC)

- Responsável por gerenciar toda a rede
- Considerado o “cérebro da rede”

---

## Estrutura de Domínio

Exemplo:

```text
bruss.tec
├── sp.bruss.tec
└── sc.bruss.tec
```

Isso forma uma estrutura chamada **árvore de domínio**.

---

## RODC (Read-Only Domain Controller)

### O que é?

Controlador de domínio somente leitura.

---

### Características

- Cópia do servidor principal
- Não permite alterações críticas

---

### Analogia

Como uma filial com acesso limitado:

- Pode consultar dados
- Não pode modificar

---

## Instalação do Active Directory

### Pré-requisitos

- Nome do servidor definido
- IP fixo configurado
- Espaço em disco disponível
- DNS (instalado junto com o AD)

---

### Instalação

1. Abrir **Gerenciador do Servidor**
2. Clicar em:

```text
Gerenciar → Adicionar funções e recursos
```

3. Selecionar o servidor
4. Marcar:

```text
Serviços de Domínio Active Directory
```

5. Clicar em **Adicionar recursos**
6. Avançar até instalar

---

### Promover a Controlador de Domínio

Após instalar:

- Clique em:

```text
Promover este servidor a um controlador de domínio
```

---

### Configuração

- Escolher:

```text
Adicionar uma nova floresta
```

- Definir domínio (ex: bruss.tec)
- Escolher nível funcional
- Criar senha de recuperação
- Finalizar instalação

O servidor será reiniciado.

---

## DHCP — Distribuição de IP

### O que é?

Serviço que distribui IP automaticamente na rede.

---

### Analogia

Como um atendente que entrega números (IPs) para cada dispositivo.

---

## Instalação do DHCP

1. Abrir **Gerenciador do Servidor**
2. Clicar em:

```text
Gerenciar → Adicionar funções e recursos
```

3. Selecionar:

```text
Servidor DHCP
```

4. Avançar até instalar

---

## Configurar Escopo DHCP

### Exemplo de configuração

```text
IP inicial: 192.168.32.100
IP final: 192.168.32.200
Duração: 2 horas
DNS: 192.168.32.10
Gateway: 192.168.32.1
```

---

### Criar Escopo

1. Abrir:

```text
Ferramentas → DHCP
```

2. Clicar com botão direito em **IPv4**
3. Selecionar:

```text
Novo Escopo
```

4. Configurar:

- Nome
- Intervalo de IP
- Tempo de concessão
- Gateway
- DNS

Ignorar WINS.

---

## Testar DHCP

Em outro computador:

```bash
ipconfig
```

Verificar:

- IP dentro do intervalo
- DNS correto
- Gateway correto

---

## Comparação Geral

| Característica | Workgroup | Active Directory |
|-------------|-----------|------------------|
| Tipo | Descentralizado | Centralizado |
| Usuários | Local | Central |
| Segurança | Baixa | Alta |
| Escalabilidade | Limitada | Alta |

---

## Resumo

- Workgroup → simples, doméstico, pequeno
- Active Directory → profissional, seguro, empresarial

---

## Estrutura Completa de Rede Moderna

Ambientes corporativos utilizam:

- Active Directory (controle)
- DHCP (IP automático)
- DNS (resolução de nomes)

---

## Conclusão

O modelo Cliente-Servidor com Active Directory é essencial para redes modernas.

Ele permite:

- Controle total da rede
- Organização de usuários
- Segurança avançada
- Escalabilidade

Sem esse modelo, redes empresariais se tornam difíceis de gerenciar.

---

# Active Directory — Unidades Organizacionais, Usuários e Controle de Acesso

## Criar Unidade Organizacional (OU)

Passos:

- Abrir: **Ferramentas → Usuários e Computadores do Active Directory**
- Clicar com botão direito no nome do servidor
- Selecionar:
  - Novo → Unidade Organizacional
- Definir um nome
- Confirmar

---

## Criar Usuário no Active Directory

Formas de criar:

- Botão direito na área branca → Novo → Usuário
- Ou: Ação → Novo → Usuário

Passos:

- Inserir nome do usuário
- Avançar
- Definir senha

---

## Opções de Senha

Durante a criação, existem 4 opções:

1. Usuário deve alterar a senha no próximo logon  
2. Usuário não pode alterar a senha  
3. A senha nunca expira  
4. Conta desabilitada  

Atenção:

- Algumas opções não podem ser marcadas juntas
- Selecionar com cuidado

---

## Gerenciar Usuário

Clicar com botão direito no usuário permite:

- Propriedades
- Desabilitar conta
- Redefinir senha
- Mover usuário
- Outras configurações

Obs:

- Duplo clique também abre Propriedades

---

## Criar Administrador Secundário

Objetivo:

- Evitar perda de acesso ao servidor

Passos:

- Ir em: Users
- Clicar com botão direito em um administrador existente
- Selecionar: Copiar
- Criar novo usuário administrador

Após criar:

- Mover para uma OU (pasta) criada

Vantagem:

- Permite acesso ao servidor caso a senha do administrador principal seja esquecida
- Possível redefinir senha do administrador principal

---

## Adicionar Computador ao Domínio

Pré-requisito:

- O computador deve conseguir se comunicar com o servidor (DNS funcionando)

Teste:

```bash
ping nome_do_dominio
```

Exemplo:

```bash
ping daniel.tec
```

Se responder → OK

---

### Entrar no domínio

Passos:

- Ir em:
  - Configurações → Sistema → Sobre
- Clicar em:
  - Configurações avançadas do sistema
- Aba:
  - Nome do computador
- Clicar em:
  - Alterar

Selecionar:

- Domínio

Inserir:

```text
daniel.tec
```

Depois:

- Inserir usuário e senha do administrador do servidor

Finalizar:

- Reiniciar o computador

Login:

- Entrar com usuário criado no servidor

---

## Controle de Acesso — Horário de Logon

Definir horário que o usuário pode acessar:

Passos:

- Abrir: Usuários e Computadores do Active Directory
- Clicar duas vezes no usuário
- Ir na aba: Conta
- Clicar em: Horário de logon

Configurar:

- Definir dias e horários permitidos

Finalizar:

- OK → Aplicar

---

## Controle de Acesso — Computadores Permitidos

Definir em quais computadores o usuário pode logar:

Passos:

- Abrir propriedades do usuário
- Aba: Conta
- Clicar em: Fazer logon em...

Alterar:

- De: Todos os computadores
- Para: Os seguintes computadores

Adicionar:

- Nome dos computadores permitidos

Finalizar:

- OK → Aplicar

---

## Observações

- Para alterar configurações:
  - Usar botão Editar quando necessário
- Em ambiente corporativo:
  - Sempre abrir chamado ou comunicar via e-mail antes de querer mudanças nos usuários (não faça nada quando eles apenas falaram, só apenas faça quando abrir o chamado)

---

## Resumo

- Criar OU organiza a rede
- Usuários são gerenciados pelo Active Directory
- Administrador secundário evita perda de acesso
- Computadores podem entrar no domínio
- É possível controlar:
  - Horários de acesso
  - Máquinas permitidas

---

## Conclusão

O Active Directory permite controle total da rede:

- Gerenciamento de usuários
- Controle de acesso
- Organização por unidades
- Segurança centralizada

Essas práticas são essenciais em ambientes corporativos.

---

# Gerenciamento de Grupos e Permissões no Windows Server

Este guia explica como funcionam os grupos, seus tipos, escopos e como controlar permissões de acesso em pastas.

---

# Tipos de Grupo

Ao criar um grupo no servidor, é necessário escolher o tipo.

## Distribuição

- Utilizado para criar listas de e-mail  
- Não define permissões no sistema  

### Explicação

Serve apenas para comunicação, como enviar e-mails para vários usuários ao mesmo tempo.

---

## Segurança

- Utilizado para definir permissões  
- Controla acesso a arquivos, pastas e recursos  

### Explicação

Esse é o tipo mais usado em servidores, pois permite controlar quem pode acessar o quê.

---

# Escopo do Grupo

O escopo define até onde o grupo pode ser utilizado dentro da rede.

## Domínio Local

- Usado apenas dentro de um domínio específico  

### Explicação

Permite adicionar usuários de qualquer lugar, mas só pode ser usado para dar permissões dentro daquele domínio.

---

## Global

- Contém usuários do próprio domínio  

### Explicação

É usado para organizar usuários de um mesmo domínio, geralmente por função (ex: vendedores, TI).

---

## Universal

- Pode conter usuários de toda a floresta  

### Explicação

É utilizado em ambientes maiores, com vários domínios conectados.

---

# Adicionando Usuários ao Grupo

## Método 1 (pelo grupo)

1. Clique no grupo criado  
2. Vá em **Membros**  
3. Adicione os usuários desejados  

---

## Método 2 (pelo usuário)

1. Acesse o usuário  
2. Vá em **Membro de**  
3. Adicione o grupo desejado  

---

# Grupos dentro de Grupos

É possível adicionar grupos dentro de outros grupos.

## Exemplo

- Grupo: `Vendas`  
- Grupo: `Vendedores`  

Você pode adicionar o grupo **Vendas** dentro do grupo **Vendedores**.

### Explicação

Isso facilita a administração, pois você organiza permissões em níveis.

---

# Compartilhamento de Pastas

Você pode criar pastas no servidor para uso na rede.

## Tipos de Permissão

### Leitura

- Usuário pode apenas visualizar  
- Não pode modificar arquivos  

### Leitura/Gravação

- Usuário pode visualizar  
- Pode editar, criar e excluir arquivos  

---

# Configuração de Permissões

Após criar uma pasta:

1. Clique com botão direito  
2. Vá em **Propriedades**

---

## Aba Compartilhamento

- Acesse **Compartilhamento Avançado**  
- Defina quantas pessoas podem acessar simultaneamente  
- Adicione comentários (opcional)  

### Explicação

Essa aba controla o acesso pela rede.

---

## Aba Segurança

- Adicionar ou remover usuários  
- Definir permissões específicas:
  - Permitir  
  - Negar  
  - Apenas leitura  

### Explicação

Essa aba controla exatamente o que cada usuário pode fazer.

---

# Comportamento do Usuário

Quando um usuário acessa o sistema:

- Ele só pode acessar pastas com permissão  
- Ao tentar acessar algo sem permissão:
  - O sistema bloqueia  
  - Aparece aviso de acesso negado  

### Explicação

Isso garante segurança e controle dentro do ambiente corporativo.

---

# Conclusão

O uso de grupos e permissões permite:

- Organizar usuários  
- Controlar acesso a arquivos  
- Aumentar segurança  
- Facilitar administração do sistema  

Essa prática é essencial em ambientes corporativos com múltiplos usuários.

---

# Resumo

- Grupos podem ser de **Distribuição** (e-mail) ou **Segurança** (permissões)  
- Escopos definem alcance: **Domínio Local**, **Global** e **Universal**  
- Usuários podem ser adicionados pelo grupo ou pelo próprio usuário  
- É possível adicionar **grupos dentro de grupos** para melhor organização  
- Pastas podem ter permissões de:
  - Leitura  
  - Leitura/Gravação  
- Permissões são configuradas nas abas:
  - Compartilhamento  
  - Segurança  
- Usuários só acessam o que têm permissão  

**Isso garante organização, controle e segurança no ambiente corporativo.**

---
# Script de Logon e Controle de Acesso no Windows Server

Este guia explica como configurar scripts de logon e controlar a visibilidade de pastas para usuários em um ambiente de rede.

---

# Script de Logon

O script de logon é executado automaticamente quando o usuário faz login no sistema.

Ele pode ser usado para:

- Mapear unidades de rede  
- Abrir programas  
- Abrir sites  
- Automatizar tarefas  

---

# Local do Script

Os scripts devem ser armazenados no seguinte caminho:

```
Windows → SYSVOL → sysvol → NOME_DO_SERVIDOR → scripts
```

### Explicação

Esse diretório é compartilhado automaticamente no domínio, permitindo que todos os usuários tenham acesso ao script no momento do logon.

---

# Criando o Script

O script deve ser criado em um arquivo com extensão:

- `.bat`  
- `.cmd`  

## Exemplo de criação

1. Abrir o Bloco de Notas  
2. Escrever os comandos  
3. Salvar como:

```
logon.cmd
```

> Importante: selecionar **"Todos os arquivos"** ao salvar.

---

# Comandos Utilizados

## Mapear unidade de rede

```bat
net use p: \\servidor\projeto
```

### Explicação

- `p:` → letra da unidade  
- `\\servidor\projeto` → caminho da pasta compartilhada  

---

## Abrir site

```bat
start http://www.youtube.com
```

---

## Abrir programa

```bat
start %windir%\system32\notepad.exe
```

### Explicação

O comando `start` executa programas, arquivos ou abre sites automaticamente ao logar.

---

# Aplicando o Script ao Usuário

1. Acessar os usuários no servidor  
2. Selecionar o usuário desejado  
3. Abrir **Propriedades**  
4. Ir até a aba **Perfil**  
5. No campo **Script de logon**, inserir o nome do arquivo:

```
logon.cmd
```

---

# Boas Práticas

- Não usar caracteres especiais:
  - ç, ã, espaços  
- Garantir que o nome do arquivo esteja correto  
- Conferir a extensão (.bat ou .cmd)  
- Utilizar nomes exatos dos caminhos  

---

# Dicas Importantes

- Você pode copiar o caminho da pasta em:
  - Propriedades → Compartilhamento  
- Isso evita erros no script  

- Ao salvar:
  - Selecionar "Todos os arquivos"  
  - Definir manualmente `.cmd` ou `.bat`  

- Evitar abrir programas desnecessários no logon (ex: Paint)

---

# Ocultar Arquivos e Pastas

É possível esconder arquivos/pastas de usuários que não possuem permissão.

## Caminho

1. Gerenciador do Servidor  
2. Serviços de Arquivo e Armazenamento  
3. Compartilhamentos  
4. Selecionar a pasta  
5. Propriedades  
6. Configurações  

## Ativar

- Habilitar **Enumeração Baseada em Acesso**

---

## Explicação

Com essa opção ativada:

- O usuário só vê pastas que tem permissão  
- Pastas sem acesso ficam invisíveis  

---

# Requisito Importante

Para funcionar corretamente:

- Criar pastas separadas por usuário  
- Definir permissões específicas  
- Compartilhar corretamente  

---

# Conclusão

Scripts de logon permitem automatizar tarefas no ambiente corporativo.

Já a enumeração baseada em acesso aumenta a segurança ao esconder conteúdos não autorizados.

---

# Resumo

- Script de logon automatiza ações ao entrar no sistema  
- Deve ser salvo como `.bat` ou `.cmd`  
- Local padrão: SYSVOL → scripts  
- Comandos principais:
  - `net use` → mapear rede  
  - `start` → abrir programas ou sites  
- Script é configurado no perfil do usuário  
- Evitar erros de nome e extensão  
- Enumeração baseada em acesso oculta pastas sem permissão  

Isso melhora organização, automação e segurança no servidor.

---

# Pasta Oculta na Rede com Permissões (Windows Server)

Este guia explica como:

- Criar uma pasta oculta na rede  
- Configurar acesso por usuário  
- Garantir que cada usuário veja apenas sua própria pasta  
- Restringir permissões de modificação  

---

# Criação da Pasta

1. Criar uma pasta em algum volume do servidor  
2. Clicar com botão direito → **Propriedades**  
3. Ir até **Compartilhamento**  
4. Clicar em **Compartilhamento Avançado...**  
5. Marcar **Compartilhar esta pasta**

---

# Ocultando a Pasta

Renomear o compartilhamento com:

```
HOME$
```

### Explicação

- O símbolo `$` oculta a pasta na rede  
- A pasta ainda pode ser acessada via caminho direto  

Exemplo:

```
\\SERVIDOR\HOME$
```

---

# Permissões de Compartilhamento

1. Clicar em **Permissões**  
2. Remover todos os usuários  
3. Adicionar:

```
Usuários do domínio
```

---

# Configuração no Active Directory

1. Abrir **Gerenciador do Servidor**  
2. Ir em **Ferramentas**  
3. Abrir **Usuários e Computadores do Active Directory**  
4. Selecionar os usuários desejados  
5. Clicar em **Propriedades**  
6. Ir até a aba **Perfil**

---

# Pasta Base (Home Folder)

1. Marcar **Conectar**  
2. Escolher uma letra (ex: H:)  
3. Inserir:

```
\\NOME_DO_SERVIDOR\HOME$\%USERNAME%
```

---

# Explicação do %USERNAME%

- Cria automaticamente uma pasta para cada usuário  
- Cada usuário acessa apenas sua própria pasta  

Exemplo:

```
\\servidor\HOME$\joao
```

---

# Segurança e Acesso

- Usuários não veem pastas de outros  
- Porém, se souberem o caminho e tiverem permissão, podem tentar acessar  

---

# Permissões Avançadas (Controle de Modificação)

Para permitir que apenas o usuário modifique sua própria pasta:

## Passos

1. Ir em **Propriedades da pasta**  
2. Aba **Segurança**  
3. Clicar em **Avançado**  
4. **Desabilitar herança**

---

## Configurar permissões

1. Clicar em **Selecionar uma entidade de segurança**  
2. Adicionar:

```
Usuários
```

3. Marcar apenas:

- **Modificar**

4. Em **Aplicável a:**

Selecionar:

```
Esta pasta somente
```

---

# Ajuste no Compartilhamento

No compartilhamento avançado:

- Remover **Todos**  
- Adicionar **Usuários do domínio**  

---

# Ocultar Pastas de Outros Usuários

## Ativar Enumeração Baseada em Acesso

1. Ir em **Gerenciador do Servidor**  
2. **Serviços de Arquivo e Armazenamento**  
3. **Compartilhamentos**  
4. Selecionar a pasta  
5. **Propriedades**  
6. **Configurações**  
7. Ativar:

```
Enumeração baseada em acesso
```

---

## Explicação

- Usuários só veem o que têm permissão  
- Pastas sem acesso ficam invisíveis  

---

# Boas Práticas

- Usar `$` para ocultar compartilhamentos  
- Configurar permissões corretamente  
- Evitar acesso amplo (ex: Todos)  
- Separar pastas por usuário  
- Validar acessos com testes  

---

# Conclusão

Esse método permite:

- Organização por usuário  
- Segurança no acesso a arquivos  
- Controle de permissões  
- Ocultação de dados sensíveis  

---

# Resumo

- Pasta compartilhada com `$` fica oculta  
- Permissões devem incluir apenas usuários do domínio  
- `%USERNAME%` cria pastas individuais automaticamente  
- Permissões avançadas controlam quem pode modificar  
- Enumeração baseada em acesso oculta pastas sem permissão  

Esse modelo é padrão em ambientes corporativos para gerenciamento de arquivos de usuários.

---

# GPO (Group Policy Objects)

## Visão Geral

GPO (Group Policy Object) são políticas utilizadas no Active Directory para:

- Controlar usuários  
- Controlar computadores  
- Padronizar ambientes  
- Restringir ações  
- Automatizar configurações  

### Analogia

A GPO funciona como um conjunto de regras da empresa aplicado automaticamente aos computadores e usuários da rede.

---

# Conceitos Importantes

## Onde a GPO pode ser aplicada

As GPOs podem ser aplicadas em:

- Usuários  
- Computadores  

### Importante

GPO não é aplicada diretamente em grupos.

---

# Vinculação da GPO

Uma GPO normalmente é vinculada a:

- Unidade Organizacional (OU)  
- Domínio  
- Site  

### Mais utilizado

Na maioria dos ambientes corporativos, as GPOs são vinculadas em OUs.

---

# Políticas x Preferências

## Políticas

São regras obrigatórias.

O usuário:

- Não consegue alterar  
- Deve seguir obrigatoriamente  

### Analogia

Política = Lei

---

## Preferências

São configurações iniciais ou sugestões.

O usuário:

- Pode alterar depois  

### Analogia

Preferência = Recomendação

---

# Atualizar GPO Manualmente

## Comando

```cmd
gpupdate /force
```

---

## Explicação

Esse comando:

- Atualiza políticas imediatamente  
- Evita esperar sincronização automática  
- É muito usado em testes e suporte técnico  

---

# Ocultar Disco Local C:

## Objetivo

Impedir que o usuário:

- Veja o Disco C:  
- Acesse o Disco C:  

### Finalidade corporativa

- Forçar armazenamento em rede  
- Reduzir perda de arquivos locais  
- Melhorar controle de dados  

---

# Criando a GPO

## Passo a Passo

1. Abrir:

```
Gerenciador do Servidor
```

2. Ir em:

```
Ferramentas → Gerenciamento de Política de Grupo
```

3. Localizar:

- Domínio  
- OU desejada  

4. Botão direito na OU:

```
Criar um GPO neste domínio e vinculá-lo aqui
```

---

# Nome da GPO

Exemplo:

```text
Impedir e ocultar o disco local
```

### Boa prática

Utilizar nomes claros e organizados.

---

# Editar a GPO

Botão direito na GPO → Editar

---

# Ocultar Unidade C:

## Caminho

```text
Configuração do Usuário
→ Políticas
→ Modelos Administrativos
→ Componentes do Windows
→ Explorador de Arquivos
```

---

## Política

```text
Ocultar estas unidades específicas em Meu Computador
```

### Configuração

- Habilitar  
- Selecionar Disco C:  

---

## Resultado

O usuário não verá o Disco C:.

---

# Impedir Acesso ao Disco C:

No mesmo local:

```text
Impedir o acesso a unidades do Meu Computador
```

### Configuração

- Habilitar  
- Aplicar  
- OK  

---

# Resultado Final

Mesmo digitando o caminho manualmente:

```text
C:
```

O usuário não conseguirá acessar.

---

# Bloquear CMD e PowerShell

## Objetivo

Impedir:

- Uso do CMD  
- Uso do PowerShell  
- Execução de comandos  

### Benefícios

- Mais segurança  
- Menor risco de alterações indevidas  
- Redução de uso não autorizado  

---

# Criar Nova GPO

Exemplo:

```text
Impedir CMD e PowerShell
```

---

# Bloquear Prompt de Comando (CMD)

## Caminho

```text
Configuração do Usuário
→ Modelos Administrativos
→ Sistema
```

---

## Política

```text
Impedir o acesso ao Prompt de Comando
```

### Configuração

- Habilitar  
- Aplicar  
- OK  

---

# Bloquear PowerShell

## Política

```text
Não executar aplicativos especificados do Windows
```

### Configuração

- Habilitar  
- Mostrar  

Adicionar:

```text
powershell.exe
powershell_ise.exe
pwsh.exe
```

Aplicar → OK

---

# Resultado Final

O usuário:

- Não acessa o Disco C:  
- Não usa CMD  
- Não usa PowerShell  

---

# Benefícios Corporativos

Esse tipo de política ajuda a:

- Padronizar computadores  
- Evitar alterações indevidas  
- Reduzir riscos de segurança  
- Centralizar arquivos na rede  

---

# Observação Importante

Bloquear CMD e PowerShell pode:

- Atrapalhar suporte técnico  
- Impedir scripts legítimos  
- Limitar automações  

### Recomendação

Aplicar apenas onde realmente necessário.

---

# Resumo Rápido

- GPO aplica regras no Active Directory  
- É vinculada normalmente em OUs  
- Políticas são obrigatórias  
- Preferências podem ser alteradas  
- `gpupdate /force` atualiza imediatamente  
- Disco C: pode ser ocultado e bloqueado  
- CMD pode ser desativado  
- PowerShell também pode ser bloqueado  

---

# Conclusão

As GPOs são fundamentais em ambientes corporativos porque permitem:

- Automação de regras  
- Controle centralizado  
- Segurança  
- Padronização de usuários e computadores  

Esse recurso é amplamente utilizado em empresas para administração eficiente do ambiente Windows.

---

# IIS (Internet Information Services) — Servidor Web no Windows Server

## O que é o IIS?

O IIS (Internet Information Services) é o servidor web oficial da Microsoft para Windows Server.

Ele é utilizado para:

- Hospedar sites
- Publicar aplicações web
- Gerenciar páginas HTML
- Trabalhar com ASP.NET, PHP e outras tecnologias
- Integrar serviços web com Active Directory e DNS

## Analogia

O IIS funciona como um atendente de sites.

Quando alguém acessa um endereço web, o IIS recebe a solicitação e entrega o conteúdo correto ao navegador.

---

# Instalação do IIS

## Abrindo o Gerenciador do Servidor

No Windows Server:

- Abrir:

```txt
Gerenciador do Servidor
```

- Ir em:

```txt
Gerenciar → Adicionar Funções e Recursos
```

---

# Tipo de Instalação

Ao iniciar o assistente:

- Marcar:

```txt
Instalação baseada em função ou recurso
```

Depois:

- Selecionar:

```txt
Selecionar um servidor no pool de servidores
```

Escolher o servidor desejado.

---

# Adicionando o IIS

Na parte:

```txt
Funções do Servidor
```

Localizar:

```txt
Servidor Web (IIS)
```

Marcar a opção.

Quando aparecer:

```txt
Adicionar ferramentas de gerenciamento
```

Selecionar:

```txt
Adicionar Recursos
```

---

# Serviços de Função do IIS

Na etapa:

```txt
Serviços de Função
```

Você pode selecionar apenas os recursos necessários para o ambiente.

## Exemplos

- Servidor Web
- Segurança
- Logs
- ASP.NET
- CGI
- FTP
- Compressão
- Autenticação

## Observação

Em ambientes corporativos normalmente são instalados apenas os recursos necessários para:

- Melhor desempenho
- Maior segurança
- Menor consumo de recursos

---

# Estrutura do Site

Após instalar o IIS, a pasta padrão do site fica em:

```txt
C:\inetpub\wwwroot
```

Tudo que estiver nessa pasta poderá ser acessado pelo navegador.

---

# Arquivo Index

O principal arquivo do site normalmente é:

```txt
index.html
```

Esse arquivo contém o código HTML da página.

---

# HTML — Estrutura Básica

O HTML pode ser editado usando:

- Bloco de Notas
- VS Code (recomendado)
- Notepad++
- Outros editores de texto

## Estrutura básica

```html
<html>

<head>
<title>Meu Site</title>
</head>

<body>

<h1>Hello World</h1>

<p>Meu primeiro site no IIS</p>

</body>

</html>
```

---

# Explicação das Tags HTML

## `<html>`

Define o início do documento HTML.

Sempre precisa ser fechado:

```html
</html>
```

---

## `<head>`

Cabeçalho do site.

Normalmente contém:

- Título
- CSS
- Metadados
- Scripts

---

## `<body>`

Corpo do site.

Tudo que aparece visualmente na página fica dentro do body.

---

# Adicionando Arquivos ao Site

Depois de editar o:

```txt
index.html
```

e escolher imagens do site:

Copie os arquivos para:

```txt
C:\inetpub\wwwroot
```

---

# Testando o Site

Abra o navegador e digite:

```txt
http://IP_DO_SERVIDOR
```

## Exemplo

```txt
http://192.168.0.10
```

Se estiver funcionando:

- A página HTML aparecerá
- As imagens serão carregadas

---

# DNS no Windows Server

## O que é DNS?

DNS (Domain Name System) converte nomes em endereços IP.

## Exemplo

Sem DNS:

```txt
http://192.168.0.10
```

Com DNS:

```txt
http://www.meusite.local
```

---

# Zona de Pesquisa Direta

## Função

Transforma:

```txt
nome → IP
```

## Exemplo

```txt
www.site.local → 192.168.0.10
```

---

# Zona de Pesquisa Inversa

## Função

Transforma:

```txt
IP → nome
```

## Exemplo

```txt
192.168.0.10 → servidor01
```

---

# Criando uma Nova Zona DNS

## Caminho

Abrir:

```txt
Gerenciador do Servidor → Ferramentas → DNS
```

---

# Criar Nova Zona

Na:

```txt
Zona de Pesquisa Direta
```

Botão direito:

```txt
Nova Zona
```

---

# Tipo da Zona

Selecionar:

```txt
Zona Primária
```

Depois:

```txt
Para todos os servidores DNS executados em controladores de domínio neste domínio
```

---

# Nome da Zona

Digite o nome do domínio desejado.

## Exemplo

```txt
meusite.local
```

---

# Aviso Importante

Não utilize nomes reais já existentes na internet.

## Exemplo incorreto

```txt
youtube.com
google.com
facebook.com
```

Isso pode causar conflitos de DNS.

---

# Atualização Dinâmica

Selecionar:

```txt
Permitir apenas atualizações dinâmicas seguras
```

Essa opção aumenta a segurança no Active Directory.

---

# Criando um Host (A)

Após criar a zona:

- Entrar nela
- Botão direito
- Selecionar:

```txt
Novo Host (A ou AAAA)
```

---

# Configuração do Host

## Nome

Digite:

```txt
www
```

O sistema mostrará automaticamente o:

```txt
FQDN (Nome de Domínio Totalmente Qualificado)
```

---

# Endereço IP

Digite o IP do servidor IIS.

## Exemplo

```txt
192.168.0.10
```

Depois:

```txt
Adicionar Host
```

---

# Resultado Final

Agora o DNS irá converter:

```txt
www.meusite.local
```

para:

```txt
192.168.0.10
```

---

# Criando Outro Site no IIS

## Passo 1 — Criar Pasta

Dentro de:

```txt
C:\inetpub
```

Criar uma nova pasta.

## Exemplo

```txt
site2
```

---

# Passo 2 — Abrir o Gerenciador IIS

Abrir:

```txt
Ferramentas → IIS
```

ou

```txt
Gerenciador dos Serviços de Informações da Internet (IIS)
```

---

# Adicionar Novo Site

No painel:

```txt
Sites
```

Botão direito:

```txt
Adicionar Site
```

---

# Configuração do Novo Site

## Nome do Site

Exemplo:

```txt
Site2
```

---

## Caminho Físico

Selecionar a pasta criada anteriormente.

## Exemplo

```txt
C:\inetpub\site2
```

---

## Nome do Host

Definir o domínio do site.

## Exemplo

```txt
www.site2.local
```

---

# Associando Nome e IP

Depois disso:

- Criar novo registro DNS
- Associar o nome ao IP do servidor

Assim o DNS conseguirá localizar o site corretamente.

---

# Tipos de Registros DNS

Além do Host (A), existem outros registros importantes.

## CNAME

Alias para outro nome.

---

## MX

Servidor de e-mail.

---

## AAAA

IPv6.

---

## Delegação

Delega autoridade DNS para outro servidor.

---

# Funcionamento Final

Agora o servidor IIS consegue hospedar múltiplos sites no mesmo servidor.

## Exemplo

```txt
www.site1.local
www.site2.local
```

Tudo funcionando através de:

- IIS
- DNS
- Active Directory

---

# Conceitos Importantes

## IIS

Servidor web da Microsoft.

---

## DNS

Traduz nomes em IPs.

---

## Host (A)

Aponta nome para IP.

---

## HTML

Linguagem usada para criar páginas web.

---

## wwwroot

Pasta padrão dos sites do IIS.

---

# Segurança Básica

Em ambientes reais é recomendado:

- Utilizar HTTPS
- Configurar certificados SSL/TLS
- Atualizar o Windows Server
- Limitar permissões
- Fazer backup dos sites
- Remover serviços desnecessários

---

# Resumo Final

Você configurou:

- IIS
- Site HTML
- DNS
- Zona DNS
- Host (A)
- Múltiplos sites

## Fluxo de funcionamento

```txt
Cliente → DNS → IIS → Site HTML
```

---

# Analogia Final

Você montou:

- O servidor → Windows Server
- O atendente → IIS
- O catálogo de nomes → DNS
- As páginas → HTML
- O endereço → IP/Domínio

Essa é a base do funcionamento de servidores web Windows em ambientes corporativos.