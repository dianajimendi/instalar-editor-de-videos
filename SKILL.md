---
name: instalar-editor-de-videos
description: >-
  Deja la computadora lista para editar video con Claude Code y Remotion, sin que la persona tenga
  que seguir el manual a mano: revisa e instala lo que falte (Git, Node.js y npm, FFmpeg, Whisper
  para transcribir y subtitular, yt-dlp para bajar referencias), prepara la carpeta del proyecto con
  sus subcarpetas "originales", "assets" y "exportados", instala la skill remotion-best-practices
  y la skill watch (para que Claude "vea" videos de referencia desde un link de YouTube, TikTok,
  Instagram o Pinterest), crea la primera composición de prueba ("Mi primer proyecto"), la abre en Remotion Studio y la
  exporta a MP4 para comprobar que todo funciona de punta a punta. También sirve para retomar un
  proyecto otro día y para arreglar un error de instalación. Funciona en Mac y en Windows, y se
  puede correr varias veces: lo que ya funciona no se toca. Úsala SIEMPRE que alguien diga "instala
  todo", "prepara mi computadora para editar videos", "haz la instalación de la clase 4", "configura
  el editor de videos", "no tengo Node / Git / FFmpeg / Whisper", "instala Remotion", "instala la
  skill de Remotion", "instala la skill watch", "Claude no puede ver mi link de referencia", "crea mi primer proyecto de Remotion", "quiero retomar mi proyecto", "no me
  abre el localhost", "no me exporta el video" o pegue un error de la instalación, aunque no nombre
  la skill.
---

# Instalar el editor de videos (Claude Code + Remotion)

Esta skill hace por la persona los pasos 2 al 9 del manual "Cómo convertir tu Claude en tu editor
de vídeos profesional", y además deja listas las herramientas de video que se usan al editar de
verdad (FFmpeg, Whisper y yt-dlp). El paso 1 (bajar la app de Claude e iniciar sesión con un plan
Pro o superior) ya está hecho si esta skill está corriendo.

