# Resumen: soporte de Dreamcast (flycast-wasm)

Fecha: 17 de diciembre de 2026

## Objetivo

Agregar Dreamcast al sitio, que usa **EmulatorJS 4.2.3** y se publica en
GitHub Pages. EmulatorJS no trae ningún núcleo de Dreamcast ni de PS2, así que
se usó **flycast-wasm v1.0** (https://github.com/nasomers/flycast-wasm), que es
Flycast compilado a WebAssembly.

## Estado actual

**Arranca.** Code Veronica corre en el navegador después de corregir cuatro
problemas (ver "Errores" más abajo; la causa principal es el número 5). Falta
confirmar a simple vista cómo se ve y cómo va de rendimiento.

## Cambios en el proyecto

| Archivo | Cambio |
|---|---|
| `data/cores/flycast-wasm.data` | **Nuevo.** Zip con `flycast_libretro.js`, `flycast_libretro.wasm`, `core.json` y `license.txt` (GPLv2). Es el formato que usa EmulatorJS para todos sus núcleos. |
| `data/cores/reports/flycast.json` | **Nuevo.** Hace falta para que el navegador guarde el núcleo en caché. Si cambia el núcleo, hay que cambiar `buildStart` para que se descargue de nuevo. |
| `data/src/emulator.js` y `data/emulator.min.js` | Se registró la consola `dreamcast: ["flycast"]`. `flycast` se agregó a `requiresWebGL2`, porque si no EmulatorJS busca un archivo `-legacy` que no existe. Se agregó `moveDreamcastBios()`, que copia la BIOS a `/dc/`, donde la busca Flycast. |
| `index.html` | Sección "Dreamcast" en el menú y opciones recomendadas por el autor (640x480, salto de frames). Si existe `data/bios/dc_boot.bin` se usa la BIOS real (sueltos, sin zip); si no, la BIOS emulada (HLE). Botones de Dreamcast para combos y turbo (sin probar). |
| `data/bios/dc_boot.bin`, `dc_flash.bin` | BIOS de Dreamcast (estaban en `data/cores/`). |
| `data/src/GameManager.js` y `data/emulator.min.js` | Corrección de `loadExternalFiles`, que escribía archivos vacíos. |
| `games.json` | Lista de juegos del menú, escrita a mano (antes la generaba un workflow de GitHub Actions, que se quitó). |
| `roms/dreamcast/` | Carpeta nueva. |
| `roms/README.md` | Instrucciones para Dreamcast, su BIOS opcional y cómo registrar juegos en `games.json`. |

Durante el desarrollo se usaron un workflow de GitHub Actions y un servidor local
de prueba (`probar-local`). En esta versión se quitaron: es un proyecto estático
listo para subir por primera vez. Solo hace falta servirlo desde cualquier
servidor web (por ejemplo GitHub Pages "desde la rama"), con `index.html` y
`games.json` en la raíz.

## Juego de prueba: Resident Evil Code Veronica

- El juego venía en bin/cue: 3 pistas `.bin` (la más grande de 1,1 GB) y un `.cue`.
  Así no sirve, porque EmulatorJS carga un solo archivo por juego.
- Se convirtió a CHD con el `chdman` de MAME:
  ```
  D:\MAME\chdman.exe createcd -i "Resident Evil - Code - Veronica (USA) (Disc 1).cue" -o "Resident Evil Code Veronica (Disc 1).chd"
  ```
- Resultado: `roms/dreamcast/Resident Evil Code Veronica (Disc 1).chd`, de **564 MB**.
  Se comprobó que se creó en formato GD-ROM (metadatos `CHGD`).
- **Pendiente:** el bin/cue original sigue en `roms/dreamcast/`. Hay que sacarlo
  antes de hacer push, porque GitHub rechaza archivos de más de 100 MB.

## Errores encontrados

Se reprodujeron con Edge en modo headless contra el servidor local, leyendo la
consola del navegador.

### 1. `Failed to start game`: resuelto con un parche

```
RuntimeError: Aborted(missing function: zip_source_buffer_create)
```

La release v1.0 se compiló sin varias librerías. Emscripten dejó 34 funciones
"vacías" que abortan si se llaman: `zip_*`, `chdstream_*`, `elf_*` y `UPNP*`.
Flycast llama a `zip_source_buffer_create` al cargar el juego.

**Parche aplicado** en el `flycast_libretro.js` empaquetado: cada
`abort("missing function: X")` se reemplazó por un aviso en la consola y
`return 0`, que significa "no disponible". Con esto el juego carga y llega a arrancar.

### 2. `null function` en el primer frame: sin resolver

```
RuntimeError: null function
    at wasm-function[7072]
    at wasm-function[6760]
    at wasm-function[3530]
    at MainLoop_runner
```

- Ocurre en la primera iteración del bucle principal, **antes** de que el JIT
  compile ningún bloque. Se probó con los mensajes del JIT activados y no salió
  ninguno.
- El `.wasm` no trae nombres de funciones, así que no se puede saber qué puntero
  está vacío.
- También aparece `WebGL: INVALID_ENUM: getParameter: invalid parameter name`
  justo antes. No se sabe si tiene relación.
- Otro usuario reportó **exactamente estos dos errores** con la misma v1.0 y
  EmulatorJS 4.2.3 en el issue #3 del repositorio (13 de octubre de 2026), y el
  autor no ha respondido. El autor dice que el núcleo funciona en un frontend
  "estilo EmulatorJS", así que probablemente usa una versión del emulador
  distinta de la 4.2.3.

### 3. La BIOS llegaba vacía: resuelto

- La BIOS (`dc_boot.bin` y `dc_flash.bin`) va **suelta** en `data/bios/`, sin
  zip, porque el núcleo no trae soporte de zip. `index.html` la carga con
  `EJS_externalFiles` en `/dc/` y `/system/dc/`, y pone `reicast_hle_bios` en
  `disabled` si encuentra `dc_boot.bin`.
- EmulatorJS 4.2.3 tiene un fallo: `loadExternalFiles` escribía el `ArrayBuffer`
  crudo y los archivos quedaban de **0 bytes**. Se corrigió con
  `new Uint8Array(...)` en `data/src/GameManager.js` y `data/emulator.min.js`.
  Comprobado: ahora llegan con 2.097.152 y 131.072 bytes.
- Con la BIOS real, Flycast ya no llama a las funciones de zip. Esas llamadas
  venían de intentar leer la BIOS vacía. Pero **el error `null function` sigue
  igual**, así que no lo causaban ni los zips ni la falta de BIOS.

### 4. Prueba solo con la BIOS, sin juego

Se arrancó el núcleo con la BIOS real y **sin pasarle ningún juego**, para que
Flycast mostrara solo el menú de la consola. Resultado: el mismo
`RuntimeError: null function`, en las mismas funciones (`wasm-function[7072]`,
`[6760]`, `[3530]`), y la pantalla queda en negro.

**Conclusión:** el fallo no depende del juego, del formato CHD, de los zips ni
de la BIOS. Es una incompatibilidad entre el núcleo flycast-wasm v1.0 y
EmulatorJS 4.2.3 (o un fallo del propio binario).

### 5. Causa real del `null function`: `GL_EXTENSIONS`: resuelto

Pasos del diagnóstico:

1. **Nombres de las funciones.** El `.wasm` no trae tabla de nombres. Con un
   lector propio del formato wasm se vio lo siguiente:
   - `wasm-function[3530]` es `dynCall_v`, el puente del bucle principal.
   - `[6760]` es el bucle principal de RetroArch.
   - `[7072]` hace `ctx_driver->check_window(...)`, la función que comprueba si
     la ventana de video sigue viva. El puntero era null porque el video nunca
     se inició.
2. **Registro de RetroArch** (modo debug, `EJS_DEBUG_XX`):
   ```
   [ERROR] [GL] GL: Invalid enum.
   [ERROR] [Video] Cannot open video driver. Exiting...
   [ERROR] Fatal error received in: "video_driver_init_internal()"
   ```
3. **Parámetro culpable.** Se interceptó `getParameter` de WebGL y apareció
   `0x1F03` (`GL_EXTENSIONS`). Es la forma de pedir las extensiones en OpenGL
   de escritorio y WebGL no la admite. El error INVALID_ENUM queda marcado,
   RetroArch lo detecta al iniciar el video y aborta.

**Arreglo:** `arreglarWebGLParaFlycast()` en `index.html`, que solo se activa
al abrir un juego de Dreamcast. Responde a `getParameter(GL_EXTENSIONS)` con
la lista real (`getSupportedExtensions()`), como haría OpenGL ES.

**Resultado:** Code Veronica arranca. Flycast lee el CHD (`Game ID is [T1204N]`),
inicia su render (`OpenGL ES version 3.0`, `glBlitFramebuffer test successful`)
y corre sin errores fatales. Quedan avisos `enable: invalid capability`, que
son funciones de OpenGL de escritorio que WebGL ignora y no son graves.

Notas:
- La variable `EJS_webgl2Enabled` que se sugirió no existe en EmulatorJS 4.2.3:
  no la lee ni el `emulator.min.js` original ni `loader.js`. WebGL2 ya estaba
  activo de todos modos.
- `reicast_texupscale` da "Invalid value" en el registro: este núcleo no acepta
  el valor `disabled`. No es grave.

## Qué no hace falta (comprobado)

- **Cabeceras COOP/COEP / SharedArrayBuffer:** el README del núcleo las pide,
  pero el binario no usa threads. Funciona en GitHub Pages sin ellas.
- **El núcleo sí es compatible con la interfaz de EmulatorJS:** trae
  `EJS_Runtime`, `_simulate_input`, `_save_state_info`, etc.

## Limitaciones conocidas del núcleo

- No funcionan los juegos con Windows CE (por ejemplo Sega Rally 2), por falta
  de soporte MMU en el JIT.
- Necesita WebGL2.
- Formatos recomendados: `.chd` o `.cdi`. Los `.gdi` y bin/cue tienen varios
  archivos: hay que meterlos en un `.zip`/`.7z` o convertirlos a `.chd`.

## Límites de GitHub

- Ningún archivo puede pasar de 100 MB. Los juegos de Dreamcast hay que cortarlos
  con `divisor/divisor.exe`.
- El límite recomendado de GitHub Pages es 1 GB en total. En esta versión, solo
  con Dreamcast, el emulador ocupa unos 8 MB y Code Veronica 564 MB (572 MB en total).

## Versión `ninver` (solo Dreamcast)

Copia del proyecto en `D:\nin12-main\ninver` para seguir trabajando sin tocar el
original.

- **Se borró todo lo que no es Dreamcast:** 189 núcleos (293 MB), 48 reportes y
  las ROMs de N64, SNES, DS y GBA, y la BIOS de PS1 (`scph5501.bin`). El menú
  solo tiene Dreamcast.
- **Sin nada de GitHub ni de pruebas locales:** se quitaron `.github/`
  (workflow) y `probar-local`. La lista de juegos ahora es `games.json`, escrito
  a mano.
- **Code Veronica dividido** en 7 partes: 6 de 90 MiB y una de 23,9 MB
  (renombradas a `cd1.chd.001` … `.007`; en el menú sale como **cd1**). Las partes unidas
  dan el mismo SHA-256 que el CHD original.
- `divisor.exe` ahora acepta `.chd` y `.cdi`. Ojo: al recompilarlo, Windows
  (Control inteligente de aplicaciones) bloqueó el `.exe` nuevo por no estar
  firmado. El corte se hizo con PowerShell, con el mismo formato.
- **Descarga por partes en `index.html`** (`downloadParts`): barra de progreso
  con MB, hasta 3 intentos por parte, y une todo en memoria antes de arrancar.

### Error: `NotReadableError` al unir las partes

Unir las partes en un `File`/`Blob` de 564 MB fallaba con
`NotReadableError: The requested file could not be read`. El navegador guarda
los Blobs grandes en disco y falla al leerlos de vuelta. Pasaba tanto con miles
de trozos chicos como con un único bloque.

**Arreglo:** se le pasa a EmulatorJS el `Uint8Array` directamente, sin Blob.
Con datos en memoria EmulatorJS no conoce el nombre del archivo y usa
`EJS_gameName`, así que para juegos divididos se pasa el nombre **con
extensión** (`... .chd`), para que Flycast reconozca el formato.
Probado: descarga las 7 partes, las une y el juego arranca.

Contra: el juego se descarga completo cada vez que se abre (no queda en caché).

## Pendiente

- Confirmar a simple vista la imagen, el sonido, los controles y el rendimiento.
- Opcional: comentar en el issue #3 de flycast-wasm la causa (`GL_EXTENSIONS`)
  y el arreglo, porque otro usuario tiene el mismo problema.
- Si sale una versión nueva del núcleo: reempaquetar `flycast-wasm.data`,
  cambiar `buildStart` en `reports/flycast.json` y volver a aplicar el parche del
  error 1 si sigue compilado igual.

## Otras consultas de la sesión

- **PS2 en este proyecto:** no hay núcleo. En el navegador solo hay proyectos
  experimentales (Play!.js en playjs.purei.org, TabStationToo). Para jugar en
  serio, PCSX2 de escritorio.
- **Sega incluido:** Mega Drive/Genesis, Sega CD, 32X, Master System, Game Gear,
  SG-1000 y Saturn (`yabause`). Dreamcast no venía incluido.

## Cómo deshacer los cambios

- Borrar `data/cores/flycast-wasm.data`, `data/cores/reports/flycast.json` y
  `roms/dreamcast/`.
- En `index.html`, quitar la entrada `dreamcast` de `SYSTEMS`, `DC_BIOS`,
  `DC_OPCIONES`, el bloque `if (systemId === 'dreamcast')` y `BOTONES.dreamcast`.
- En `games.json`, quitar la entrada `dreamcast`.
- En `emulator.js` y `emulator.min.js`, quitar `dreamcast: ["flycast"]`,
  `"flycast"` de `requiresWebGL2` y `moveDreamcastBios`. Hay una copia del
  `emulator.min.js` original en la carpeta temporal de la sesión
  (`C:\Users\altie\AppData\Local\Temp\claude\s\856855747705\scratchpad\emulator.min.js.bak`),
  pero esa carpeta se puede borrar sola: no hay que contar con ella.
