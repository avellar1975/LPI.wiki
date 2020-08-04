<img src="https://github.com/avellar1975/LPI/blob/master/img/pinguim-07.png">

# [101.1 Determinar e definir as configurações de hardware](https://github.com/avellar1975/LPI/wiki/101.1-Determinar-e-definir-as-configura%C3%A7%C3%B5es-de-hardware)
Peso: 2

## Principais áreas de conhecimento
* Ativar e desativar periféricos integrados.
* Diferenciar entre os vários tipos de dispositivos de armazenamento.
* Determinar recursos de hardware para dispositivos.
* Ferramentas e utilitários para listar várias informações de hardware (por exemplo, lsusb, lspci, etc.).
* Ferramentas e utilitários para manipular dispositivos USB.
* Compreensão conceitual de sysfs, udev e dbus.

## Lista parcial dos arquivos, termos e utilitários usados
``/sys/``
``/proc/``
``/dev/``
``modprobe``
``lsmod``
``lspci``
``lsusb``

# 101.2 Inicialização do Sistema
Peso: 3

## Principais áreas de conhecimento
* Forneçer comandos comuns para o carregador de inicialização e opções para o kernel no momento da inicialização.
* Demonstrar conhecimento da sequência de inicialização do BIOS / UEFI para concluir a inicialização.
* Entendimento de SysVinit e systemd
* Conhecimento de Upstart
* Verifique os eventos de inicialização nos arquivos de log.

## Lista parcial dos arquivos, termos e utilitários usados
`dmesg`
`journalctl`
`BIOS`
`UEFI`
`bootloader`
`kernel`
`initramfs`
`init`
`SysVinit`
`systemd`

# 101.3 Alterar níveis de execução / metas de inicialização e desligamento ou reinicialização do sistema
Peso: 3

## Principais áreas de conhecimento
* Definir o nível de execução padrão ou o destino de inicialização
* Alterar entre níveis de execução / destinos de inicialização, incluindo o modo de usuário único
* Desligar e reiniciar a partir da linha de comando
* Notificar os usuários antes de alternar os níveis de execução / destinos de inicialização ou outros eventos importantes do sistema
* Encerrar adequadamente os processos
* Conhecimento de acpid.

## Lista parcial dos arquivos, termos e utilitários usados
```/etc/inittab```
```shutdown```
```init```
```/etc/init.d/```
```telinit```
```systemd```
```systemctl```
```/etc/systemd/```
```/usr/lib/systemd/```
```wall```