La persona probablemente no es técnica y puede estar nerviosa. Habla en español claro, sin jerga,
y cuando uses una palabra técnica explícala en media frase ("Node.js, el programa que permite que
Remotion funcione").

## Reglas de trabajo

- **Mirar antes de tocar.** Primero revisa qué hay; instala solo lo que falta. Si algo ya
  funciona, no lo actualices ni lo reemplaces: correr la skill dos veces no puede romper nada.
- **Un paso a la vez, y comprueba que salió bien** antes de seguir. Un fallo silencioso parece
  éxito y luego cuesta mucho encontrarlo.
- **No toques archivos que ya existan en la carpeta** (videos, proyectos anteriores). Crea, no
  borres.
- **Nunca pidas desactivar el antivirus** ni agregar excepciones. Si algo se bloquea, busca otro
  camino (otro instalador, la página oficial).
- **No escribas contraseñas por la persona.** Si un instalador pide la contraseña de la
  computadora, dile que es normal y que la escriba ella en la ventana que aparece.
- **Antes de descargar algo**, di qué es, de dónde viene (página oficial), para qué sirve y cuánto
  pesa si es grande (el modelo de Whisper pesa ~1.5 GB).
- **Descargas largas en segundo plano.** Lo que tarde más de un par de minutos (modelo de Whisper,
  `brew install ffmpeg`) córrelo en segundo plano y avanza con otra fase mientras tanto.
- Si un paso falla, di qué falló, qué significa y qué vas a intentar. Usa el "Modo error" de abajo.

## Fase 0 · Revisar el equipo

Averigua sistema, arquitectura y qué está instalado. No instales nada todavía.

Mac (Terminal / bash):
```bash
sw_vers -productVersion; uname -m
for c in brew git node npm python3 ffmpeg ffprobe yt-dlp whisper-cli; do
  printf "%-12s" "$c:"; command -v $c >/dev/null && echo "listo" || echo "falta"
done
ls -lh ~/.whisper-cpp/ggml-*.bin 2>/dev/null || echo "modelo whisper: falta"
test -f ~/.claude/skills/remotion-best-practices/SKILL.md && echo "skill remotion: listo" || echo "skill remotion: falta"
test -f ~/.claude/skills/watch/SKILL.md && echo "skill watch: listo" || echo "skill watch: falta"
pwd
```

Windows (PowerShell):
```powershell
[System.Environment]::OSVersion.VersionString; $env:PROCESSOR_ARCHITECTURE
foreach ($c in "winget","git","node","npm","python","ffmpeg","ffprobe","yt-dlp") {
  "{0,-12} {1}" -f "${c}:", $(if (Get-Command $c -ErrorAction SilentlyContinue) {"listo"} else {"falta"})
}
"whisper-cli: " + $(if (Test-Path "$HOME\.whisper-cpp\bin\whisper-cli.exe") {"listo"} else {"falta"})
Get-ChildItem "$HOME\.whisper-cpp\ggml-*.bin" -ErrorAction SilentlyContinue
"skill remotion: " + $(if (Test-Path "$HOME\.claude\skills\remotion-best-practices\SKILL.md") {"listo"} else {"falta"})
"skill watch: " + $(if (Test-Path "$HOME\.claude\skills\watch\SKILL.md") {"listo"} else {"falta"})
Get-Location
```

Cuidado en Mac: `git --version` sin Git instalado puede abrir sola una ventana para instalar las
"herramientas de línea de comandos". Si pasa, avísale a la persona que la acepte (es el instalador
oficial de Apple) y espera a que termine.

Muestra una tabla corta: Elemento | Para qué sirve | Estado (listo / falta). Luego sigue solo con
lo que falta.

## Fase 1 · Homebrew (solo Mac, si falta)

Homebrew es el "instalador de programas" de Mac: con él, FFmpeg, Whisper y yt-dlp se instalan con
una línea cada uno. En Windows no hace falta (se usa winget, que ya viene con Windows).

Su instalador pide la contraseña de la computadora dentro de la terminal, y eso Claude no lo puede
escribir. Por eso lo corre la persona:

1. Abrir la app **Terminal** (Cmd + Espacio → escribir "Terminal" → Enter).
2. Pegar el comando oficial de https://brew.sh y pulsar Enter:
   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```
3. Escribir su contraseña cuando la pida (no se ven las letras al escribir; es normal) y pulsar
   Enter cuando diga "Press RETURN".
4. Al terminar, el instalador muestra 2 o 3 líneas bajo **"Next steps"** que empiezan con `echo` o
   `eval`. Hay que copiarlas y pegarlas en la misma Terminal. Si no lo hace, después `brew` no se
   encuentra.
5. Avisarte con "listo".

Comprueba con `/opt/homebrew/bin/brew --version` (Apple Silicon) o `/usr/local/bin/brew --version`
(Intel). Si esta sesión todavía no ve `brew`, usa la ruta completa en los comandos siguientes.

Si la persona no quiere o no puede instalar Homebrew, sigue igual: cada fase tiene su camino
"sin Homebrew".

## Fase 2 · Git (si falta)

Git permite instalar skills y bajar sistemas ya hechos dentro de Claude.

- **Mac con Homebrew:** `brew install git`.
- **Mac sin Homebrew:** `xcode-select --install`. Abre una ventana de Apple: la persona pulsa
  "Instalar" y espera.
- **Windows:** `winget install --id Git.Git -e --source winget --accept-package-agreements --accept-source-agreements`.
  Si no hay winget, dale el enlace https://git-scm.com/install/ y que ejecute el instalador de
  Windows con las opciones por defecto.

Comprueba con `git --version`.

## Fase 3 · Node.js y npm (si faltan)

Node.js es lo que hace funcionar Remotion (y webs y apps). npm viene incluido.

- **Mac con Homebrew:** `brew install node`.
- **Mac sin Homebrew:** usa el instalador oficial `.pkg` de la versión LTS (estable). Averigua la
  versión LTS más reciente en https://nodejs.org/dist/index.json (la primera entrada con `lts`
  distinto de `false`), descarga `https://nodejs.org/dist/vX.Y.Z/node-vX.Y.Z.pkg` a la carpeta de
  Descargas y ábrelo con `open`. El `.pkg` sirve para Apple Silicon (arm64) y para Intel (x86_64).
  La persona pulsa "Continuar / Siguiente" hasta el final y escribe su contraseña cuando la pida.
- **Windows:** `winget install --id OpenJS.NodeJS.LTS -e --source winget --accept-package-agreements --accept-source-agreements`.
  Sin winget: https://nodejs.org/ → Descargar → instalador de Windows (x64 casi siempre; ARM64
  solo si `PROCESSOR_ARCHITECTURE` dice ARM64).

