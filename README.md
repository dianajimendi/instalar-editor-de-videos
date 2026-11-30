# Instalar el editor de videos

Skill para Claude Code que deja tu computadora lista para editar video con Claude y Remotion, sin seguir el manual a mano.

Revisa e instala lo que falte (Git, Node.js, FFmpeg, Whisper, yt-dlp y Python), prepara la carpeta del proyecto, instala las skills `remotion-best-practices` y `watch`, crea tu primer proyecto de Remotion y lo exporta a MP4 para comprobar que todo funciona. Sirve en Mac y en Windows, y se puede correr varias veces sin romper nada.

## Cómo instalarla

**Mac:**

```bash
git clone https://github.com/dianajimendi/instalar-editor-de-videos.git ~/.claude/skills/instalar-editor-de-videos
```

**Windows (PowerShell):**

```powershell
git clone https://github.com/dianajimendi/instalar-editor-de-videos.git "$HOME\.claude\skills\instalar-editor-de-videos"
```

Sin Git: descarga este repositorio como ZIP (botón verde **Code → Download ZIP**) y copia la carpeta a `~/.claude/skills/instalar-editor-de-videos`.

## Cómo usarla

Abre una sesión nueva de Claude Code en la carpeta de tu proyecto y escribe:

```
/instalar-editor-de-videos
```

O simplemente: "instala todo para editar videos".
