# Scripts PKGBUILD
## Qué son los scripts PKGBUILD?
Un PKGBUILD es un script de bash que descarga, compila y empaqueta software en Arch Linux mediante [[Documentos/Ciencia de la Computación/Ingeniería de Software/Plataformas/Linux/Distribuciones/Arch Linux/CLI/makepkg/makepkg|makepkg]], generando un paquete instalable por [[Documentos/Ciencia de la Computación/Ingeniería de Software/Plataformas/Linux/Distribuciones/Arch Linux/CLI/pacman/pacman|pacman]].
## Compilación
### `prepare()`
### `build()`
### `check()`
### `package()`


### `src/`
Es el directorio de trabajo donde ocurre todo el proceso de construcción antes de empaquetar:
- Descarga y extracción: makepkg enlaza o descomprime aquí los archivos definidos en `source=()`.
- `prepare()`, `build()` y `check()`