Comprueba con `node -v` y `npm -v`. Si el instalador terminó pero el comando sigue sin
encontrarse, es porque esta sesión arrancó antes de instalar: en Mac prueba con la ruta completa
(`/usr/local/bin/node -v` u `/opt/homebrew/bin/node -v`); en Windows ver "La sesión no ve lo
recién instalado" en el Modo error.

## Fase 4 · Herramientas de video (si faltan)

Tres programas que Claude usa por detrás al editar:

- **FFmpeg**: corta, une y convierte audio y video; también saca el audio para transcribirlo.
- **Whisper** (whisper.cpp): escucha el video y escribe lo que se dice con el tiempo exacto de cada
  palabra. Con eso se hacen los subtítulos y se quitan silencios y errores. Funciona en la propia
  computadora, sin subir el video a ningún lado.
- **yt-dlp**: baja videos de referencia (YouTube, Instagram, Pinterest…) para analizarlos.

### 4a · FFmpeg

- **Mac con Homebrew:** `brew install ffmpeg` (tarda unos minutos; en segundo plano).
- **Windows:** `winget install --id Gyan.FFmpeg -e --source winget --accept-package-agreements --accept-source-agreements`.
- **Mac sin Homebrew:** Remotion trae su propio FFmpeg. Después de la Fase 7 se puede usar como
  `npx remotion ffmpeg …` y `npx remotion ffprobe …` dentro del proyecto. Explícale a la persona
  que funciona para lo básico, pero que con Homebrew queda la versión completa.

Comprueba con `ffmpeg -version | head -1` y `ffprobe -version | head -1`.

### 4b · yt-dlp

- **Mac con Homebrew:** `brew install yt-dlp`.
- **Windows:** `winget install --id yt-dlp.yt-dlp -e --source winget --accept-package-agreements --accept-source-agreements`.
- **Mac sin Homebrew:** baja el programa oficial a una carpeta propia (no pide contraseña):
  ```bash
  mkdir -p ~/.local/bin
  curl -L -o ~/.local/bin/yt-dlp https://github.com/yt-dlp/yt-dlp/releases/latest/download/yt-dlp_macos
  chmod +x ~/.local/bin/yt-dlp
  grep -q '.local/bin' ~/.zshrc 2>/dev/null || echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
  ```

Comprueba con `yt-dlp --version`.

### 4c · Whisper (programa + modelo)

Son dos piezas: el **programa** (`whisper-cli`) y el **modelo** (el "cerebro" que reconoce el
idioma, un archivo de ~1.5 GB). Ambos se guardan en la carpeta `~/.whisper-cpp` de la persona, así
cualquier proyecto los encuentra.

