
La estructura de archivos de Arch Linux sigue la especificación de systemd.

## `/boot`
### `/boot/amd-ucode.img/intel-ucode.img`
Son las actualizaciones de microcódigo del procesador proporcionadas por los paquetes oficiales `amd-ucode` e `intel-ucode`.
### `/boot/EFI/`
### `/boot/loader/`
Es la carpeta estándar utilizada por systemd-boot para guardar su configuración (`loader.conf`) y las entradas de arranque (`entries/`).

## Unix System Resources`/usr`
`/bin` y `/sbin` son enlaces simbólicos que apuntan a `/usr/bin`.
`/lib` y `/lib64` son enlaces simbólicos que apuntan a `/usr/lib`.
## `/boot`
## Cambios en puntos de montaje y memoria temporal
El estándar clásico usaba carpetas físicas en el disco raíz para montar dispositivos y guardar estados en ejecución.
Arch Linux delega esto a sistemas de archivos virtuales en RAM.
## `/run/media/`
La estructura de archivos tradicional usa `/media` para montar memorias USB o discos externos automáticamente. Arch usa herramientas modernas como `udisks` montan los dispositivos en `/run/media/`
## `/run`
Todo el estado en tiempo de ejecución (PIDs, sockets) vive en `/run` (montado en memoria `tmpfs`), dejando a `/var/run` como enlace simbólico para mantener compatibilidad con programas antiguos.
### `/tmp` en memoria RAM
A diferencia del estándar donde `/tmp` escribía en el disco duro, `/tmp` esta montado por defecto como `tmpfs` (en RAM), por lo que su contenido desaparece al iniciar.