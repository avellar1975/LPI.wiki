<img src="https://github.com/avellar1975/LPI/blob/master/img/pinguim-02.png">

# Tópico 101: Arquitetura do Sistema
## 101.1 Determinar e definir as configurações de hardware
**Peso: 2**

**Descrição:** O candidato deverá ser capaz de determinar e configurar hardware fundamentais do sistema.

Áreas de conhecimento:
* Ativar e desativar periféricos integrados.
* Diferenciar os vários tipos de dispositivos de armazenamento.
* Determinar os recursos de hardware para dispositivos.
* Ferramentas e utilitários para listar várias informações de hardware (e.g. lsusb, lspci, etc.).
* Ferramentas e utilitários para manipular dispositivos USB.
* Compreensão conceitual de sysfs, udev and dbus.

### Introdução
<p>Desde os primeiros anos da computação eletrônica, os fabricantes de computadores integraram uma variedade de peças de hardware em suas máquinas, as quais, por sua vez, precisam ser suportadas pelo sistema operacional. Isso pode ser esmagador da perspectiva do desenvolvedor do sistema operacional, a menos que os padrões para conjuntos de instruções e comunicação do dispositivo sejam estabelecidos. Semelhante à camada de abstração padronizada fornecida pelo sistema operacional para um aplicativo, esses padrões facilitam a gravação e a manutenção de um sistema operacional que não esteja vinculado a um modelo de hardware específico. No entanto, a complexidade do hardware subjacente integrado às vezes requer ajustes em como os recursos devem ser expostos ao sistema operacional, para que ele possa ser instalado e funcionar corretamente.</p>
<p>Alguns desses ajustes podem ser feitos mesmo sem um sistema operacional instalado. A maioria das máquinas oferece um utilitário de configuração que pode ser executado quando a máquina é ligada. Até meados dos anos 2000, o utilitário de configuração era implementado no <b>BIOS</b> (<i>Basic Input / Output System</i>), o padrão para firmware que contém as rotinas básicas de configuração encontradas nas placas-mãe x86. A partir do final da primeira década dos anos 2000, as máquinas baseadas na arquitetura x86 começaram a substituir o BIOS por uma nova implementação chamada <b>UEFI</b> (<i>Unified Extensible Firmware Interface</i>), que possui recursos mais sofisticados para identificação, teste, configuração e atualização de firmware. Apesar da mudança, não é incomum ainda chamar o BIOS de utilitário de configuração, pois as duas implementações cumprem o mesmo objetivo básico.</p>

### Ativação de dispositivos
<p>O utilitário de configuração do sistema é apresentado após pressionar uma tecla específica quando o computador está ligado. Qual tecla pressionar varia de fabricante para fabricante, mas geralmente é <kbd>Del</kbd> ou uma das teclas de função, como <kbd>F2</kbd> ou <kbd>F12</kbd>. A combinação de teclas a ser usada é frequentemente exibida na tela inicialização.</p>

<p>No utilitário de configuração do BIOS, é possível ativar e desativar os periféricos integrados, ativar a proteção básica contra erros e alterar as configurações de hardware como IRQ (solicitação de interrupção) e DMA (acesso direto à memória). A alteração dessas configurações raramente é necessária em máquinas modernas, mas pode ser necessário fazer ajustes para resolver problemas específicos. Existem tecnologias de RAM, por exemplo, que são compatíveis com taxas de transferência de dados mais rápidas que os valores padrão, portanto, é recomendável alterá-lo para os valores especificados pelo fabricante. Algumas CPUs oferecem recursos que podem não ser necessários para a instalação específica e podem ser desativados. Recursos desativados reduzirão o consumo de energia e podem aumentar a proteção do sistema, pois os recursos da CPU que contêm bugs conhecidos também podem ser desativados.</p>

<p>Se a máquina estiver equipada com muitos dispositivos de armazenamento, é importante definir qual deles possui o carregador de inicialização correto e deve ser a primeira entrada na ordem de inicialização do dispositivo. O sistema operacional pode não carregar se o dispositivo incorreto aparecer primeiro na lista de verificação de inicialização do BIOS.</p>

