# Divisor de ROMs

GitHub no acepta archivos de más de 100 MB. Esta herramienta corta las ROMs
grandes en partes de 90 MB que después `index.html` vuelve a unir al jugar.

1. Copiá tus juegos (`.chd` o `.cdi`) a esta carpeta.
2. Abrí `divisor.exe`.
3. Copiá todo lo que aparece en `divididos/` a `roms/dreamcast/`.
4. Agregá el juego a `games.json` con la cantidad de partes
   (ver `roms/README.md`). El menú lo muestra como un solo juego.

Si Windows bloquea `divisor.exe` (Control inteligente de aplicaciones), en
`roms/README.md` hay un comando de PowerShell que hace lo mismo.

Las ROMs que ya pesan menos de 100 MB se copian enteras, sin dividir.

Las ROMs y la carpeta `divididos/` están en `.gitignore`, así que no se suben
por error desde acá.

Si modificás `Divisor.cs`, ejecutá `compilar.bat` para regenerar el `.exe`.
