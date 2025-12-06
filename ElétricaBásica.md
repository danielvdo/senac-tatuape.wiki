# FONTES
**Fontes**: os fios (cabos) da fontes atuais são pretos ou algumas cores, mas tem mesma função do que a original

---

### Fios:

**Amarelos** = 12W **OBS**: liga o processador e a placa de video

**Vermelhos** = 5W **OBS**: liga o HD e alimenta a memória 

**Laranja** = 3.3W **OBS**: liga um HD, SSD e memória e placa de video

---

### Sobre a corrente da Fonte!

tomada recebe nome de AC que no português é CA que significa corrente alternada, o volts deles é 100V até 240V

entrada/imput:

100V-240V, do 100 vai até 130 e 200 vai até 240, mas a faixa correta para ambos é 127 e 220

DC tradução CC os volts deles são 3,3V/5V/12v

saida/output:

5.0V - 3.0A

1ºa lei ohm
🔺 faz triangulo faz um T para dividir 3 parte e essas partes vão ser:

**U (V)** Volts = tensão eletrica

**R (Ω)** omega = resistencia

**I (A)** corrente = corrente eletrica

**P (W)** Watts

de cima para baixo (vertical) é dividido e de esquerda para direita (horizontal) é mutiplicado

**OBS**: a corrente nunca será maior que tensão porque se ela for maior OU igual ela pode dar curto circuito

**2OBS**: geralmente não vai ter corrente, então vai ser X

**PSU** = tradução é fonte de computador (fonte de alimentação)

**Real/Full Range** = Fonte full range significa que ela aceita automaticamente diferentes tensões da rede elétrica, normalmente de 100V a 240V (ou até 90V a 264V)

**3OBS**: sempre pega se resistencia maior, se a resistencia for baixa a vida do objeto vai ser menor, mas se a resisitencia for alta então vida do objeto vai ser alta.

---

## Equações