### IRQ - Requisição de Interrupção
<p>Existem dois tipos básicos de interrupções: as usadas por dispositivos (para a comunicação com a placa mãe) e programas (para obter a atenção do processador). As interrupções de software são mais usadas por programas, incluindo o sistema operacional e interrupções de hardware mais usado por periféricos. Daqui para frente será explicado somente detalhes sobre interrupções de hardware.</p>

<p>Os antigos computadores 8086/8088 (XT) usavam somente 8 interrupções de hardware operando a 8 bits. Com o surgimento do AT foram incluídas 8 novas interrupções, operando a 16 bits. Os computadores 286 e superiores tem 16 interrupções de hardware numeradas de 0 a 15. No kernel 2.4 e superiores do Linux, a função APIC (Advanced Programmable Interruption Controller) permite gerenciar de forma avançada mais de 15 interrupções no sistema operacional. Estas interrupções oferecem ao dispositivo associado a capacidade de interromper o que o processador estiver fazendo, pedindo atenção imediata.</p>

<p>As interrupções do sistema podem ser visualizadas no kernel com o comando cat /proc/interrupts. Abaixo um resumo do uso mais comum das 16 interrupções de hardware:</p>
<pre>
0     Timer do Sistema  - Fixa

01    Teclado - Fixa

02    Controlador de Interrupção Programável - Fixa. 
      Esta interrupção é usada como ponte para a IRQ 9 e vem dos 
      antigos processadores 8086/8088 que somente tinham 8 IRQs. 
      Assim, pera tornar processadores 8088 e 80286 comunicáveis, 
      a IRQ 2 é usada como um redirecionador quando se utiliza uma
      interrupção acima da 8. 

03    Normalmente usado por /dev/ttyS1 mas seu uso depende dos 
      dispositivos instalados em seu sistema (como fax-modem,  
      placas de rede 8 bits, etc). 

04    Normalmente usado por /dev/ttyS0 e quase sempre usada pelo mouse 
      serial a não ser que um mouse PS2 esteja instalado no sistema. 

05    Normalmente a segunda porta paralela. Muitos micros não tem a segunda 
      porta paralela, assim é comum encontrar placas de som e outros 
      dispositivos usando esta IRQ. 

06    Controlador de Disquete - Esta interrupção pode ser compartilhada 
      com placas aceleradoras de disquete usadas em tapes (unidades de fita). 

07    Primeira porta de impressora. Pessoas tiveram sucesso compartilhando 
      esta porta de impressora com a segunda porta de impressora. 
      Muitas impressoras não usam IRQs. 

08    Relógio em tempo real do CMOS - Não pode ser usado por nenhum 
      outro dispositivo.

09    Esta é uma ponte para IRQ2 e deve ser a última IRQ a ser 
      utilizada. No entanto pode ser usada por dispositivos. 

10   Interrupção normalmente livre para dispositivos. O controlador
     USB utiliza essa interrupção quando presente, mas não é regra.

11   Interrupção livre para dispositivos

12   Interrupção normalmente livre para dispositivos. O mouse PS/2, 
     quando presente, utiliza esta interrupção. 

13   Processador de dados numéricos - Não pode ser usada ou compartilhada 

14  Esta interrupção é usada pela primeira controladora de discos 
    rígidos e não pode ser compartilhada. 

15  Esta é a interrupção usada pela segunda controladora de discos 
    e não pode ser compartilhada. Pode ser usada caso a segunda 
    controladora esteja desativada.
</pre>

<p>Dispositivos ISA, VESA, EISA, SCSI não permitem o compartilhamento de uma mesma IRQ, talvez isto ainda seja possível caso não haja outras opções disponíveis e/ou os dois dispositivos não acessem a IRQ ao mesmo tempo, mas isto é uma solução precária.</p>