**Programa:**
- **Mac con Homebrew:** `brew install whisper-cpp` (trae `whisper-cli`).
- **Mac sin Homebrew:** se compila desde el código oficial (necesita Git de la Fase 2 y tarda un
  par de minutos):
  ```bash
  git clone --depth 1 https://github.com/ggml-org/whisper.cpp ~/.whisper-cpp/src
  cd ~/.whisper-cpp/src && make -j && mkdir -p ~/.local/bin && cp build/bin/whisper-cli ~/.local/bin/
  ```
  Si `make` no existe, corre `xcode-select --install` primero. Si falla por falta de `cmake`,
  explícale que esta parte necesita Homebrew y vuelve a la Fase 1.
- **Windows:** el programa ya compilado está en las publicaciones de GitHub de whisper.cpp. No todas
  las publicaciones lo traen: busca la más reciente que tenga el archivo `whisper-bin-x64.zip`
  (o `whisper-bin-win-cpu-arm64.zip` si `PROCESSOR_ARCHITECTURE` es ARM64):
  ```powershell
  $rel = (Invoke-RestMethod "https://api.github.com/repos/ggml-org/whisper.cpp/releases?per_page=15") |
    Where-Object { $_.assets.name -contains "whisper-bin-x64.zip" } | Select-Object -First 1
  $url = ($rel.assets | Where-Object name -eq "whisper-bin-x64.zip").browser_download_url
  New-Item -ItemType Directory -Force "$HOME\.whisper-cpp\bin" | Out-Null
  Invoke-WebRequest $url -OutFile "$env:TEMP\whisper-bin.zip"
  Expand-Archive "$env:TEMP\whisper-bin.zip" "$env:TEMP\whisper-bin" -Force
  Get-ChildItem "$env:TEMP\whisper-bin" -Recurse -File | Copy-Item -Destination "$HOME\.whisper-cpp\bin" -Force
  ```
  El programa queda en `%USERPROFILE%\.whisper-cpp\bin\whisper-cli.exe` (con sus `.dll` al lado;
  no los separes).

Comprueba con `whisper-cli -h` (Mac) o `& "$HOME\.whisper-cpp\bin\whisper-cli.exe" -h` (Windows).

**Modelo** (avísale que pesa ~1.5 GB y que puede tardar según su internet; córrelo en segundo plano):
- **Mac:**
  ```bash
  mkdir -p ~/.whisper-cpp
  curl -L --fail -C - -o ~/.whisper-cpp/ggml-medium.bin https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-medium.bin
  ```
- **Windows:**
  ```powershell
  curl.exe -L --fail -C - -o "$HOME\.whisper-cpp\ggml-medium.bin" https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-medium.bin
  ```

`-C -` permite retomar la descarga si se corta: basta con volver a correr el mismo comando.
Comprueba que el archivo pesa ~1.5 GB (1 533 763 059 bytes). Si pesa mucho menos, la descarga se
cortó: repítela. Si la computadora es lenta o tiene poco espacio, usa `ggml-small.bin` (~470 MB,
transcribe un poco peor).

**Prueba rápida de Whisper (solo Mac, cuando FFmpeg y el modelo estén listos):**
```bash
cd "$(mktemp -d)"
say -v Paulina "Hola, esta es una prueba del editor de videos." -o prueba.aiff 2>/dev/null || say "Hola, esta es una prueba" -o prueba.aiff
ffmpeg -loglevel error -y -i prueba.aiff -ar 16000 -ac 1 prueba.wav
whisper-cli -m ~/.whisper-cpp/ggml-medium.bin -f prueba.wav -l es -nt
```
Debe imprimir la frase. En Windows basta con que `whisper-cli.exe -h` responda y el modelo pese lo
correcto; la prueba real será con su primer video.

## Fase 5 · Carpeta del proyecto

Todo funciona dentro de una carpeta: ahí se guarda el contexto y cada chat nuevo lo retoma.

