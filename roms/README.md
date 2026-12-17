# Cómo agregar juegos

Esta versión solo tiene Dreamcast. Poné los juegos en `roms/dreamcast/`:

- Archivos `.chd` o `.cdi`. Los `.gdi` y bin/cue traen varias pistas sueltas:
  convertilos a `.chd` con `chdman` de MAME (ocupan mucho menos):
  ```
  chdman createcd -i "Juego.cue" -o "Juego.chd"
  ```

### BIOS de Dreamcast (opcional)

Sin BIOS, Flycast usa una BIOS emulada y la mayoría de los juegos arrancan
igual. Si tenés la de tu consola, poné `dc_boot.bin` y `dc_flash.bin` sueltos
(sin zip) en `data/bios/` y se usa sola.

### Registrar el juego en `games.json`

El menú de `index.html` se arma con `games.json` (en la raíz del proyecto).
Al agregar o quitar un juego, editalo a mano. Cada juego es
`{"file": "<nombre del archivo>", "parts": <cantidad de partes>}`:

```json
{"dreamcast":[{"file":"cd1.chd","parts":7}]}
```

- `parts: 1` → el archivo está entero (`roms/dreamcast/cd1.chd`).
- `parts: 7` → está cortado en `cd1.chd.001` … `cd1.chd.007`.

El nombre del archivo (sin la extensión) es exactamente el nombre que se
muestra en el menú, así que nombralo como quieras verlo.

## Límite de tamaño

GitHub rechaza archivos de más de 100 MB, y casi todos los juegos de Dreamcast
pesan más. Cortalos en partes de 90 MB: `Juego.chd.001`, `Juego.chd.002`, ...
y copialas tal cual a `roms/dreamcast/`. El menú las muestra como un solo juego;
al elegirlo, el navegador descarga cada parte (con barra de progreso), las une
en memoria y recién ahí arranca el emulador.

Para cortar: `divisor/divisor.exe` (ver `divisor/README.md`). Si Windows lo
bloquea, este comando de PowerShell hace lo mismo (cambiá la ruta del juego):

```powershell
$src="Juego.chd"; $part=90MB; $buf=New-Object byte[] 1MB
$in=[IO.File]::OpenRead($src); $n=[math]::Ceiling($in.Length/$part)
for($i=1;$i -le $n;$i++){ $out=[IO.File]::Create(("{0}.{1:D3}" -f $src,$i))
  $rest=[math]::Min($part,$in.Length-$in.Position)
  while($rest -gt 0){ $r=$in.Read($buf,0,[math]::Min($buf.Length,$rest)); $out.Write($buf,0,$r); $rest-=$r }
  $out.Dispose() }
$in.Dispose()
```

Ojo: todo el sitio de GitHub Pages tiene un límite recomendado de 1 GB en
total. Un juego de Dreamcast en `.chd` ocupa entre 300 y 600 MB, así que caben
uno o dos.