![Segunda Equação de primeira lei de Ohm](https://github.com/user-attachments/assets/7476c1ad-a82a-4df6-880d-4b5efb83a73a)
![Equação de primeira lei de Ohm](https://github.com/user-attachments/assets/32e04158-0d69-4451-b139-6ed8896b5749)

## Projeto
![projeto do arduino](https://github.com/user-attachments/assets/666778c2-09b0-473e-94f1-47ceba9d4cce)

---

# Velocidade de Internet

A velocidade da internet é sempre medida em *Megabits por segundo (Mb/s)*.  
Para converter para *Megabytes por segundo (MB/s)*, basta dividir por 8.

### Exemplo
600 Mbps/s ÷ 8 = 75 MB/s

Portanto:
> *1 MB/s = 8 Mb/s*

---

## Download e Upload

- *Download* e *Upload* equilibrados são essenciais para *jogos online*.  
- Para *transmissões ao vivo (lives), o **upload* deve ser *alto* para evitar travamentos.  

---

## Tipo de Conexão

Prefira *fibra óptica, pois oferece **alta estabilidade e velocidade*.  
Entretanto, o desempenho pode variar conforme a *operadora*.

- *Exemplo (Vivo):* utiliza fibra óptica como principal meio de transmissão (WAN).  
- *Problemas na fibra:* responsabilidade da *operadora*.  
- *Problemas na rede interna (LAN):* responsabilidade do *usuário*.

---

## Velocidades Comuns

- *São Paulo:* velocidades acima de *500 Mb/s* são comuns.  
- *Outras regiões:* *100 Mb/s* já é considerado bom desempenho.

---

# Cabos de Rede (CAT)

“CAT” significa *Categoria*. Cada tipo define velocidade máxima e qualidade de transmissão.

---

## *CAT5e*
- *Tipo:* cabo mais antigo, porém eficiente.  
- *Significado de “e”*: versão aprimorada do CAT5.  
- *Distância máxima:* 100 metros.  
- *Velocidade máxima:* 1000 Mb/s (1 Gb/s).  
- *Preço médio:* R$ 1,00 por metro.  
- *Características:*
  - Fino e maleável.  
  - 4 pares de fios (8 fios no total).  
  - Fácil de passar em conduítes.

---

## *CAT6*
- *Tipo:* mais moderno e rápido.  
- *Distância máxima:* 100 metros.  
- *Velocidade máxima:* até 10.000 Mb/s (10 Gb/s).  
- *Preço médio:* R$ 3,00 por metro.  
- *Características:*
  - Cabo mais grosso, com separador plástico interno.  
  - Mais difícil de passar em tubulação.

> Para cabos acima de 100 metros, é necessário usar um *repetidor de sinal*.

---

# Normas Internacionais

### *Padrão 568A*
- Definição internacional para cores e pinagem dos cabos de rede.

### Estrutura dos cabos
- *CAT5e:* 4 pares (8 fios).  
- *1 bit =* unidade básica de informação (base 2 → 0 e 1).  
- *1 byte = 8 bits* (base 8).

---

# Conectores RJ45

Use o conector *compatível com o tipo de cabo*:
- *CAT5e → RJ45 CAT5e*  
- *CAT6 → RJ45 CAT6*

### Pinos e Funções (da esquerda para a direita)
| Pino | Função | Descrição |
|------|---------|-----------|
| 1 e 2 | TX | Transmissor |
| 3 e 6 | RX | Receptor |
| 4 e 5 | Fone / GND | Telefonia ou aterramento |
| 7 e 8 | GND | Aterramento |

---

## *Resumo*
- 1 MB/s = 8 Mb/s  
- Upload alto é essencial para jogos e lives.  
- Fibra óptica é a melhor opção de conexão.  
- Cabos CAT5e e CAT6 têm funções parecidas, mas o CAT6 é mais rápido e resistente.  
- Use conectores RJ45 corretos para evitar perda de sinal.

---

# Normas de Cabeamento de Rede – T568A, T568B e Crossover

As normas *T568A* e *T568B* definem a *ordem dos fios* dentro de um conector *RJ45, garantindo **padrão e compatibilidade* na montagem de cabos de rede Ethernet.

---

## O que são as normas T568A e T568B?

Essas normas padronizam a *disposição dos pares de fios* (de cores diferentes) em cabos de rede *CAT5e, **CAT6* e superiores.

## Norma T568A
- É a mais comum em *instalações residenciais*.
- Utilizada por padrão em *cabos CAT5e*.

## Norma T568B
- É a mais usada em *instalações comerciais e profissionais*.
- É *obrigatória* para cabos *CAT6* e superiores.

---

## Importante

- *Mantenha o mesmo padrão em todo o projeto.*  
  Se o projeto começou com a *norma T568A, continue **tudo em T568A*.  
  Se começou com *T568B, mantenha **tudo em T568B*.  
- *Nunca misture as duas normas* no mesmo sistema, pois isso pode causar falhas na comunicação de rede.

---

## Norma Crossover

A *Norma Crossover* é usada para *conectar dois dispositivos do mesmo tipo diretamente*, sem a necessidade de um switch ou roteador (por exemplo, PC ↔ PC ou switch ↔ switch).

Ela serve como *ferramenta de teste ou ligação direta* entre equipamentos.

## Configuração do Cabo Crossover

- *Em uma ponta:* Norma *T568A*  
- *Na outra ponta:* Norma *T568B*

Isso faz com que os pares de *transmissão (TX)* e *recepção (RX)* se cruzem, permitindo a comunicação direta.

---

## Pinagem

| Função | Pinos | Norma 568A | Norma 568B |
|:--------|:------|:------------|:------------|
| *Transmissão (TX)* | 1, 2 | Branco/Verde – Verde | Branco/Laranja – Laranja |
| *Recepção (RX)* | 3, 6 | Branco/Laranja – Laranja | Branco/Verde – Verde |

No *cabo crossover, os fios de **TX e RX* são invertidos entre as pontas, possibilitando a troca direta de dados entre dois dispositivos sem intermediários.

---

## Dica Final

- Use *T568B* em cabos *CAT6* e projetos novos.  
- Mantenha *um único padrão* em todo o cabeamento.  
- Utilize o *crossover* apenas para *testes ou conexões diretas* entre equipamentos.

---
# Cabo Rollover (Console)

O *cabo Rollover* é um tipo especial de cabo de rede usado, principalmente, para *conexões de console* em roteadores, switches e outros equipamentos de rede.  
Ele é diferente do cabo padrão, pois suas conexões são *invertidas (em espelho)*.

---

## Estrutura do Cabo

- *Norma:* Utiliza a *mesma norma 568B* em ambos os lados.  
- *Diferença:* Em um dos conectores, os fios seguem a *ordem espelhada* da norma 568B.

Ou seja, os pinos são invertidos de ponta a ponta — o *pino 1* de um lado se conecta ao *pino 8* do outro, e assim por diante.

---

## Conectores

O cabo pode utilizar:

- *RJ45 Passante:*  
  Facilita a montagem do conector, permitindo verificar a posição dos fios antes de crimpá-los.

- *M8V, Jack ou Keystone:*  
  Usados em painéis de rede ou tomadas modulares, garantindo melhor acabamento e organização.

---

## Dica Técnica

- O *Rollover* é *diferente do Crossover*:  
  - Rollover → fios completamente invertidos (espelhados).  
  - Crossover → apenas alguns fios trocam de posição (1↔3 e 2↔6).  
- É muito utilizado para *configurações diretas* de equipamentos de rede via *porta console*.

---

# Resumo

| Tipo de Cabo | Norma | Conexão | Uso Comum |
|:--------------|:--------|:------------|:-------------|
| Rollover | 568B (espelhado) | Invertido (1↔8, 2↔7...) | Console de switches e roteadores |
| Crossover | 568A ↔ 568B | Parcialmente cruzado | Conexão direta entre PCs ou roteadores |
| Direto (Padrão) | 568B ↔ 568B | Igual nas duas pontas | Conexão PC → Switch/Router |