<p>Conflitos de IRQ ocorriam nesse tipo de hardware acima ocasionando a parada ou mal funcionamento de um dispositivo e/ou de todo o sistema. Para resolver um conflito de IRQs, deve-se conhecer quais IRQs estão sendo usadas por quais dispositivos (usando cat /proc/interrupts) e configurar as interrupções de forma que uma não entre em conflito com outra. Isto normalmente é feito através dos jumpers de placas ou através de software (no caso de dispositivos jumperless ou plug-and-play).</p>
<img src="https://github.com/avellar1975/LPI/blob/master/img/101-2.png">
<p>Dispositivos PCI, PCI Express são projetados para permitir o compartilhamento de interrupções. Se for necessário usar uma interrupção normal, o chipset (ou BIOS) mapeará a interrupção para uma interrupção normal do sistema (normalmente usando alguma interrupção entre a IRQ 9 e IRQ 12) ou usando APIC (se estiver configurado).</p>

### Prioridade das Interrupções
<p>Cada IRQ no sistema tem um número que identifica a prioridade que será atendida pelo processador. Nos antigos sistemas XT as prioridades eram identificadas em seqüência de acordo com as interrupções existentes:</p>
<pre>
IRQ 0 1 2 3 4 5 6 7 8 
PRI 1 2 3 4 5 6 7 8 9
</pre>

<p>Com o surgimento do barramento AT (16 bits), as interrupções passaram a ser identificadas da seguinte forma:</p>
<pre>
IRQ 0  1  2  (9  10  11  12  13  14  15)  3  4  5  6  7  8 
PRI 1  2  3   4   5   6   7   8   9  10  11 12 13 14 15 16
</pre>
<p>Note que a prioridade segue em seqüência através da ponte da IRQ 2 para IRQ 9. Os dispositivos com prioridade mais baixa são atendidos primeiro, mas é uma diferença de desempenho praticamente imperceptível de ser notada nos sistemas atuais.</p>

### DMA - Acesso Direto a Memória
<p>A DMA é usada para permitir a transferência de dados entre dispositivos I/O e a memória sem precisar do processador para fazê-lo. Ele livra esta carga do processador e resulta em uma rápida transferência de dados.</p>

<p>O PC padrão tem dois controladores de DMA. O primeiro controla os canais 0, 1, 2, 3 e o segundo os canais 4, 5, 6, 7, assim temos 8 canais. No entanto, o canal 4 é perdido porque é usado pelo controlador de acesso direto a memória. Os canais 0-3 são chamados de canais baixos porque podem somente mover um byte (8 bits) por transferência enquanto canais altos movem 2 bytes (16 bits) por transferência.</p>

<p>Os dados movidos usando a DMA não são movidos através do controlador de DMA. Isto oferece uma limitação porque a DMA somente podem mover dados entre os dispositivos (portas I/O) e a memória. Não é possível mover dados entre as portas ou entre a memória.</p>

<p>Existem dois controladores de DMA nos computadores AT e superiores. Ao contrário do que acontece com os dois controladores de IRQ, o primeiro controlador é ligado ao segundo e não o segundo ao primeiro. Os canais de DMA altos (5 ao 7) somente podem ser acessados por dispositivos de 16 bits (aqueles que utilizam a segunda parte do slot AT). Como resultado temos 8 canais de DMA, de 0 a 7, sendo que a DMA 4 é usada como ligação entre eles.</p>

<p>Os canais de DMA em uso no sistema podem ser visualizados com cat /proc/dma. Abaixo uma listagem de uso mais comum dos canais de DMA.</p>
<pre>
DMA    Barram.    Uso
0        -        Usada pelo circuito de refresh da memória DRAM
1     8/16 bits   Normalmente usado por placas de som (canal 8 bits), 
                  porta paralela ECP, adaptadoras SCSI, placas de rede ou 
                  controladora de scanner. 
2     8/16 bits   Normalmente usado pela controladora de disquetes ou 
                  controladoras de tapes. 
3     8/6 bits    Usado pela porta paralela ECP, placa de som, 
                  controladoras de tapes, controladoras SCSI ou 
                  controladora de scanner antiga. 
