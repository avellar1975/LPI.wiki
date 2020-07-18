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