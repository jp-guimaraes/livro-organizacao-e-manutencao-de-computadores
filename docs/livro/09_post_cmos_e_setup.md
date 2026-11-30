# Capítulo 9 — POST, CMOS e Setup

Neste capítulo você vai revisitar, a partir dos componentes de hardware envolvidos, os três elementos do firmware que preparam o computador para o carregamento do sistema operacional: o POST (o autoteste que verifica se o hardware vital está funcional), a bateria CMOS (que retém as configurações desse firmware entre desligamentos) e o Setup (o programa que permite alterá-las) — já apresentados do ponto de vista do software no Capítulo 6.

---

## 9.1 O POST sob a ótica dos componentes de hardware

O Capítulo 6 apresentou o POST (*Power-On Self-Test*, autoteste de inicialização) do ponto de vista do software: o primeiro programa executado após a energização do sistema, responsável por verificar o hardware antes de transferir o controle do processador para o sistema operacional (ou para um instalador, no caso de uma instalação de sistema operacional). Este capítulo revisita o POST a partir dos componentes de hardware que ele avalia.

O POST é parte de um firmware maior, o **BIOS** (*Basic Input/Output System*), também referido pela designação mais atual **UEFI** (*Unified Extensible Firmware Interface*). Esse firmware reside fisicamente na placa-mãe, junto com o programa de *setup* — a interface usada para configurar parâmetros como a ordem de inicialização (*boot*) e a data e hora do sistema, tratada em detalhe na Seção 9.3.

### 9.1.1 Componentes vitais ao POST

Para que o POST seja executado com sucesso, quatro submódulos precisam estar operacionais:

| Componente | Motivo |
|---|---|
| Fonte de alimentação | Sem energia, nenhum programa pode ser executado. |
| CPU | As instruções do POST precisam ser processadas por um processador funcional. |
| Memória RAM | O código do POST reside na memória *flash* da placa-mãe e começa a ser executado antes de a RAM ser inicializada; sem memória primária funcional, porém, o autoteste não se completa, e a falha é sinalizada por bipes (Seção 9.1.3). |
| Placa-mãe (incluindo o BIOS) | Promove a interconexão entre fonte, CPU e RAM, e é onde o próprio programa POST reside. |

### 9.1.2 Componentes que não afetam o POST

Diversos componentes, apesar de relevantes ao uso pleno do computador, **não** interferem no resultado do POST:

- **Memória secundária** (HD, SSD, unidades ópticas): sua ausência não impede o POST, pois ela não é necessária à execução do próprio programa de autoteste.
- **Periféricos** (teclado, mouse, caixa de som, conexão de rede): são dispositivos de entrada e saída (E/S) auxiliares, sem relação causal com o POST — da mesma forma que um smartphone liga mesmo sem sinal de rede.
- **Painel frontal** (tratado em detalhe no Capítulo 8, §8.3): dispensável ao POST, embora seja o meio usual de acionar a energização do sistema.
- **Bateria CMOS** (tratada na Seção 9.2): não impede o POST, mas afeta a retenção de configurações.

Retirar **um** de dois módulos de RAM também não impede o POST, já que ainda resta memória primária. O que muda é a quantidade, e muitos firmwares avisam disso na tela. Em notebooks Dell, por exemplo, aparece *Alert! The amount of system memory has changed*. O mesmo aviso, sem que ninguém tenha mexido na máquina, sugere que um módulo falhou. Os componentes vitais são os mesmos no desktop e no notebook.

### 9.1.3 Sinalização sonora (beep codes)

Quando a falha ocorre antes que qualquer saída de vídeo seja possível — por exemplo, na ausência de memória RAM —, a placa-mãe não tem como exibir uma mensagem de erro na tela. Nesses casos, um **alto-falante** (*speaker*) interno à placa-mãe emite sinais sonoros (bipes) para comunicar o resultado do autoteste ao técnico: um padrão de bipes indica sucesso, e outros padrões indicam falhas específicas. Esse mecanismo permite diagnosticar um problema mesmo quando o monitor ainda não foi inicializado ou está ausente.

