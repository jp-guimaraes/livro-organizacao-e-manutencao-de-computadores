# Capítulo 7 — Instalação e Manutenção de Sistemas Operacionais

Neste capítulo você vai estudar o processo completo de instalação de um sistema operacional — da preparação da mídia ao particionamento, ao backup e à instalação em dual boot —, o uso de um Live CD/USB como ferramenta de diagnóstico, a instalação de drivers, a atualização contínua do sistema operacional e do firmware da placa-mãe, e dois problemas recorrentes de manutenção corretiva de software: malware e a decisão de reinstalar o sistema operacional.

---

## 7.1 Preparação da mídia de instalação

Para instalar um sistema operacional, é necessário preparar previamente uma mídia de instalação — tipicamente um pendrive — contendo o instalador em um formato reconhecível pelo firmware do computador de destino. O procedimento envolve duas etapas conceitualmente distintas: baixar a imagem do sistema operacional (arquivo `.iso`) e, em seguida, gravar essa imagem no pendrive de forma que ele se torne inicializável — o que exige, ele próprio, criar uma tabela de partições e um sistema de arquivo válidos na mídia. Qualquer pendrive serve, desde que tenha capacidade suficiente para a imagem: a partir de 8 GB cabe a grande maioria dos sistemas operacionais atuais.

**Procedimento de segurança.** A imagem de instalação (ISO) deve ser obtida diretamente do fabricante — no caso do Windows, do site oficial da Microsoft. Imagens obtidas de fontes intermediárias não confiáveis podem vir acompanhadas de software malicioso embutido no próprio instalador.