Mira la carpeta actual (`pwd`). Si es la carpeta de usuario, el Escritorio, Descargas o la raíz
del disco, no es buena carpeta de proyecto. Explica que hay que abrir una carpeta propia y guía:
abajo en la caja de mensaje, selector de carpeta → **Abrir carpeta…** → crear una carpeta nueva
llamada **Sistemia para edición** → seleccionarla → aceptar si Claude pide confiar en ella. Luego
debe abrir una sesión nueva en esa carpeta y pedir "sigue con la instalación". No sigas creando el
proyecto en una carpeta equivocada (las Fases 1 a 4 sí sirven desde cualquier carpeta, porque
instalan programas para toda la computadora).

Si la carpeta actual ya es una carpeta de proyecto, úsala y crea las subcarpetas (sin tocar lo que
haya):

```bash
mkdir -p originales assets exportados
```

- **originales** → los videos que se van a editar.
- **assets** → imágenes, logotipos, música y videos para intercalar.
- **exportados** → los videos terminados.

No hace falta subir los videos al chat: basta con dejarlos en estas carpetas.

## Fase 6 · Skill remotion-best-practices

Una skill es un paquete de instrucciones que le enseña a la IA a hacer algo bien. Esta enseña a
editar con Remotion y meter motion graphics.

Se instala en las **skills personales** de la persona (`~/.claude/skills`, en Windows
`%USERPROFILE%\.claude\skills`), no dentro de la carpeta del proyecto. Así queda disponible en
todas sus carpetas y proyectos, no solo en esta.

Revisa primero si ya está en `~/.claude/skills/remotion-best-practices/SKILL.md`. Si está, no la
reinstales. Si solo existe dentro del proyecto (`.claude/skills/remotion-best-practices`, porque
se instaló con una versión anterior de esta skill), instálala también en las personales y deja
la del proyecto como está.

Si falta, instálala con la opción `-g` (global, para todo el usuario):

```bash
npx -y skills add https://github.com/remotion-dev/skills --skill remotion-best-practices -a claude-code -g -y --copy
```

(`--copy` deja los archivos copiados en vez de enlazados, que da menos problemas en Windows.)

La skill `remotion-best-practices` es la entrada a todas las de Remotion: adentro trae las de
subtítulos, crear video, Studio, render, multimedia, mapas, etc. No hace falta instalar otras.

Si el instalador no acepta alguna opción, quítala y vuelve a correr
`npx skills add https://github.com/remotion-dev/skills --skill remotion-best-practices -g`,
respondiendo "Claude Code" si pregunta para qué agente y "Global" si pregunta dónde instalar.
Comprueba que existe `~/.claude/skills/remotion-best-practices/SKILL.md` (en Windows
`$HOME\.claude\skills\remotion-best-practices\SKILL.md`). Si el instalador la dejó en otra
carpeta, cópiala a esa ruta.

Cuéntale a la persona que desde ahora puede llamarla escribiendo `/remotion-best-practices` en
la caja de mensaje desde cualquier carpeta (en una sesión nueva si en esta todavía no aparece).

## Fase 6b · Skill watch (para que Claude "vea" videos)

Claude no puede ver un video solo con el link. La skill **watch** lo baja con yt-dlp, saca un
cuadro por cada cambio de toma con FFmpeg, toma la transcripción y se la pasa a Claude. Así puede
analizar una referencia de YouTube, TikTok, Instagram o Pinterest (letras, colores, ritmo, cortes,
el gancho de los primeros 10 segundos) o un video que la persona tenga en su computadora. Es un
proyecto público y gratuito (licencia MIT): https://github.com/taoufik123-collab/claude-watch

Necesita FFmpeg y yt-dlp (Fase 4), Git (Fase 2) y Python 3. En Mac, Python 3 ya viene con las
herramientas de Apple de la Fase 2 (comprueba con `python3 --version`). En Windows, si falta:
`winget install --id Python.Python.3.12 -e --source winget --accept-package-agreements --accept-source-agreements`
(después cierra y vuelve a abrir la app de Claude si la sesión no lo ve).

Si `~/.claude/skills/watch/SKILL.md` ya existe, no la reinstales. Si falta, instálala como skill
personal, para que funcione en todos sus proyectos:

- **Mac:**
  ```bash
  mkdir -p ~/.claude/skills
  git clone --depth 1 https://github.com/taoufik123-collab/claude-watch.git ~/.claude/skills/watch
  ```
- **Windows:**
  ```powershell
  New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
  git clone --depth 1 https://github.com/taoufik123-collab/claude-watch.git "$HOME\.claude\skills\watch"
  ```

Comprueba que existen `~/.claude/skills/watch/SKILL.md` y `~/.claude/skills/watch/scripts/watch.py`.

**Sobre la transcripción (importante):** watch toma primero los subtítulos que ya trae el video
(casi todos los de YouTube y muchos de TikTok). Cuando el video no los trae (muchos reels de
Instagram, o un archivo propio), watch pide una clave de pago de Groq u OpenAI. **No le pidas a la
persona que saque ninguna clave ni la escriba**: ya tiene Whisper en su computadora (Fase 4c).
Explícale que en esos casos Claude saca el audio con FFmpeg y lo transcribe con `whisper-cli`,
gratis y sin subir nada.

Si la persona usa Obsidian, watch también ofrece guardar el análisis ahí. Es opcional; si no
tiene Obsidian, se salta solo.

Cuéntale que desde una sesión nueva puede escribir `/watch` seguido del link y su pregunta, por
ejemplo: `/watch https://www.tiktok.com/... ¿qué letras y animaciones usa este video?`. Y que si un
link de Instagram falla porque pide iniciar sesión, lo más fácil es descargar el video, guardarlo
en la carpeta del proyecto y pasarle la ruta del archivo.

## Fase 7 · Primer proyecto de Remotion

Prueba que demuestra que todo funciona, de crear a exportar. Si existe la skill
`remotion-best-practices`, léela y síguela para esta parte.

1. Crea el proyecto en una subcarpeta `video-de-prueba` (no en la raíz, para mantener el orden).
   Usa el creador oficial en modo no interactivo: `npx -y create-video@latest --yes --blank video-de-prueba`,
   luego `cd video-de-prueba && npm i` si no instaló dependencias. Si ese comando fallara, arma el
   proyecto a mano con `remotion`, `@remotion/cli`, `react` y `react-dom` e instala con `npm i`.
   Si `video-de-prueba` ya existe, no lo borres: úsalo o crea `video-de-prueba-2`.
2. Composición **MiPrimerProyecto**: vertical 1080×1920, 30 fps, 5 segundos (150 fotogramas), fondo
   sencillo y el texto "Mi primer proyecto" grande y legible, con una entrada animada simple
   (aparece desde abajo con un fundido) para que se note que es video y no una imagen.
3. Arranca Remotion Studio en segundo plano (`npx remotion studio`, en un puerto libre; si hay un
   `.claude/launch.json` o herramienta de vista previa, úsala). Dale a la persona la dirección
   (por ejemplo `http://localhost:3000`) y confirma que carga sin errores.
4. **Exporta el video** a la carpeta de exportados del proyecto:
   ```bash
   npx remotion render MiPrimerProyecto ../exportados/mi-primer-proyecto.mp4
   ```
   La primera vez Remotion descarga su propio navegador para dibujar los fotogramas (~100 MB);
   avísale para que no se preocupe si tarda. Comprueba que el archivo existe y dura 5 segundos
   (`ffprobe -v error -show_entries format=duration -of csv=p=0 ../exportados/mi-primer-proyecto.mp4`,
   o `npx remotion ffprobe …` si no hay FFmpeg). Ábrelo para que la persona lo vea (`open` en Mac,
   `start` en Windows).

Explícale que en el estudio verá el video con su línea de tiempo debajo, y que los cambios pequeños
sobre lo ya creado (un texto, un subtítulo) casi no gastan tokens porque los hace su propia
computadora.

## Fase 8 · Verificación final