### 9.1.4 Metodologia de diagnóstico

A ausência de POST indica, necessariamente, uma falha em um dos quatro componentes vitais listados na Seção 9.1.1 — nunca em memória secundária, periféricos ou rede. O procedimento de diagnóstico sistemático (aprofundado no Capítulo 12) parte sempre do ponto mais externo do sistema — a tomada elétrica — e avança progressivamente em direção aos componentes internos.

<figure id="fig-post-boot-fluxo" markdown="1">
![Fluxo em quatro blocos, da esquerda para a direita: energização (fonte, PS_ON, Power OK), numa região marcada como só hardware; firmware faz o POST (fonte, CPU, RAM, placa-mãe), dentro de uma faixa hachurada chamada interface hardware/software, com a nota de que o firmware, gravado na placa-mãe, é o primeiro software a rodar e testa o hardware; código de boot do dispositivo (pela ordem do Setup) e sistema operacional (ou o instalador, se o boot for pelo pendrive), numa região de software. Do POST sai uma seta para baixo, falhou: bipes, sem vídeo ainda, com a nota de que sem POST o defeito está num dos quatro componentes vitais, nunca no disco, nos periféricos ou na rede.](imagens/post-boot-fluxo.png)
<figcaption markdown="span"><strong>Figura 9.1</strong> — Da energização ao sistema operacional: o firmware, que executa o POST, é a interface entre hardware e software.</figcaption>
</figure>