4        -        Usada como ponte para a outra controladora de DMA (0-3)
5     16 bits     Normalmente usada pela placa de som (canal 16 bits), 
                  placas controladoras SCSI, placas de rede ou 
                  controladora de scanner. 
6     16 bits     Placa de som (canal 16 bits), controladora de scanner  
                  ou placa de rede. 
7     16 bits     Placa de som (canal 16 bits), controladora de scanner 
                  ou placa de rede.
</pre>
<p>Somente dispositivos ISA e derivados dele, como o EISA e VESA, usam os canais de DMA padrão. Os atuais dispositivos de alta taxa de transferência (normalmente PCI) possuem seu próprio controlador de DMA embutido, muito mais rápido do que a DMA padrão. Este controlador de DMA é chamado de Bus Mastering e muito usado nos discos rígidos atuais e pode atingir taxas de 33,3MB/s (no modo 2) e 66MB/s (no modo 4 - requer um cabo IDE com aterramento para evitar interferências de ruídos externos).</p>

### Conflitos de DMA
<p>Um canal de DMA não pode ser compartilhado entre dispositivos. Ainda é possível configurar dois dispositivos para usarem um mesmo canal de DMA, desde que ele não seja usado ao mesmo tempo. Isto acontece com Scanners paralelos que compartilham a mesma porta paralela com a impressora. Se você for uma pessoa que explora os recursos de multitarefa de seu Linux e seu desempenho, evite estes tipos de dispositivos, prefira aqueles que utilizam seus próprios recursos.</p>

<p>Quando ocorre um conflito de DMA, os dados podem ser misturados e ocorrerem coisas estranhas até o travamento total do sistema. Este tipo de conflito é difícil de se diagnosticar, a não ser que o técnico seja experiente o bastante e tenha desconfiado do que o problema se trata...</p>

### I/O - Porta de Entrada/Saída
<p>Cada dispositivo possui um endereço de porta. O endereço é uma localização da memória usada pelo computador para enviar dados ao dispositivo e onde o dispositivo envia dados ao computador. Ao contrários da IRQ e DMA, o dispositivo pode usar mais de uma porta de Entrada/Saída ou uma faixa de endereços. Por exemplo, uma placa de som padrão usa as portas 0x220, 0x330 e 0x388, respectivamente audio digital, midi e opl3.</p>

<p>As placas de rede normalmente transferem grandes quantidades de dados, assim ocupam uma faixa de endereços. Uma NE2000, por exemplo, ocupa a faixa de endereços 0x260 a 0x27F (0x260-0x27F). O tamanho da faixa de endereços varia de acordo com o tipo de dispositivo.</p>

<p>Os endereços de I/O em uso no sistema podem ser visualizados com o comando cat /proc/ioports.</p>

<p>Endereços das portas de entrada/saída não podem ser compartilhados</p>

### Inspeção de dispositivos no Linux

<p>Depois que os dispositivos são identificados corretamente, cabe ao sistema operacional associar os componentes de software correspondentes exigidos por eles. Quando um recurso de hardware não está funcionando como esperado, é importante identificar onde exatamente o problema está acontecendo. Quando o hardware não é detectado pelo sistema operacional, uma placa por exemplo, é mais provável que a placa - ou a porta à qual está conectada - esteja com defeito. Quando a parte do hardware é detectada corretamente, mas ainda não funciona corretamente, pode haver um problema no lado do sistema operacional. Portanto, uma das primeiras etapas ao lidar com problemas relacionados a hardware é verificar se o sistema operacional está detectando corretamente o dispositivo. Existem duas maneiras básicas de identificar recursos de hardware em um sistema Linux: usar comandos especializados ou ler arquivos específicos em sistemas de arquivos especiais.</p>

### Comandos para inspeção
<p>Os dois comandos essenciais para identificar dispositivos conectados em um sistema Linux são:</p>

