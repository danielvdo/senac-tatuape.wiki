# Observações

1- sempre cria mídia nos sistemas operacionais e coloca no pendrive

2- após sempre instalar os sistemas operacionais, sempre atualiza, baixe os drivers e deixe otimizado

3- você sempre atualiza primeiro o sistema operacional e depois abaixe os drivers

# linux mint

site: https://linuxmint.com/download.php

1- você coloca o pendrive do linux mint 

2- depois reinicia e coloca para inicia no pendrive

3- iniciar o linux e lá instalar linux mint para HD/SSD

4- apagar o sistema operacional no HD/SSD e deixa apenas o sistema linux mint

5- depois tira o pendrive e o linux mint vai está pronto para utilizar

# Windows 11

site: https://www.microsoft.com/pt-br/software-download/windows11

1- coloca o pendrive do windows 11

2- depois começa a instalação você vai aceitando até chega nas escolhas das versões do windows 11

3- depois só aceita os termos de licença, mas caso se não tiver requisitos para windows 11, volta para opções de versões do windows 11 ou fica nas versões do windows 11 e fazer umas etapas

## Etapas para instala o windows 11 sem requisitos
faz o comando **shift+F10** 

após fazer esse comando você vai abrir o CMD (comandos), digita **regedit** e executa no registro do windows busca o **HKey_Local_machine --> SYSTEM --> SETUP** e clica botão direito do mouse no SETUP e cria uma chave de nome: LabConfig

após criar você vai no lado direito onde está os arquivos e vai cria uns valor **DWORD (32bits)** são:

**ByPassTPMCheck**

**ByPassSecureBootCheck**

**ByPassRAMCheck**

**ByPassStorageCheck**

**ByPassCPUCheck**

ao criar todos eles clique botão direito em todos e modifica eles para o valor 1

4- limpa os HD/SSD e instala o windows 11 

5- após instala o windows 11 e tirar o pendrive, vai até no wifi onde ele pede para instalar os drivers e faz o **shift+F10** e coloca oobe\bypassnro e depois vai normalmente, mas quando chega parte do wifi de novo, coloca que não tem internet e pronto o seu windows 11

### otimização do windows 11/10

1- ir em **edita plano energia** e depois ir em **alterar configurações de energia avançado** e deixa deixa **alto desempenho** e deixa o **disco rígido 0**, após fazer isso você vai em **escolher a função dos botões de energia**

2- no **gerenciador de tarefas**, vai em inicializar, **desabilite todos** e deixa apenas o **windows defender**

3- vai em personalização nas configurações e depois em **cores**, deixa **efeitos transparência** em desativado

4- vai em configurações --> sobre e vai em **configurações avançadas do sistema** em remoto deixa assistência remota desativado a caixa, depois vá em proteção do sistema e em **configurar** deixa restaura configurações em desativado, após isso vai em avançados --> desempenho desativa tudo até em **Habilita o Peek** são 8 primeiros depois vai em **avançado** --> **memoria virtual** clica em alterar e desativa em **gerenciar automaticamente o tamanho do arquivo** depois em **tamanho personalizado** no tamanho inicial e no máximo coloca mesma quantidade, exemplo: se for 8000mb no inicial, no máximo vai ser 8000 também

**OBS: na memoria virtual só faz isso se tiver 8gb ou menos, se tu tiver 16gb não precisa fazer isso**