A [Figura 9.1](#fig-post-boot-fluxo) situa o POST na sequência da inicialização: ele não é nem só hardware nem software do sistema, mas a interface entre os dois — por isso uma falha nele aponta para os componentes vitais, e não para o disco ou para o sistema operacional.

## 9.2 A bateria CMOS e a retenção de configurações

A placa-mãe mantém, em uma pequena memória volátil (a memória **CMOS**), as configurações do *setup*: data e hora do sistema, ordem de inicialização (*boot*) e demais parâmetros de firmware. Essa memória é alimentada por uma **bateria** dedicada, independente da fonte de alimentação principal, o que permite que as configurações persistam mesmo com o computador desligado da tomada.

A ausência ou descarga dessa bateria não impede o POST, mas faz com que as configurações do setup sejam perdidas a cada desligamento — por exemplo, a data e a hora voltam a um valor padrão, exigindo reconfiguração a cada inicialização.

**Sintoma típico e reparo.** Com a bateria descarregada, o computador costuma parar no POST com uma mensagem, em geral em inglês, informando que a data e a hora (ou as configurações) foram perdidas e pedindo que se pressione uma tecla para continuar ou para entrar no Setup. O reparo é trocar a bateria, em geral uma pilha de lítio tipo moeda **CR2032**, de 3 V e baixo custo, e reconfigurar data, hora e as demais opções.

**Valores padrão e Clear CMOS.** Apagar de propósito o conteúdo da CMOS faz o Setup voltar às configurações de fábrica. Esse procedimento, o *Clear CMOS*, é feito pelo jumper descrito no Capítulo 8, §8.7.3, ou retirando a bateria com o computador fora da tomada. Os valores padrão não ficam na CMOS: quem os fornece é o próprio programa Setup, gravado no firmware, ao encontrar a memória de configurações vazia. Um cuidado prático: com o jumper esquecido na posição de limpeza, muitas placas não ligam. Diante de um computador sem imagem que já passou pelas mãos de outro técnico, vale conferir a posição desse jumper. O manual da placa traz o mapa dos conectores internos, com a bateria (geralmente rotulada BAT) e o jumper (CLR_CMOS, CLRTC ou similar).

**Exemplo.** Do ponto de vista de programação, o comportamento pode ser descrito por uma variável de controle (uma *flag*) que indica se a data e a hora já foram configuradas. Sem a bateria, essa flag não é preservada entre desligamentos: a cada nova inicialização, o sistema encontra a flag "não configurada" e sinaliza a ausência de data e hora válidas.


!!! warning "Figura pendente"
    foto da bateria CMOS (formato moeda) instalada na placa-mãe, com o soquete de encaixe visível


## 9.3 Setup: configuração de firmware

O **Setup** é o programa, parte do mesmo firmware BIOS/UEFI do POST, que permite alterar as configurações de hardware do computador — frequência do processador e da memória (overclock), habilitação ou desabilitação de funcionalidades, data e hora do sistema, e a **ordem de inicialização** (*boot order*), entre outras. É justamente essa memória de configurações que a bateria CMOS (Seção 9.2) mantém energizada entre desligamentos.

As configurações se encadeiam. A data e a hora são mantidas por um relógio da própria placa-mãe, o **RTC** (*Real Time Clock*), e muitos Setups permitem usá-lo para **ligar o computador automaticamente** num dia e horário programados. A opção recebe nomes como *RTC Alarm*, *Resume by Alarm* ou *BIOS Power-On*, conforme o fabricante. Um uso típico é um computador de backup instalado em outro endereço: ele liga sozinho todo domingo às 3 horas, o sistema operacional sincroniza os dados pela internet e desliga em seguida, sem ficar ligado o tempo todo ([Figura 9.2](#fig-setup-configuracoes)). O horário não precisa ser programado no Setup. O próprio sistema operacional pode gravá-lo no alarme do RTC. No Linux, o comando `rtcwake` faz isso: por exemplo, `sudo rtcwake -m off -s 120` desliga o computador e o religa dois minutos depois. Assim, a rotina de backup programa sozinha a partida seguinte antes de desligar. Para isso funcionar, a data e a hora do firmware precisam estar corretas: mais uma razão para cuidar da bateria da Seção 9.2.

<figure id="fig-setup-configuracoes" markdown="1">
![Diagrama. No alto, um quadro azul rotulado Firmware (BIOS/UEFI) contém duas elipses, Setup e POST. Do Setup desce uma seta até a caixa Configuração (Ajustes), da qual partem itens: data e hora do sistema, ordem de inicialização, frequência de trabalho da CPU e reticências. À direita, uma caixa RTC, relógio da placa, ligada à data e hora. Da data e hora sai uma seta para a caixa Ligar o computador periodicamente, e dela para a caixa de exemplo: todo domingo, 3h, liga sozinho para a rotina de backup. Uma legenda de cores identifica firmware, contexto, dado guardado (relógio), configuração programada e objetivo.](imagens/setup-configuracoes.png)
<figcaption markdown="span"><strong>Figura 9.2</strong> — O Setup no firmware e algumas de suas configurações; a data e a hora, mantidas pelo RTC, permitem programar o computador para ligar sozinho.</figcaption>
</figure>

O Capítulo 6, §6.6.2, trata o Setup em detalhe do ponto de vista do procedimento de inicialização — como acessá-lo, como ele se relaciona com o boot menu, e sua relação com a segurança do acesso físico a uma máquina.

---

## Síntese do capítulo

Este capítulo revisitou, sob a ótica dos componentes de hardware envolvidos, os três elementos do firmware que antecedem o carregamento do sistema operacional: o POST — os quatro componentes vitais à sua execução, os beep codes que sinalizam falha antes que haja vídeo disponível, e a metodologia de diagnóstico sistemático que sua ausência aciona —, a bateria CMOS que retém as configurações de firmware entre desligamentos, e o Setup que permite alterá-las. Esses fundamentos sustentam tanto o diagnóstico de hardware tratado no Capítulo 8 (o jumper Clear CMOS, por exemplo, existe justamente para contornar a bateria descrita aqui) quanto o procedimento de boot detalhado no Capítulo 6.