<b>lspci</b>
<p>Mostra todos os dispositivos atualmente conectados ao barramento PCI (<i>Peripheral Component Interconnect</i>). Os dispositivos PCI podem ser um componente conectado à placa-mãe, como um controlador de disco ou uma placa de expansão instalada em um slot PCI, como uma placa de vídeo externa.</p>
<img src="https://github.com/avellar1975/LPI/blob/master/img/101-lspci.png">
<b>lsusb</b>
<p>Lista dispositivos USB (Universal Serial Bus) atualmente conectados à máquina. Embora existam dispositivos USB para quase qualquer finalidade imaginável, a interface USB é amplamente usada para conectar dispositivos de entrada - teclados, dispositivos apontadores - e mídias de armazenamento removíveis.</p>
<img src="https://github.com/avellar1975/LPI/blob/master/img/101-lsusb.png">

<p>A saída dos comandos <kbd>lspci</kbd> e <kbd>lsusb</kbd> consiste em uma lista de todos os dispositivos PCI e USB identificados pelo sistema operacional. No entanto, o dispositivo pode não estar totalmente operacional ainda, porque cada parte do hardware requer um componente de software para controlar o dispositivo correspondente. Esse componente de software é chamado de módulo do kernel e pode fazer parte do kernel oficial do Linux ou ser adicionado separadamente de outras fontes.</p>

<p>Os módulos do kernel Linux relacionados a dispositivos de hardware também são chamados de drivers, como em outros sistemas operacionais. Os drivers para Linux, no entanto, nem sempre são fornecidos pelo fabricante do dispositivo. Enquanto alguns fabricantes fornecem seus próprios drivers binários para serem instalados separadamente, muitos drivers são criados por desenvolvedores independentes. Historicamente, partes que funcionam no Windows, por exemplo, podem não ter um módulo de kernel equivalente para Linux. Atualmente, os sistemas operacionais baseados em Linux têm um forte suporte de hardware e a maioria dos dispositivos funciona sem esforço.</p>

<p>Os comandos diretamente relacionados ao hardware geralmente exigem privilégios de root para serem executados ou mostrarão apenas informações limitadas quando executados por um usuário normal; portanto, pode ser necessário fazer login como root ou executar o comando com <kbd>sudo</kbd>.</p> 

<p>A saída desses comandos pode ter dezenas de linhas, portanto, os exemplos anteriores e seguintes contêm apenas as seções de interesse. Os números hexadecimais no início de cada linha são o endereço exclusivo do dispositivo PCI correspondente. O comando lspci mostra mais detalhes sobre um dispositivo específico se seu endereço for fornecido com a opção <kbd>-s</kbd>, acompanhada pela opção <kbd>-v</kbd>: </p>

<img src="https://github.com/avellar1975/LPI/blob/master/img/101-lspci-v.png">

A seguir, é apresentada uma lista parcial dos arquivos, termos e utilitários usados:
* /sys/
* /proc/
* /dev/
* modprobe
* lsmod
* lspci
* lsusb

### Sysfs é montado sob o ponto de montagem /sys
<p>Sistema de arquivos do kernel. Este diretório não existe em seu disco rígido, ele é colocado lá pelo kernel e usado por diversos programas que fazem sua leitura, verificam configurações do sistema ou modificar o funcionamento de dispositivos do sistema através da alteração em seus arquivos.</p>
<img src="https://github.com/avellar1975/LPI/blob/master/img/101-1-sys.png">

### Sysctl vs Sysfs
<p>O sysfs fornece funcionalidade similar ao mecanismo do sysctl encontrado em sistemas operacionais BSD, com a diferença que o sysfs é implementado como um sistema de arquivos virtual em vez de ser um mecanismo de núcleo de propósito embutido, e assim, no Linux, os parâmetros de configuração do sysctl são disponibilizados em <kbd>/proc/sys/</kbd> como parte do procfs, não do sysfs que é montado em <kbd>/sys/</kbd>.

### Filesystem e Device File
### Ferramentas e Utilitários

## 101.2 Boot do Sistema
### System V
### Systemd e Upstart