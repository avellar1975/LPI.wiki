<img src="https://github.com/avellar1975/LPI/blob/master/img/pinguim-07.png">

# [101.1 Determinar e definir as configurações de hardware](https://github.com/avellar1975/LPI/wiki/101.1-Determinar-e-definir-as-configura%C3%A7%C3%B5es-de-hardware)
Peso: 2

## Key knowledge areas
* Enable and disable integrated peripherals.
* Differentiate between the various types of mass storage devices.
* Determine hardware resources for devices.
* Tools and utilities to list various hardware information (e.g. lsusb, lspci, etc.).
* Tools and utilities to manipulate USB devices.
* Conceptual understanding of sysfs, udev and dbus.

## Partial list of the used files, terms and utilities
``/sys/``
``/proc/``
``/dev/``
``modprobe``
``lsmod``
``lspci``
``lsusb``

# 101.2 Boot the system
Peso: 3

## Key knowledge areas
Provide common commands to the boot loader and options to the kernel at boot time.
Demonstrate knowledge of the boot sequence from BIOS/UEFI to boot completion.
Understanding of SysVinit and systemd.
Awareness of Upstart.
Check boot events in the log files.

## Partial list of the used files, terms and utilities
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

# 101.3 Change runlevels / boot targets and shutdown or reboot system
Peso: 3

## Key knowledge areas
* Set the default runlevel or boot target.
* Change between runlevels / boot targets including single user mode.
* Shutdown and reboot from the command line.
* Alert users before switching runlevels / boot targets or other major system events.
* Properly terminate processes.
* Awareness of acpid.

## Partial list of the used files, terms and utilities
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