Repite la revisión de la Fase 0 y muestra la tabla final: Sistema, Carpeta de trabajo, Git,
Node.js, npm, Python 3, FFmpeg, yt-dlp, Whisper (programa), Whisper (modelo), skill de Remotion,
skill watch, subcarpetas, video de prueba exportado. Si todo está, dilo así: "Tu computadora está lista para
editar videos con Claude." Si algo opcional quedó pendiente (por ejemplo, FFmpeg completo en una
Mac sin Homebrew), dilo claro y explica qué deja de funcionar sin eso.

## Cierre

Termina con el checklist marcado:

- [ ] App de Claude instalada y con sesión iniciada
- [ ] Git instalado
- [ ] Node.js y npm instalados
- [ ] FFmpeg instalado
- [ ] yt-dlp instalado
- [ ] Whisper instalado, con su modelo descargado
- [ ] Carpeta del proyecto abierta y de confianza
- [ ] Subcarpetas "originales", "assets" y "exportados" creadas
- [ ] Skill remotion-best-practices instalada en tus skills personales (se llama con / desde cualquier carpeta)
- [ ] Skill watch instalada (`/watch` + link para analizar referencias)
- [ ] Primer proyecto abierto en Remotion Studio (localhost)
- [ ] Primer video exportado a MP4

Y tres consejos breves: avanzar paso a paso; usar siempre la misma carpeta por proyecto; para
tareas simples, modelo ligero y esfuerzo bajo, y el modelo potente para editar.

## Modo retomar

Si la persona dice que quiere retomar un proyecto (otro día, otra sesión): no instales nada ni
crees un proyecto nuevo. Busca las composiciones que ya existen en la carpeta, y si hay varias
(creatividad 1, 2, 3…) pregunta cuál quiere. Arranca su Remotion Studio, da la dirección local y
mantén configuración y archivos como están.

## Modo error

Si la persona pega un error (o algo falla durante la instalación): explica la causa probable en
lenguaje sencillo, revisa el estado actual y corrige solo lo relacionado con ese error, sin tocar
sus archivos. Casos frecuentes:

- `command not found: brew` → no hay Homebrew o no se corrieron las líneas de "Next steps";
  revisa la Fase 1 o usa la ruta sin Homebrew de esa fase.
- **La sesión no ve lo recién instalado** (`command not found` / "no se reconoce como comando"
  justo después de instalar) → esta sesión arrancó antes de la instalación. En Mac prueba con la
  ruta completa (`/opt/homebrew/bin/…`, `/usr/local/bin/…`, `~/.local/bin/…`). En Windows pide
  cerrar por completo la app de Claude, volver a abrirla en la misma carpeta y decir "sigue con la
  instalación".
- `EACCES` o permisos con npm → no uses `sudo npm`; revisa en qué carpeta se está instalando.
- Modelo de Whisper que pesa poco o da error al cargar → la descarga se cortó; repite el comando
  (con `-C -` retoma donde se quedó).
- `whisper-cli.exe` falla al abrir en Windows por un `.dll` faltante → se separó de sus archivos;
  repite la copia de la carpeta completa del zip.
- `/watch` no aparece → la skill se instaló con esta sesión abierta; abre una sesión nueva. Si
  sigue sin aparecer, revisa que exista `~/.claude/skills/watch/SKILL.md` (Fase 6b).
- `/watch` dice que falta una clave de Groq u OpenAI → el video no trae subtítulos. No pidas
  claves: transcribe el audio con el Whisper local (Fase 4c).
- `/watch` no puede bajar un link de Instagram (pide iniciar sesión) → que la persona descargue el
  video, lo guarde en `originales` o `Referencias` y le pase la ruta.
- Puerto ocupado al abrir el estudio → usa otro puerto.
- La página de localhost no carga → comprueba que el estudio sigue corriendo y lee su salida.
- El render falla bajando el navegador → revisa la conexión y vuelve a correr el render; si hay un
  proxy o red de empresa, explícalo y prueba desde otra red.
