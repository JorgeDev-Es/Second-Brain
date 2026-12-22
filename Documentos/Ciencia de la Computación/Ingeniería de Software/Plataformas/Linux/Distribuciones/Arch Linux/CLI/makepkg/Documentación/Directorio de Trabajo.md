# Di
### Qué `PWD` te encuentras en cada etapa

- **Antes de entrar a funciones (`prepare`, `build`, `package`, `check`):** `makepkg` parte del directorio donde vive el `PKGBUILD` (`$startdir`) para descargar/verificar fuentes y crear `src/` y `pkg/`.
    
- **`prepare()`:** arranca en **`$srcdir`** (si no existe, lo crea). Si tu fuente es un repo Git o tarball, tú haces `cd "$srcdir/nombre"` (o aplicas parches ahí).
    
- **`build()`:** también arranca en **`$srcdir`** — **no** conserva el `cd` que hayas hecho dentro de `prepare()` porque cada función corre en su propio subshell.
    
- **`package()`:** también arranca en **`$srcdir`**, **no** en `$pkgdir`. Tú escribes hacia `"$pkgdir/..."` usando rutas relativas a `$srcdir` (o absolutas con `$srcdir`/`$pkgdir`).
    
- **`pkgver()`:** se ejecuta en el contexto del código fuente (en fuentes VCS suele situarse en el directorio del repo clonado dentro de `$srcdir`).
    

### Por qué esto importa en tu fork (y cómo evitar bugs)

1. **No confíes en un `cd` de una función anterior:** si en `prepare()` hiciste `cd files`, en `build()` volverás a estar en `$srcdir`.
    
2. **Usa rutas explícitas con `$srcdir` o `$startdir`:** en `package()`, en vez de asumir dónde quedaste, haz `cd "$srcdir"` o usa `"$srcdir/..."` / `"$pkgdir/..."`.
    
3. **Cuidado con `cd` fallidos:** si un `PKGBUILD` hace `cd algo` sin `|| exit 1` (o sin `set -e` / `makepkg` abortando), un fallo silencioso puede dejarte en el `PWD` equivocado y hacer que un `rm -rf` o `cp` toque lo que no debe.