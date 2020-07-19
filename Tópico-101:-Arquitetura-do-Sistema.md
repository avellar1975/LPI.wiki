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

### Inspeção de dispositivos no Linux

<p>Depois que os dispositivos são identificados corretamente, cabe ao sistema operacional associar os componentes de software correspondentes exigidos por eles. Quando um recurso de hardware não está funcionando como esperado, é importante identificar onde exatamente o problema está acontecendo. Quando o hardware não é detectado pelo sistema operacional, uma placa por exemplo, é mais provável que a placa - ou a porta à qual está conectada - esteja com defeito. Quando a parte do hardware é detectada corretamente, mas ainda não funciona corretamente, pode haver um problema no lado do sistema operacional. Portanto, uma das primeiras etapas ao lidar com problemas relacionados a hardware é verificar se o sistema operacional está detectando corretamente o dispositivo. Existem duas maneiras básicas de identificar recursos de hardware em um sistema Linux: usar comandos especializados ou ler arquivos específicos em sistemas de arquivos especiais.</p>

A seguir, é apresentada uma lista parcial dos arquivos, termos e utilitários usados:
* /sys/
* /proc/
* /dev/
* modprobe
* lsmod
* lspci
* lsusb

### /sys/
<p>Sistema de arquivos do kernel. Este diretório não existe em seu disco rígido, ele é colocado lá pelo kernel e usado por diversos programas que fazem sua leitura, verificam configurações do sistema ou modificar o funcionamento de dispositivos do sistema através da alteração em seus arquivos.</p>
<img src="https://github.com/avellar1975/LPI/blob/master/img/101-1-sys.png">