<figure id="fig-instalacao-pre-requisitos" markdown="1">
![Diagrama em duas colunas sob o título &#x27;Pré-requisitos para instalar o sistema operacional&#x27;. Coluna 1, em azul: &#x27;Definir partição / disco alvo&#x27; com seta para &#x27;Formatação / Instalação&#x27;, ambos agrupados por uma chave com o rótulo &#x27;Instalador do S.O.&#x27;; da formatação sai uma seta dupla vermelha para &#x27;Perda de dados!!&#x27;; à esquerda, uma caixa verde &#x27;Fez o backup?&#x27; aponta para a formatação com o rótulo &#x27;antes&#x27;. Coluna 2, em roxo: &#x27;Origem dos dados: instalador?&#x27; com seta para &#x27;Pendrive de instalação&#x27;, que leva à caixa âmbar &#x27;Como eu crio um pendrive desses?&#x27;; desta sai uma seta para o grupo tracejado &#x27;Ferramenta&#x27;, com &#x27;Do fabricante do S.O. (ex.: Microsoft)&#x27;, &#x27;Rufus&#x27; e &#x27;Argos&#x27;; uma chave em Rufus e Argos aponta para &#x27;UEFI + GPT&#x27; (teal) e &#x27;BIOS + MBR&#x27; (marrom). Legenda de cores: etapa, fonte da instalação, ação do técnico, risco, proteção, moderno, legado.](imagens/instalacao-pre-requisitos.png)
<figcaption markdown="span"><strong>Figura 7.1</strong> — Os dois pré-requisitos da instalação: definir a partição/disco alvo (com backup, porque a formatação apaga os dados) e ter a origem dos dados — uma mídia de instalação criada por uma ferramenta.</figcaption>
</figure>

A [Figura 7.1](#fig-instalacao-pre-requisitos) resume o que precisa estar resolvido antes de começar: de um lado, **onde** o sistema será gravado — a partição ou disco alvo, cuja formatação apaga os dados e por isso exige backup prévio (Seção 7.2.1); de outro, **de onde** vêm os dados — o pendrive de instalação, que por sua vez exige uma ferramenta capaz de gravá-lo no esquema certo para o firmware de destino (Seções 7.1.1 e 7.1.2).

### 7.1.1 BIOS/MBR e UEFI/GPT

Como o UEFI é retrocompatível com o BIOS (Capítulo 6, §6.5.2), um pendrive gravado em **MBR** funciona em computadores com firmware BIOS e, na maioria dos computadores UEFI, por meio do **modo de compatibilidade** (CSM, ou *Legacy*), em que o firmware UEFI se comporta como um BIOS; um pendrive gravado em **GPT** funciona apenas em computadores com UEFI. Por essa razão, ao preparar uma única mídia de instalação para um parque de máquinas heterogêneo — com computadores antigos e recentes —, gravar em MBR costuma ser a opção mais segura. A exceção são as máquinas UEFI sem CSM ou com *Secure Boot* obrigatório, que exigem GPT.

| Esquema gravado | Funciona em BIOS | Funciona em UEFI |
|---|---|---|
| MBR | Sim | Sim, com CSM ativo |
| GPT | Não | Sim |

**Procedimento de identificação.** Ao inicializar o computador e entrar no *setup* (menu de configuração do firmware, acessado durante o POST): se o menu responde ao mouse, o firmware é UEFI. A recíproca não vale: há firmwares UEFI com menu só em modo texto, navegável apenas pelo teclado. O teste definitivo é pelo sistema operacional já instalado: no Windows, o utilitário `msinfo32` informa "Modo da BIOS: UEFI" ou "Herdado"; no Linux, a pasta `/sys/firmware/efi` existe quando o boot foi feito por UEFI.

**Aplicação prática.** Se um dado computador não reconhece o pendrive de instalação, ou apresenta uma mensagem de erro mencionando GPT e EFI (ou MBR), a causa mais provável é uma incompatibilidade entre o esquema de partição gravado na mídia e o tipo de firmware daquele computador.

### 7.1.2 Ferramentas de criação de mídia

| Ferramenta | Uso recomendado |
|---|---|
| Assistente de instalação da Microsoft (*Media Creation Tool*) | Gera diretamente um pendrive UEFI/GPT (acerta para a maioria dos computadores novos) ou permite apenas baixar o arquivo ISO para uso posterior com outra ferramenta |
| **Rufus** | Ferramenta leve (poucos megabytes), gratuita e de código aberto `[1]`, que permite escolher explicitamente o tipo de sistema-alvo (BIOS/MBR ou UEFI/GPT); recomendada para gravar uma única imagem por vez com controle preciso do padrão de destino |
| **Argos** | Ferramenta livre e multiplataforma (Linux e macOS), no espírito do Rufus: grava pendrives de Windows e de Linux com escolha explícita entre BIOS/MBR e UEFI/GPT, dispensando um computador com Windows para preparar mídia para máquinas legadas `[8]` |
| **YUMI** | Permite reunir múltiplos instaladores (por exemplo, várias distribuições Linux e versões do Windows) em um único pendrive, funcionando como um "GRUB de instaladores"; menos direta de configurar que o Rufus |
| **Ventoy** | Alternativa multi-imagem semelhante ao YUMI |

*Especificações e comportamento de cada ferramenta conforme suas páginas oficiais `[5]`.*

O Assistente de instalação da Microsoft, quando usado no modo "unidade flash USB", automaticamente grava a mídia como UEFI/GPT — o que funciona para a grande maioria dos computadores novos, mas falha em máquinas antigas com BIOS/MBR. Para instalar em uma máquina legada, é necessário baixar apenas o arquivo ISO e utilizar o Rufus, selecionando manualmente o esquema de partição BIOS/MBR compatível com aquele hardware.

Ao gravar uma imagem do Windows, o Rufus seleciona o sistema de arquivo **NTFS** para o pendrive. O motivo é o tamanho: o principal arquivo do instalador (`install.wim`) ultrapassa 4 GB, limite de tamanho de arquivo do FAT32. Como o firmware UEFI só reconhece FAT32 nativamente, o Rufus acrescenta um pequeno carregador (UEFI:NTFS) para que o pendrive também inicialize em modo UEFI. Para o Windows 11, o Rufus oferece ainda remover exigências de hardware do instalador (TPM, *Secure Boot*), útil em máquinas mais antigas.


!!! warning "Figura pendente"
    captura de tela do Rufus com os campos de esquema de partição (MBR/GPT) e sistema de destino (BIOS/UEFI) destacados


---

## 7.2 Instalação do sistema operacional

O processo de instalação de um sistema operacional pode ser descrito, de forma resumida, em três etapas:

1. Interromper o fluxo normal de boot (Capítulo 6, §6.6.3) e direcioná-lo para a mídia de instalação (Seção 7.1), por meio do boot menu ou de uma alteração no Setup.
2. Executar o instalador: aceitar os termos de uso, escolher a partição de destino e, se necessário, formatá-la (Capítulo 6, §6.3) para realizar uma **instalação limpa** — isto é, uma instalação que parte do zero, sem preservar dados anteriores daquela partição.
3. Aguardar a conclusão da cópia dos arquivos do sistema operacional para a partição de destino e a reinicialização automática da máquina, que volta a carregar normalmente a partir do disco — sem necessidade de nova intervenção no teclado.

<figure id="fig-instalacao-desvio-de-fluxo" markdown="1">
![Fluxograma horizontal. A caixa azul &#x27;POST&#x27; tem três saídas: para baixo, em cinza, &#x27;sem desvio&#x27; leva a &#x27;Carrega o S.O. do disco alvo&#x27;; para cima, tracejada em cinza, a &#x27;alternativa&#x27; leva ao &#x27;Setup — USB como prioridade&#x27;, que desce até o Boot Menu; para a direita, uma seta âmbar &#x27;tecla do boot menu — desvio de fluxo&#x27; leva à caixa azul &#x27;Boot Menu (seletor de boot)&#x27;. Do Boot Menu, uma seta roxa &#x27;USB&#x27; leva à caixa roxa &#x27;Instalador do S.O. (no pendrive)&#x27;, e dela à caixa âmbar &#x27;Para iniciar, aperte qualquer tecla (instalador do Windows)&#x27;. Desta saem dois ramos: &#x27;apertou: desvio de fluxo&#x27; em verde, para &#x27;Instalação completa&#x27;, e &#x27;não apertou&#x27; em cinza, para &#x27;S.O. do disco (se houver)&#x27;. Legenda de cores: firmware, fonte da instalação, ação do técnico, objetivo, fluxo normal/alternativo. Nota: a tecla do boot menu varia por fabricante (F8, F9, F11, F12, Esc...).](imagens/instalacao-desvio-de-fluxo.png)
<figcaption markdown="span"><strong>Figura 7.2</strong> — Desvio de fluxo para iniciar o instalador: a tecla do boot menu, pressionada durante o POST, abre o seletor de boot; o pendrive só assume se uma tecla for pressionada na mensagem "Para iniciar, aperte qualquer tecla".</figcaption>
</figure>

A [Figura 7.2](#fig-instalacao-desvio-de-fluxo) mostra os dois desvios que levam ao instalador. O primeiro é a tecla do boot menu durante o POST — que varia por fabricante (F8, F9, F11, F12, Esc…) —, que troca o disco pelo pendrive como dispositivo de partida; alternativamente, o mesmo efeito se obtém colocando o USB como primeira prioridade no Setup. O segundo, típico do instalador do Windows, é a tecla pressionada na mensagem "aperte qualquer tecla". Sem o primeiro desvio, o computador carrega o sistema já existente no disco; sem o segundo, segue para o disco mesmo com o pendrive selecionado.

Um ponto de atenção recorrente é que, ao chegar pela primeira vez à tela do instalador, costuma ser necessário pressionar qualquer tecla para confirmar a inicialização a partir da mídia externa; esse gesto não deve ser repetido após a primeira reinicialização automática do processo de instalação, sob pena de reiniciar a instalação do zero (Seção 7.2.2).

**Aplicação prática — excluir ou formatar.** No instalador do Windows, a opção **Personalizada** é a que permite escolher a partição de destino; a opção **Atualização**, que preserva arquivos e aplicativos, só funciona quando iniciada de dentro do próprio Windows. Na tela de partições, **formatar** apaga os dados de uma partição mas a mantém; **excluir** remove a partição e deixa o espaço como *não alocado*. Excluir todas as partições de um disco com instalações anteriores e criar uma nova no espaço não alocado deixa o próprio instalador criar, corretamente, as partições auxiliares de que o Windows precisa — como a *Partição Reservada pelo Sistema*, em instalações BIOS/MBR. Instalar sem formatar a partição antiga, por outro lado, move o sistema anterior para uma pasta `Windows.old`, o que não elimina erros nem malware.

**Partição de sistema e partição de inicialização.** A Partição Reservada pelo Sistema só é criada quando o instalador recebe **espaço não alocado**. Num disco MBR vazio, ele cria três partições: a **Reservada pelo Sistema**, pequena (50 MB no Windows 10 20H2; o tamanho varia entre versões), marcada como **Sistema** e **Ativa**, com o gerenciador de inicialização do Windows e o BCD; a partição do Windows (C:), marcada como **Inicialização**; e, no fim do disco, uma **Partição de Recuperação** (cerca de 500 MB), com o ambiente de recuperação do Windows. Quando, ao contrário, o instalador recebe uma partição **que já existe** — o caso típico do dual boot (§7.5) —, ele não cria partição nova: grava os arquivos de inicialização no próprio C:, que aparece no Gerenciamento de Disco como **Sistema, Inicialização e Ativo** ao mesmo tempo. *Sistema* é a partição de onde o computador começa a carregar o Windows; *Inicialização* é a partição onde o Windows está instalado. Separá-las permite, por exemplo, criptografar o C: com o BitLocker: o computador começa pela partição reservada, que não é criptografada `[9]`.

**Edições do Windows.** O instalador oferece edições diferentes (Home, Pro e outras). Todas têm o mesmo núcleo; o que muda são recursos voltados a empresas e usuários avançados `[9]`:

| Recurso | Home | Pro |
|---|---|---|
| BitLocker (criptografia de unidades, com gerenciamento completo) | Não; só a *criptografia de dispositivo*, automática | Sim |
| Hyper-V (máquinas virtuais) | Não | Sim |
| Área de Trabalho Remota como computador acessado | Não | Sim |
| RAM máxima (64 bits) | 128 GB | 2 TB |

Trocar de edição não exige reinstalar: o Home passa a Pro com a inserção de uma chave do Pro.

Também é preciso observar que, uma vez que o sistema operacional em execução está instalado em determinada partição, essa mesma partição não pode ser formatada enquanto está em uso — de forma análoga a tentar remover o alicerce sobre o qual se está de pé. Formatar a partição ativa do sistema em execução interrompe o próprio funcionamento do computador. É por isso que a instalação precisa partir de outro dispositivo, como o pendrive com o instalador: o sistema em execução consegue se **atualizar**, mas não apagar nem reparticionar o disco de que depende para funcionar.

### 7.2.1 Backup antes de reinstalar

Como a formatação é uma etapa típica da instalação limpa, qualquer dado do usuário presente na partição de destino é perdido no processo, salvo se houver uma cópia prévia. Essa cópia de segurança é chamada de **backup**.

Antes de reinstalar um sistema operacional em uma máquina com dados relevantes do usuário, o procedimento recomendado é:

1. Criar (ou reaproveitar) uma partição separada, que não será formatada durante a instalação.
2. Copiar para essa partição os dados que precisam ser preservados.
3. Realizar a instalação limpa apenas na partição de destino do sistema operacional, deixando intacta a partição de backup.

<figure id="fig-backup-particao-dados" markdown="1">
![Três etapas. 1: &#x27;Disco com o S.O. instalado&#x27;: faixa estreita azul &#x27;aux.&#x27; (chave: &#x27;partição auxiliar — arranque do S.O.&#x27;) e a partição &#x27;Sistema operacional&#x27;, com &#x27;dados do usuário (ex.: Área de Trabalho)&#x27; em verde. 2: &#x27;Encolher C: e criar D: (dados)&#x27;: faixa &#x27;aux.&#x27;, partição azul &#x27;C: S.O.&#x27; com &#x27;dados&#x27; e partição verde &#x27;D: Dados&#x27; com &#x27;cópia&#x27;; uma seta âmbar passa por baixo das partições, de &#x27;dados&#x27; até &#x27;cópia&#x27;, rotulada &#x27;copiar&#x27;; ao lado de D:, &#x27;zona segura (backup)&#x27;. 3: caixa âmbar &#x27;Reinstalar o S.O. na partição alvo (C:)&#x27;, com seta vermelha para C:, e dois desfechos: &#x27;Dados no C:? Perdidos (formatado)&#x27; em vermelho e &#x27;Cópia no D:? Preservada&#x27; em verde. Legenda: sistema e partições, ação do técnico, dados preservados/backup, perda de dados.](imagens/backup-particao-dados.png)
<figcaption markdown="span"><strong>Figura 7.3</strong> — Reinstalação preservando dados: criar uma partição de dados (zona segura), copiar os dados do usuário para ela e reinstalar o sistema só na partição alvo.</figcaption>
</figure>

A [Figura 7.3](#fig-backup-particao-dados) mostra o procedimento. Na tela de partições, o instalador **não mostra os nomes C: e D:**, atribuídos pelo sistema operacional: identifica cada partição pelo número e pelo **tamanho**. Por isso, convém criar a partição de dados com um tamanho bem diferente e fácil de reconhecer (por exemplo, 10 GB para 5 GB de dados, um tamanho em que nem o sistema caberia), nunca do mesmo tamanho da partição do sistema.

Quando o sistema operacional está danificado mas o disco funciona, há outras duas formas de salvar os dados antes da reinstalação: **retirar o disco** e conectá-lo a outro computador funcional, copiando os dados para ele; ou **inicializar a máquina por um Live USB** (Seção 7.3) e, a partir dele, copiar os dados para a nuvem ou para um dispositivo removível. O procedimento de partição separada descrito acima é a abordagem mais avançada das três, pois recupera a máquina sem que os dados saiam dela.

**Aplicação prática — reparo de software.** Quando o hardware de uma máquina está íntegro e o problema diagnosticado está no sistema operacional (arquivos corrompidos, desempenho degradado, incompatibilidades), a instalação limpa — precedida de backup dos dados necessários — é um dos procedimentos de reparo mais comuns em manutenção de computadores, por "reiniciar o ciclo de vida" do software.

Um cuidado adicional é necessário quando a causa do problema é um software malicioso (**malware**): se o backup incluir arquivos infectados, o malware é copiado junto com os dados legítimos e pode se propagar para o próximo computador em que esse backup for restaurado. Por isso, um procedimento de backup responsável inclui a verificação e remoção de arquivos contaminados antes da restauração.

### 7.2.2 O loop de instalação infinito

Um problema comum na primeira experiência com instalação de sistemas operacionais ocorre quando o dispositivo USB de instalação permanece como primeira opção na ordem de boot (Capítulo 6, §6.6.3). Nesse cenário, ao final da instalação, o computador reinicia, identifica novamente o pendrive como primeira opção de boot, e reinicia o processo de instalação do zero — repetindo esse ciclo indefinidamente, sem nunca chegar a carregar o sistema recém-instalado a partir do disco interno.

O mesmo ciclo ocorre se, na reinicialização, o técnico desviar o fluxo de novo para o pendrive — escolhendo-o outra vez no boot menu ou pressionando uma tecla na mensagem do instalador (às vezes por ainda estar apertando a tecla do boot menu). A correção consiste em não pressionar nada após a primeira reinicialização; se o ciclo já se instalou, remover a mídia USB com o computador desligado ou reconfigurar a ordem de boot no Setup para priorizar o disco interno (HD ou SSD) sobre a mídia externa. Diferentemente de instaladores Linux como o do Ubuntu, que ao final pedem explicitamente para remover a mídia e pressionar Enter, o instalador do Windows não dá esse aviso.

<figure id="fig-instalacao-ordem-de-boot-loop" markdown="1">
![Diagrama em duas linhas. &#x27;Fluxo padrão&#x27;: POST (azul) → Disco com S.O. (cinza) → S.O. (verde). &#x27;Desvio de fluxo após o POST&#x27;: POST → seta âmbar &#x27;tecla do boot menu&#x27; → USB (instalador, roxo) → caixa âmbar &#x27;Aperte qualquer tecla p/ iniciar o instalador (instalador do Windows)&#x27; → Instalador do S.O. (roxo) → Reinicia (azul) → Fluxo normal, termina a instalação (verde). Abaixo, caixa cinza &#x27;Ordem de boot (configuração do Setup)&#x27; com &#x27;1. HD&#x27; e &#x27;2. USB&#x27;; uma seta vermelha sai de &#x27;2. USB&#x27; e aponta para uma marca acima de &#x27;1. HD&#x27;, rotulada &#x27;USB passa para cá&#x27;. Ao lado, em vermelho: &#x27;USB à frente do HD + tecla apertada de novo na reinicialização ⇒ o instalador reabre: loop&#x27;. Legenda: firmware, instalador, ação do técnico, objetivo, fluxo padrão, armadilha.](imagens/instalacao-ordem-de-boot-loop.png)
<figcaption markdown="span"><strong>Figura 7.4</strong> — O fluxo padrão de inicialização, o desvio de fluxo para instalar e a ordem de boot do Setup que, com o USB à frente do disco, provoca o loop de instalação.</figcaption>
</figure>

A [Figura 7.4](#fig-instalacao-ordem-de-boot-loop) resume a causa. Reconhece-se o loop quando a instalação chega ao fim e o instalador reaparece: basta fechá-lo para o computador seguir para o disco e concluir a instalação. Ao remover o pendrive, convém conferir antes se o sistema ainda precisa dele após a reinicialização. Concluída a instalação, o técnico deve deixar o disco interno à frente do USB na ordem de boot, porque o USB como prioridade é uma falha de segurança (Capítulo 6, §6.6.4).


!!! warning "Figura pendente"
    tela típica de instalador solicitando "pressione qualquer tecla para iniciar a partir do CD ou DVD"


---

## 7.3 Live CD/USB como ferramenta de diagnóstico

Uma distribuição Linux como o Ubuntu, ao ser inicializada a partir de um pendrive, oferece tipicamente duas opções: **instalar** o sistema no disco, ou **experimentar/testar** (*Live CD* ou *Live USB*) o sistema operacional sem instalá-lo.

No modo Live CD/USB, o sistema operacional completo é executado diretamente a partir da memória RAM, carregado da mídia externa, sem necessidade de gravar nada no disco interno da máquina — nem sequer é necessário que a máquina possua um disco de armazenamento funcional. Nesse modo, o usuário tem privilégios de administrador daquela sessão, o que abre uma série de possibilidades diagnósticas.

A [Figura 7.5](#fig-live-usb-testar-ou-instalar) resume o caminho até essa escolha: com os pré-requisitos da instalação prontos (§7.1 e §7.2), o desvio de fluxo leva ao boot pela mídia, e o técnico decide entre testar o sistema sem instalar nada ou instalá-lo na partição alvo.

<figure id="fig-live-usb-testar-ou-instalar" markdown="1">
![Fluxograma. À esquerda, sob o título &#x27;Pré-requisitos da instalação&#x27;, duas setas: uma para &#x27;Partição / disco alvo&#x27; (azul), que aponta para &#x27;Backup&#x27; (verde); outra para &#x27;Mídia de instalação&#x27; (roxo), que aponta para &#x27;ISO (imagem)&#x27;. Da ISO, uma seta desce para &#x27;Mídia de instalação — CD | USB&#x27; e daí para &#x27;Live CD/USB&#x27; (azul), que aponta para um losango âmbar &#x27;Testar ou instalar?&#x27;. À direita, no alto, &#x27;Desvio de fluxo (tecla do boot menu: F8, F9, F11, F12, Esc… — varia)&#x27; (âmbar) aponta para &#x27;Boot no pendrive (flash drive)&#x27; (azul), que chega ao losango por uma seta tracejada. Do losango saem dois ramos: &#x27;testar&#x27; leva a &#x27;Carrego um S.O. sem instalar nada&#x27; (verde); &#x27;instalar&#x27; leva a &#x27;Instalo o S.O. na partição / disco alvo&#x27; (azul). Legenda: azul = etapa; roxo = mídia/imagem; âmbar = ação do técnico; verde = proteção/objetivo.](imagens/live-usb-testar-ou-instalar.png)
<figcaption markdown="span"><strong>Figura 7.5</strong> — Pré-requisitos da instalação e a decisão do Live CD/USB: testar o sistema sem instalar nada ou instalá-lo na partição alvo.</figcaption>
</figure>

**Aplicação prática — diagnóstico hardware versus software.** Se o som não funciona no Windows instalado em determinada máquina, inicializar um Live USB e testar o som nele permite isolar a causa: se o som funcionar no Live USB, o problema está no software (driver ou configuração do Windows); se não funcionar em nenhum dos dois ambientes, a causa mais provável é hardware. O mesmo raciocínio se aplica a problemas de conectividade de rede ou de qualquer outro subsistema.

**Outras aplicações em manutenção.** Com um sistema completo no controle da máquina, o técnico também pode fazer testes de estresse da memória RAM e do processador sem tocar no sistema instalado; copiar os arquivos de um usuário que não consegue mais entrar no Windows, abrindo a partição dele pelo gerenciador de arquivos do Live e transferindo os dados para outra mídia ou pela rede; e apagar um arquivo malicioso que se regrava sempre que é removido no Windows, já que a rotina que o recria foi feita para o Windows e não é carregada no Linux.

Por oferecer privilégios administrativos completos sobre uma máquina sem exigir senha, o Live CD/USB é também a ferramenta central por trás do risco de segurança descrito no Capítulo 6, §6.6.4: qualquer pessoa com acesso físico e um pendrive de instalação preparado pode acessar dados de um disco sem autenticação.


!!! warning "Figura pendente"
    tela de boas-vindas de um instalador Linux com as opções "Experimentar" (Try) e "Instalar" (Install)


---

## 7.4 Instalação do Linux: ponto de montagem raiz e partição swap

A instalação de uma distribuição Linux introduz um nível adicional de complexidade em relação à instalação do Windows, decorrente de sua organização de diretórios e do uso de uma partição de memória virtual.

O Linux não é distribuído como um produto único, mas em **distribuições** ("distros"): conjuntos de software empacotados numa configuração própria por quem os mantém. Todas partem do **kernel** Linux — o núcleo, que controla o hardware —, mas cada uma escolhe a versão e os ajustes desse kernel, a **parte gráfica** (ambientes como KDE e GNOME), o sistema de **gerenciamento de pacotes** (como novos programas são instalados) e os aplicativos que acompanham o sistema; por isso, o mesmo computador pode parecer bem diferente de uma distribuição para outra ([Figura 7.6](#fig-linux-distribuicao-camadas)). Por serem, em geral, software livre, qualquer pessoa pode modificar uma distribuição ou montar a sua. O Ubuntu, mantido pela empresa Canonical e pensado para ser amigável ao usuário, publica versões em abril e outubro, numeradas por ano e mês (24.04, 24.10…); a cada dois anos, a versão de abril é uma **LTS** (*Long Term Support*), com cinco anos de suporte padrão — a escolha usual para computadores de uso real.

<figure id="fig-linux-distribuicao-camadas" markdown="1">
![Diagrama de camadas. Embaixo, uma caixa larga cinza &#x27;Hardware&#x27;. Acima, uma caixa azul grande &#x27;S.O. — distribuição Linux (ex.: Ubuntu, Debian, Fedora)&#x27;, ligada ao hardware por uma seta dupla rotulada &#x27;controla o hardware&#x27;. Dentro do S.O., embaixo, uma caixa tracejada &#x27;Kernel — núcleo Linux&#x27;; acima dela, lado a lado, duas caixas tracejadas: &#x27;Parte gráfica — KDE, GNOME, …&#x27; e &#x27;Pacotes — ex.: GParted&#x27;, ambas ligadas ao kernel. Acima do S.O., fora dele, duas caixas cinza tracejadas: &#x27;Usuário&#x27;, ligada ao S.O. por uma seta dupla rotulada &#x27;interface visual&#x27;, e &#x27;Apps&#x27;, ligada por uma seta dupla rotulada &#x27;usam o S.O.&#x27;. À direita, uma chave cobre de Usuário/Apps até o Kernel com o texto &#x27;muda conforme a distribuição&#x27;. Legenda: azul = sistema operacional; cinza = contexto; tracejado = muda com a distro.](imagens/linux-distribuicao-camadas.png)
<figcaption markdown="span"><strong>Figura 7.6</strong> — Camadas de um sistema Linux: o kernel controla o hardware; a parte gráfica e os pacotes ficam acima dele, e cada distribuição faz suas escolhas em todas essas camadas.</figcaption>
</figure>

No Linux, ao contrário do Windows — que atribui letras (C:\, D:\...) a cada unidade —, toda a estrutura de arquivos parte de uma única **raiz**, representada pela barra (`/`). Diretórios de sistema relevantes incluem `/dev` (arquivos que representam dispositivos conectados, como discos e pendrives), `/home` (pastas pessoais dos usuários) e `/tmp` e `/var` (arquivos temporários e variáveis do sistema), entre outros.

Discos conectados via SATA são identificados com o prefixo `sd` seguido de uma letra por disco (`sda` para o primeiro disco, `sdb` para o segundo, e assim por diante) e um número por partição dentro desse disco (`sda1`, `sda2`...). Em discos com tabela **MBR**, os números de 1 a 4 são reservados às partições primárias (incluindo a estendida), e as partições **lógicas** são numeradas a partir de 5 — por isso é comum ver um disco com `sda1` e `sda5`, sem `sda2` a `sda4` visíveis. Em discos GPT não há partição lógica.

Durante a instalação, é necessário indicar em qual partição o sistema deseja **montar** (*mount*) a raiz `/` — isto é, associar aquela partição ao ponto de entrada de toda a estrutura de diretórios do sistema. É essa exigência — decidir "onde vai a barra" — que costuma ser o ponto de maior dificuldade para quem instala Linux pela primeira vez.

Além da partição raiz, recomenda-se criar uma segunda partição, chamada **swap** (área de troca): um espaço reservado em disco para funcionar como extensão da memória RAM, retomando o conceito de memória virtual e a hierarquia de memória apresentados no Capítulo 5. O dimensionamento da partição swap é função da quantidade de RAM instalada na máquina — não um valor fixo independente dela `[2]`; para uma máquina com 8–16 GB de RAM, uma faixa comum de referência é reservar entre 8 GB e 10 GB para a partição swap, destinando o restante do espaço disponível à partição raiz. Em computadores antigos, com pouca RAM, é comum usar o mesmo tamanho da RAM ou o dobro (4 GB de RAM → 8 GB de swap); e a swap precisa ser pelo menos do tamanho da RAM quando se quer usar hibernação. A swap não é obrigatória: sem ela, o instalador apenas avisa que é recomendada e permite continuar — e as instalações automáticas do Ubuntu, desde a versão 17.04, usam um *arquivo* de swap no lugar da partição. Na instalação manual, porém, criá-la continua sendo a prática recomendada.

**Exemplo de particionamento típico para instalação do Ubuntu:** na "Opção avançada" do instalador do Ubuntu, apagam-se as partições do disco alvo até ele virar espaço livre e, nele, criam-se a swap e a partição raiz (`/`), em ext4, com o restante — o resultado aparece na [Figura 7.7](#fig-linux-particionamento-swap-raiz). Por exemplo, em um espaço livre de 100 GB, aproximadamente 10 GB para swap e 90 GB para `/`. Outros discos do computador, se houver, não são tocados.

<figure id="fig-linux-particionamento-swap-raiz" markdown="1">
![Uma faixa horizontal representando o disco alvo sda, fora de escala, dividida em duas partições. À esquerda, estreita, em roxo: &#x27;swap — ex.: 8000 MB&#x27;, com a anotação &#x27;usar como área de troca&#x27;. À direita, larga, em azul: &#x27;/ (barra, a raiz) — ext4 com journaling, o restante do espaço livre&#x27;, com a anotação &#x27;usar como ext4, ponto de montagem /&#x27;. Legenda: roxo = swap (memória virtual); azul = sistema (/).](imagens/linux-particionamento-swap-raiz.png)
<figcaption markdown="span"><strong>Figura 7.7</strong> — Particionamento típico de uma instalação Linux: uma partição de swap e a raiz (`/`) com o restante do disco.</figcaption>
</figure>


!!! warning "Figura pendente"
    tela do particionador avançado de um instalador Linux, mostrando a criação da partição swap e a seleção do ponto de montagem `/`


---

## 7.5 Dual boot e o gerenciador de inicialização GRUB

Ao instalar uma distribuição Linux como o Ubuntu, é instalado também, por padrão, um **gerenciador de inicialização** chamado **GRUB**. O GRUB é o software responsável por, após o POST, apresentar ao usuário uma lista dos sistemas operacionais (ou das versões de kernel) disponíveis para carregamento, permitindo a escolha entre eles — o mecanismo de dual boot descrito no Capítulo 6, §6.4.1. O GRUB é o gerenciador mais comum, mas não o único: algumas distribuições adotam outros, como o *systemd-boot* ou o *Limine* (padrão do Omarchy, distribuição baseada no Arch Linux).

Essa lista de opções inclui não apenas diferentes sistemas operacionais, mas também diferentes versões do **kernel** do Linux, o núcleo do sistema, atualizado periodicamente. Como programas podem depender de uma versão específica do kernel para funcionar corretamente, a possibilidade de escolher, no momento do boot, qual versão carregar é uma funcionalidade prática relevante do GRUB.

Para instalar Windows e Linux em dual boot no mesmo disco, a **ordem de instalação é determinante**: o Windows deve ser instalado **antes** do Linux. Isso ocorre porque o instalador do Windows grava o próprio código de boot no primeiro setor do disco — o **código de boot mestre** do MBR (Capítulo 6, §6.5.1) — sem preservar um gerenciador de boot alternativo ali presente `[3]` `[10]`. Se o GRUB for instalado primeiro (ao instalar o Linux) e o Windows for instalado depois, a instalação do Windows sobrescreve o GRUB, tornando o Linux inacessível na inicialização — embora os arquivos do sistema Linux continuem fisicamente intactos no disco, apenas inacessíveis por falta do menu de entrada. Recuperar o GRUB nessa situação é um procedimento de manutenção mais avançado: dá-se boot por um Live USB do Linux e reinstala-se o GRUB no disco, seja pela ferramenta gráfica **Boot-Repair** (opção "Reparo recomendado"), seja pelo terminal, montando a partição do Linux e executando `grub-install` (ex.: `sudo mount /dev/sdXY /mnt` e `sudo grub-install --boot-directory=/mnt/boot /dev/sdX`, em que `sdXY` é a partição do Linux e `sdX` é o disco) `[10]` `[11]`. A [Figura 7.8](#fig-dual-boot-ordem-de-instalacao) compara as duas ordens.

<figure id="fig-dual-boot-ordem-de-instalacao" markdown="1">
![Diagrama em duas colunas. À esquerda, a ordem errada: primeiro se instala o Linux, que grava o GRUB no primeiro setor do disco; depois o Windows, que sobrescreve o código de boot mestre com o seu próprio código; resultado: o computador inicia direto no Windows e o Linux fica inacessível, embora seus arquivos continuem no disco; uma seta tracejada leva ao reparo, um procedimento de manutenção: dar boot num Live CD em modo Testar e reinstalar o GRUB. À direita, a ordem certa: primeiro o Windows, depois o Linux, cujo instalador grava o GRUB por último; resultado: o menu do GRUB oferece Linux e Windows a cada inicialização. A legenda de cores distingue etapas de instalação (azul), erro ou perda (vermelho), resultado esperado (verde) e procedimento de reparo (cinza).](imagens/dual-boot-ordem-de-instalacao.png)
<figcaption markdown="span"><strong>Figura 7.8</strong> — A ordem de instalação em dual boot (BIOS + MBR): o Windows instalado depois do Linux sobrescreve o código de boot mestre e apaga o GRUB; instalando o Windows primeiro, o GRUB, gravado por último, lista os dois sistemas.</figcaption>
</figure>

Na ordem errada (à esquerda na figura), o último código gravado no primeiro setor do disco é o do Windows, que carrega direto o Windows; na ordem certa (à direita), o último é o GRUB, que, ao ser instalado, procura os outros sistemas do disco e os coloca no seu menu. É fácil verificar isso lendo esse setor: logo depois da instalação do Windows, ele contém o código do Windows (com mensagens como "Missing operating system"); depois da instalação do Ubuntu, contém o do GRUB, gravado por cima.

Esse mecanismo é o dos computadores com **BIOS e disco MBR**. Em computadores **UEFI com GPT**, o GRUB é um arquivo na partição de sistema EFI (ESP, §7.1.1) e não é apagado pela instalação do Windows: o que o Windows faz é se colocar em primeiro lugar na ordem de boot do firmware, e o computador passa a iniciar direto nele. O conserto, então, não é reinstalar o GRUB, e sim reordenar as entradas de boot.

**Sequência A — encolher o Windows:**

1. Instalar o Windows normalmente.
2. Reduzir (diminuir) a partição do Windows para liberar espaço não alocado.
3. Inicializar a mídia do Linux nesse espaço livre, criando a partição raiz (`/`) e a partição swap.
4. Ao final, o GRUB é instalado automaticamente e passa a apresentar, a cada boot, a opção de carregar Windows ou Linux.

**Sequência B — preparar a tabela de partições antes:**

1. Dar boot num Live CD do Linux e, com o GParted, criar a tabela: uma partição **primária** NTFS para o Windows e uma **estendida** com todo o restante (num disco MBR, a estendida contorna o limite de quatro primárias, §6.5.1).
2. Instalar o Windows **na partição primária** (opção Personalizada, sem excluir as demais).
3. Instalar o Linux nas partições **lógicas** criadas dentro da estendida: uma ext4 como `/` e uma swap.
4. Reiniciar: o GRUB, instalado por último, lista os dois sistemas.

Nas duas sequências o Windows vem antes, e o GRUB é o último a ser gravado. O instalador do Ubuntu reconhece o Windows já instalado e oferece "Instalar o Ubuntu ao lado do Windows", que executa sozinho o passo de encolher a partição; para usar partições preparadas antes (sequência B), escolhe-se a **Opção avançada**.

<figure id="fig-grub-menu-dual-boot" markdown="1">
![Tela de texto em fundo preto com o título GNU GRUB versão 2.04 e uma lista de cinco entradas: Ubuntu, destacada; Opções avançadas para Ubuntu; Memory test (memtest86+); Memory test (memtest86+, serial console 115200); e Windows 10 (em /dev/sda1). Abaixo, instruções de uso das setas e da tecla Enter e a contagem regressiva para carregar a entrada destacada.](imagens/grub-menu-dual-boot.png)
<figcaption markdown="span"><strong>Figura 7.9</strong> — Menu do GRUB 2.04 num computador em dual boot: Ubuntu (opção padrão), opções avançadas, testes de memória e Windows 10 (em /dev/sda1); a contagem regressiva de 10 segundos carrega a opção destacada.</figcaption>
</figure>

Na [Figura 7.9](#fig-grub-menu-dual-boot), o GRUB lista as entradas do Ubuntu e, por último, o Windows, encontrado na primeira partição do disco. Se ninguém escolher nada, a opção destacada é carregada ao fim da contagem regressiva.

---

## 7.6 Drivers: a interface entre hardware e sistema operacional

Concluída a instalação do sistema operacional, um computador plenamente funcional ainda depende da instalação dos **drivers** apropriados. Um driver é um software, desenvolvido pelo fabricante de determinado componente de hardware, responsável por fazer a interface específica entre aquele hardware e o sistema operacional.

<figure id="fig-driver-interface" markdown="1">
![Diagrama em camadas: no topo, Apps e Usuário (cinza) ligados ao S.O. (azul); abaixo, Driver (roxo), ligado ao S.O. e ao Hardware (elipse cinza) por setas de duplo sentido. Do Hardware saem três exemplos em cinza: GPU, Wi-Fi e Impressora. A GPU leva, com um &#x27;ou&#x27; entre elas, a &#x27;exemplo 1: AMD RX 580 → driver da AMD&#x27; e &#x27;exemplo 2: NVIDIA RTX 5080 → driver da NVIDIA&#x27;; Wi-Fi leva a &#x27;exemplo: placa Wi-Fi Intel → driver da Intel&#x27;; Impressora leva a &#x27;exemplo: impressora Epson → driver da Epson&#x27;. Legenda: usuário, aplicativos e hardware; sistema operacional; driver (software do fabricante); exemplos (um fabricante, um driver).](imagens/driver-interface.png)
<figcaption markdown="span"><strong>Figura 7.10</strong> — O driver como interface entre o sistema operacional e o hardware: cada hardware usa o driver do seu fabricante.</figcaption>
</figure>

A [Figura 7.10](#fig-driver-interface) mostra a posição do driver: entre o sistema operacional, que serve aos aplicativos e ao usuário, e cada componente de hardware, cada um com o driver do seu fabricante.

Sistemas operacionais diferentes exigem versões diferentes do mesmo driver — por exemplo, uma placa de vídeo tem uma versão de driver para Windows 10 e outra para Windows 11, desenvolvidas e distribuídas separadamente pelo fabricante da placa. Isso ocorre porque, embora o hardware seja o mesmo, o software que faz a comunicação com ele precisa ser compatível com a arquitetura interna de cada sistema operacional.

**Exemplo.** O procedimento padrão de instalação do Windows instala automaticamente **drivers genéricos** — versões simplificadas, capazes de operar minimamente qualquer hardware compatível, mas sem extrair seu desempenho pleno. Uma placa de vídeo de alto desempenho, adquirida separadamente do fabricante (por exemplo, uma GPU de gama alta), só entrega sua capacidade real de processamento gráfico depois que o driver **específico** fornecido pelo fabricante é instalado.

Um efeito visível e didático da instalação de um driver de vídeo específico é o aumento na **resolução** disponível para a tela — a contagem de pixels em largura e altura que a placa de vídeo consegue endereçar corretamente (por exemplo, o padrão Full HD, de 1920×1080 pixels, seguido pelos padrões 2K e 4K, múltiplos dessa resolução).

Historicamente, drivers eram distribuídos em mídias físicas (CD, disquete) que acompanhavam o hardware adquirido; com a popularização da internet, passaram a ser baixados diretamente do site do fabricante e, mais recentemente, os próprios sistemas operacionais passaram a identificar e instalar automaticamente o driver recomendado (por exemplo, via Windows Update), desde que haja conexão à internet disponível no momento.

O driver distribuído pelo sistema operacional, porém, nem sempre é a versão mais recente: o fabricante pode demorar a informá-la ao Windows, ou a distribuição pela Microsoft pode levar tempo. A diferença pesa sobretudo nas **placas de vídeo**, cujos fabricantes lançam atualizações de driver otimizadas para jogos específicos, distribuídas pelo próprio site ou pelo aplicativo de drivers do fabricante, e não pelo Windows Update.

Precisam de driver tanto os componentes internos (vídeo, Wi-Fi, Bluetooth, som, webcam, touchpad) quanto os periféricos externos, como uma impressora USB, cujo fabricante fornece o driver que ensina o sistema a comandá-la. O **Linux** adota outro modelo: muitos drivers vêm embutidos no próprio núcleo do sistema, e por isso versões mais novas tendem a funcionar melhor em hardware recente. O modelo cobra seu preço quando um fabricante negligencia o sistema: por muitos anos, drivers para placas NVIDIA no Linux tiveram de ser escritos pela comunidade, o que ajudou o Windows a se firmar como plataforma de jogos, cenário que vem mudando com iniciativas como o Steam Deck, da Valve, baseado em Linux.

**Aplicação prática.** Um computador sem driver de placa de rede Wi-Fi instalado enfrenta um problema de dependência circular: não é possível baixar o driver da internet, porque o driver necessário para acessar a internet é justamente o que está faltando. Nesse cenário, o procedimento é obter o driver em outro computador com acesso à internet, transferi-lo por mídia física (pendrive) e instalá-lo localmente. Com o driver de rede funcionando, o computador volta a ter acesso à internet e pode, então, obter os demais drivers ausentes.

**O que significa instalar um driver.** O instalador de um driver (por exemplo, um `setup.exe`) é um programa como outro qualquer: para ser executado, ele é carregado da memória secundária para a memória principal (RAM). Em execução, ele grava na partição do sistema operacional os arquivos do driver e as informações necessárias para que esse driver seja carregado durante a inicialização. A partir daí, a cada boot, o driver é carregado junto com o sistema operacional (§6.6.3), que passa a conhecer o hardware correspondente. Por isso, a origem do instalador é indiferente: outra partição do mesmo disco, um pendrive ou um arquivo baixado da internet. Depois de instalado, o driver não depende mais da mídia de onde veio. Pelo mesmo motivo, a instalação de um driver costuma terminar com um pedido de reinicialização, embora muitos drivers atuais possam ser carregados sem reiniciar.

Do ponto de vista de diagnóstico técnico, muitos sintomas atribuídos erroneamente a defeito de hardware — ausência de som, Wi-Fi ou Bluetooth não funcionando, touchpad sem responder a gestos — são, na realidade, causados pela ausência ou desatualização do driver correspondente, sendo corrigidos pela instalação ou reinstalação do software apropriado, sem qualquer intervenção física no componente.

**O Gerenciador de Dispositivos.** No Windows, o estado dos drivers se confere no **Gerenciador de Dispositivos**, aberto pela busca do menu Iniciar ("dispositivos"). Ele lista, agrupado por categoria, todo o hardware que o sistema operacional controla naquele computador: adaptadores de rede e de vídeo, bateria, Bluetooth, câmera, controladores de armazenamento, de som e USB, dispositivos biométricos e de interface humana, unidades de disco, processador e outros. A lista reflete o que está conectado naquele instante: um projetor ligado pelo cabo de vídeo, por exemplo, aparece entre as entradas e saídas de áudio e some ao ser desconectado. Um dispositivo sem driver aparece com um **ponto de exclamação**. Pelo botão direito do mouse, é possível **atualizar o driver**, **desabilitar** ou **desinstalar** o dispositivo e **verificar se há alterações de hardware**. Esta última opção faz o sistema procurar componentes recém-conectados e, havendo internet, buscar o driver correspondente no Windows Update. Em *Propriedades*, a aba *Driver* mostra a versão e o fornecedor do driver em uso. Junto com o **Gerenciador de Tarefas** (uso de CPU, memória, disco e rede em tempo real) e o **Gerenciamento de Disco** (discos e partições), ele forma o conjunto de ferramentas do Windows mais usado em manutenção.


!!! warning "Figura pendente"
    gerenciador de dispositivos do Windows, mostrando a lista de hardware detectado e o status dos drivers instalados


---

## 7.7 Atualização do sistema operacional e do firmware

### 7.7.1 Atualização do sistema operacional

Um sistema operacional instalado (Seção 7.2) não é um produto estático: o fabricante publica, periodicamente, **atualizações** que corrigem falhas de segurança recém-descobertas, corrigem defeitos de funcionamento (*bugs*) e, com menor frequência, adicionam funcionalidades novas ou trocam a versão do kernel disponível (Seção 7.5, a propósito do GRUB). Do ponto de vista do usuário, a rotina de manutenção preventiva de software (aprofundada no Capítulo 12) inclui manter essas atualizações em dia — a maior parte das infecções por malware (Seção 7.2.1) explora falhas de segurança já corrigidas pelo fabricante, mas não aplicadas pelo usuário.

**Nota prática.** Uma atualização de sistema operacional, sobretudo uma troca de versão maior (por exemplo, de uma versão do Windows para a seguinte), pode alterar a compatibilidade de drivers já instalados (Seção 7.6) — um hardware antigo, sem driver atualizado disponível pelo fabricante, pode deixar de funcionar corretamente após a atualização. Por essa razão, uma atualização importante deve ser precedida de backup (Seção 7.2.1), da mesma forma que uma reinstalação completa.

### 7.7.2 Atualização de firmware: por que o BIOS passou a ser atualizável

O Capítulo 6, §6.6, apresentou o BIOS/UEFI como o firmware responsável por inicializar o hardware antes do sistema operacional. Historicamente, esse firmware era gravado numa memória do tipo **ROM** — na acepção mais restrita do termo (Capítulo 5, §5.12): gravada uma única vez na fábrica, sem possibilidade de alteração posterior. Um defeito ou limitação identificado depois da fabricação da placa-mãe (por exemplo, não reconhecer um processador lançado meses depois) não tinha correção possível por software — a única solução era substituir fisicamente o chip de BIOS, quando o fabricante disponibilizava essa opção.

A mesma evolução de memória descrita no Capítulo 5 (§5.12) — de ROM para PROM, EPROM, EEPROM e, por fim, memória **flash** — chegou também ao chip de BIOS/UEFI das placas-mãe modernas: hoje ele é gravado em memória flash, **eletricamente regravável**, sem qualquer equipamento especial. Esse é o motivo técnico exato pelo qual o procedimento popularmente chamado de "**flashar a BIOS**" existe: atualizar o firmware da placa-mãe passou a ser tão simples quanto rodar um utilitário fornecido pelo fabricante (às vezes acessível diretamente de dentro do próprio Setup, Capítulo 6, §6.6.2) que regrava o conteúdo daquela memória flash com uma versão mais nova.

**Por que atualizar o firmware.** As razões mais comuns para atualizar a BIOS/UEFI de uma placa-mãe são: oferecer suporte a um processador lançado depois da placa (Capítulo 8, §8.4, sobre compatibilidade de soquete e geração), corrigir uma vulnerabilidade de segurança do próprio firmware, ou resolver um problema de estabilidade documentado pelo fabricante.

**Atenção — risco de "brickar" a placa-mãe.** Diferente de uma atualização de sistema operacional, que ocorre com o sistema já carregado e com redundância de software, a atualização de firmware sobrescreve a única cópia do programa que a placa-mãe usa para sequer iniciar o POST (Capítulo 9, §9.1). Uma interrupção no meio desse processo — uma queda de energia, por exemplo — pode corromper essa memória de forma irrecuperável pelos meios usuais, inutilizando a placa-mãe (um problema popularmente chamado de "*brickar*" o equipamento, numa referência a transformar o dispositivo num "tijolo" sem função). Por essa razão, atualizar o firmware exige alimentação estável (idealmente com um nobreak, tema tratado a propósito da fonte de alimentação no Capítulo 11) e nunca deve ser interrompida manualmente.

### 7.7.3 Recuperação de firmware corrompido: regravador externo e troca de chip

Quando uma atualização de firmware falha e a placa-mãe deixa de dar POST (Capítulo 9, §9.1.4), existem, em ordem crescente de intervenção física, três caminhos de recuperação:

1. **Recuperação assistida pela própria placa** — muitas placas-mãe modernas guardam, além da memória flash principal, uma pequena rotina de recuperação (frequentemente chamada de *BIOS Flashback* ou nome equivalente do fabricante) capaz de regravar o firmware a partir de um pendrive, mesmo sem processador, memória ou vídeo instalados — o próprio chipset (Capítulo 10, §10.1.2) executa essa rotina de resgate de forma independente do restante do sistema.
2. **Regravador externo (*programmer*).** Quando esse recurso não existe ou também falha, o chip de memória flash da BIOS — fisicamente soquetado na maioria das placas-mãe, tipicamente num encapsulamento SOIC-8 — pode ser removido com cuidado e regravado fora da placa-mãe, usando um dispositivo dedicado chamado **regravador** (ou *programmer*, o mesmo tipo de equipamento historicamente usado para gravar uma EPROM antes da existência da memória flash — Capítulo 5, §5.12). O regravador se conecta a um computador auxiliar, recebe o arquivo de firmware correto e o grava diretamente nos terminais do chip, sem depender de o sistema já defeituoso conseguir executar qualquer software. Depois de regravado, o chip é reencaixado no soquete da placa-mãe.
3. **Troca do chip.** Quando o chip de BIOS está fisicamente danificado (e não apenas com o conteúdo corrompido), ou quando não há regravador disponível, a alternativa é substituí-lo por um chip novo, da mesma referência, já gravado de fábrica com o firmware correto — um serviço oferecido por fornecedores especializados em peças de reposição de placa-mãe. Esse procedimento só é possível em placas cujo chip de BIOS é soquetado (destacável); em placas nas quais o chip é soldado diretamente à placa-mãe, a troca exige retrabalho de solda em nível de componente, um serviço mais especializado e caro.

### 7.7.4 BIOS duplo (*Dual BIOS*)

Algumas placas-mãe de gama mais alta mitigam o risco descrito acima já em nível de projeto, incorporando um **BIOS duplo**: dois chips de memória flash fisicamente independentes na mesma placa, um designado **principal** e outro **de backup**, ambos capazes de armazenar o firmware completo. Durante o boot, um pequeno circuito de controle valida a integridade do chip principal (por meio de uma soma de verificação, ou *checksum*); se essa validação falhar — por exemplo, após uma atualização interrompida por queda de energia —, a placa alterna automaticamente para o chip de backup, que assume a inicialização e, em muitos modelos, oferece a opção de regravar o chip principal corrompido a partir do próprio backup, sem exigir regravador externo (Seção 7.7.3) nem substituição física de peça. Algumas placas expõem ainda um interruptor físico dedicado, permitindo alternar manualmente entre os dois chips — por exemplo, para testar deliberadamente uma versão de firmware mais nova no chip secundário, mantendo o chip principal como versão estável conhecida.

Esse mecanismo é uma aplicação, em hardware e em pequena escala, do mesmo princípio de redundância apresentado a propósito de servidores no Capítulo 1 (§1.11.2): duplicar um componente crítico para que a falha de uma cópia não interrompa o funcionamento do sistema como um todo.


!!! warning "Figura pendente"
    foto de uma placa-mãe de gama alta evidenciando os dois chips de BIOS lado a lado, com o interruptor de seleção entre eles


---

## 7.8 Malware, vírus e cavalos de troia

Um problema de software identificado durante o diagnóstico pode ter origem em **software malicioso** (*malware*) instalado no computador sem o conhecimento ou consentimento do usuário.

- **Vírus**: software malicioso cuja característica definidora é a **replicação** — a capacidade de se propagar de um computador para outro, contaminando novas máquinas.
- **Trojan** (cavalo de troia): software que se apresenta como um programa legítimo, mas que traz embutido um código malicioso oculto, executado em segundo plano após a instalação.

**Exemplo.** Em 2023, o maior canal de tecnologia do YouTube, o Linus Tech Tips, teve seus canais sequestrados após um funcionário da área de publicidade abrir um PDF contaminado recebido como proposta comercial. O software malicioso obteve acesso ao navegador da máquina infectada e, através das permissões já concedidas àquele computador, passou a publicar em todos os subcanais do grupo vídeos promovendo um golpe de criptomoeda associado à imagem de uma figura pública. Levou cerca de 24 horas para a equipe recuperar o controle dos canais `[4]` — todo o alcance da rede havia sido redirecionado para o conteúdo malicioso antes que o acesso fosse restabelecido.

Esse caso ilustra por que a origem de um software instalado importa: um malware pode chegar embutido em qualquer instalador, mesmo em arquivos aparentemente inofensivos como um documento PDF.

Uma categoria especialmente persistente é a dos ***bootkits***, que se instalam na região de inicialização do disco para executar antes do próprio sistema operacional. O caso mais conhecido é o TDL-4, que em 2011 infectava a MBR e, apenas no primeiro trimestre daquele ano, atingiu mais de 4,5 milhões de computadores `[6]`. Variantes posteriores criavam uma partição oculta no fim do disco e a marcavam como ativa na tabela de partições, de modo que o código de inicialização original carregasse o malware antes do Windows `[7]`. Para o técnico, a consequência é direta: formatar apenas a partição do sistema não alcança o código de boot nem uma partição escondida em outra região do disco — nesses casos, é preciso reescrever o código de inicialização ou recriar a tabela de partições.

## 7.9 Reinstalação do sistema operacional como manutenção corretiva

Diante de um problema de software cuja causa exata não foi identificada, uma prática comum — ainda que nem sempre a mais eficiente — é reinstalar o sistema operacional por completo, apagando o disco e recomeçando do zero.

Ainda assim, a reinstalação continua sendo uma ferramenta legítima de manutenção corretiva, sobretudo quando o tempo de diagnóstico pontual excederia o tempo do próprio procedimento de reinstalação. Duas implicações são obrigatórias sempre que esse caminho é adotado:

1. **Perda de dados**: a reinstalação apaga o disco. É dever do técnico alertar o usuário e obter confirmação de que uma cópia de segurança (backup) dos dados relevantes foi realizada antes de iniciar o procedimento.
2. **A reinstalação só resolve problemas de software**: se o sintoma reaparecer após uma reinstalação bem-sucedida, a hipótese de defeito de hardware sobe de prioridade.

<figure id="fig-diagnostico-fluxograma" markdown="1">
![Fluxograma: sintoma relatado; hipótese — origem no hardware, no software ou no usuário; testar primeiro a hipótese mais barata (tempo e custo de teste); decisão “causa identificada?”. Se sim, correção pontual. Se não, decisão “diagnóstico pontual demoraria mais que reinstalar?”: se não, volta para a próxima hipótese; se sim, reinstalação do SO, com backup antes. Depois da reinstalação, decisão “sintoma voltou?”: se sim, a hipótese de hardware sobe de prioridade; se não, resolvido.](imagens/diagnostico-fluxograma.png)
<figcaption markdown="span"><strong>Figura 7.11</strong> — Fluxograma de decisão: da hipótese mais barata à reinstalação, e de volta ao hardware se o sintoma persistir.</figcaption>
</figure>

A [Figura 7.11](#fig-diagnostico-fluxograma) organiza essas regras: a reinstalação entra quando o diagnóstico pontual não compensa, sempre precedida de backup — e, se o sintoma voltar, a suspeita passa ao hardware.

---

## Síntese do capítulo

Este capítulo apresentou o processo integral de instalação de um sistema operacional, da preparação da mídia à instalação de drivers, passando por backup, dual boot e diagnóstico via Live CD/USB. O capítulo fechou com a manutenção contínua dessa camada de software e firmware — atualização do sistema operacional, atualização e recuperação do firmware da placa-mãe, a redundância de hardware que o BIOS duplo oferece contra esse risco — e com dois problemas recorrentes de manutenção corretiva de software, malware e a decisão de reinstalar o sistema operacional. Esses procedimentos dependem diretamente dos componentes físicos tratados nos Capítulos 8 a 10 — a placa-mãe, seus barramentos e os próprios dispositivos de armazenamento — e do firmware gravado nesses componentes, cuja relação com a arquitetura de processadores foi aprofundada no Capítulo 3.

---

## Referências

1. RUFUS. Página oficial. Disponível em: <https://rufus.ie/>; repositório de código-fonte: <https://github.com/pbatard/rufus>.
2. RED HAT. "Recommended system swap space." *Red Hat Enterprise Linux 8 Documentation*. Disponível em: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/html/managing_storage_devices/getting-started-with-swap_managing-storage-devices>.
3. UBUNTU COMMUNITY HELP WIKI. "WindowsDualBoot." Disponível em: <https://help.ubuntu.com/community/WindowsDualBoot>.
4. TECHSPOT. "YouTube channel Linus Tech Tips terminated after it was hacked to show crypto-scam videos." 2023. Disponível em: <https://www.techspot.com/news/98047->; DIGITAL TRENDS. "Linus Tech Tips restored after crypto scam hack." Disponível em: <https://www.digitaltrends.com/computing/linus-tech-tips-offline-after-cryptoscam/>.
5. Páginas oficiais: RUFUS, <https://rufus.ie>; VENTOY, <https://www.ventoy.net>; YUMI, <https://www.pendrivelinux.com>.
6. KASPERSKY (Securelist). "TDL4 – Top Bot." 27 jun. 2011. Disponível em: <https://securelist.com/tdl4-top-bot/36152/>.
7. CONSTANTIN, Lucian. "Notorious TDL4 rootkit retooled to better withstand antivirus programs." *InfoWorld*, 21 out. 2011. Disponível em: <https://www.infoworld.com/article/2308753/notorious-tdl4-rootkit-retooled-to-better-withstand-antivirus-programs.html>.
8. ARGOS. Página oficial. Disponível em: <https://jp-guimaraes.github.io/argos/>.
9. MICROSOFT. *BitLocker overview*, <https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/>; *Install Hyper-V in Windows and Windows Server*, <https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/get-started/install-hyper-v>; *Memory Limits for Windows and Windows Server Releases*, <https://learn.microsoft.com/en-us/windows/win32/memory/memory-limits-for-windows-releases>; *How to use Remote Desktop*, <https://support.microsoft.com/en-us/windows/how-to-use-remote-desktop-5fe128d5-8fb1-7a23-3b8a-41e636865e8c>.
10. RED HAT. "How to restore GRUB after installing Windows." *Red Hat Customer Portal*. Disponível em: <https://access.redhat.com/articles/2078>.
11. UBUNTU COMMUNITY HELP WIKI. "Boot-Repair"; "Grub2/Installing". Disponível em: <https://help.ubuntu.com/community/Boot-Repair>; <https://help.ubuntu.com/community/Grub2/Installing>.
