# Dotfiles — CachyOS Terminal Setup

Configuración minimalista en modo oscuro con acentos en lila (`#D3ADD9`) y fondo negro puro (`#000000`) para **Kitty**, **Fastfetch** y **Zsh** en CachyOS / Arch Linux, administrada con **GNU Stow**.

## Qué incluye

* **Kitty (`kitty/`)**
  * Fondo negro puro (`#000000`) y tamaño inicial fijo (`110c x 34c`).
  * Barra de pestañas inferior estilo `powerline` con acento lila (`#D3ADD9` / `#544357`) e indicador de paneles divididos `(+)` en la pestaña activa.
  * Rastro de cursor animado (`cursor_trail`) en rosa neón (`#FF8AFF`).
  * Copiado automático al seleccionar texto (`copy_on_select yes`).
* **Fastfetch (`fastfetch/`)**
  * Diseño modular con recuadros en tono lila (`#D3ADD9`) para Hardware, Software y Uptime/Age.
  * Renderizado de imágenes aleatorias mediante el protocolo nativo de Kitty desde `~/.config/fastfetch/logos/`.
* **Zsh (`zsh/`)**
  * Fastfetch se muestra con colores e imagen al abrir la terminal.
  * Selector aleatorio de logos en cada ventana/pestaña nueva, con modo adaptativo que oculta la imagen automáticamente si el ancho de la terminal es menor a 95 columnas.

---

## Instalación

### 1. Instalar dependencias (Arch / CachyOS)

```bash
sudo pacman -S --needed kitty fastfetch zsh imagemagick git stow
```

> **Nota:** `imagemagick` es necesario para que Fastfetch renderice imágenes `.png`, `.jpg` y `.webp` en Kitty. Se recomienda tener instalada una **Nerd Font** para que todos los iconos se vean correctamente.

### 2. Clonar el repositorio

Usando HTTPS:

```bash
git clone https://github.com/vxksnz/dotfiles.git ~/dotfiles
```

O usando SSH:

```bash
git clone git@github.com:vxksnz/dotfiles.git ~/dotfiles
```

### 3. Respaldar configuraciones previas (necesario si ya existen)

Si ya tienes archivos de configuración en tu sistema, muévelos antes de continuar. De lo contrario, Stow detectará un conflicto y no creará los enlaces simbólicos:

```bash
mv ~/.config/kitty ~/.config/kitty.bak 2>/dev/null
mv ~/.config/fastfetch ~/.config/fastfetch.bak 2>/dev/null
mv ~/.zshrc ~/.zshrc.bak 2>/dev/null
mv ~/.p10k.zsh ~/.p10k.zsh.bak 2>/dev/null
```

### 4. Aplicar la configuración con GNU Stow

```bash
cd ~/dotfiles
stow kitty fastfetch zsh
```

### 5. Configurar Zsh como shell por defecto (si aún no lo es)

```bash
chsh -s $(which zsh)
```

Cierra sesión, vuelve a entrar y abre **Kitty** para ver el tema y `fastfetch` funcionando.

---

## Actualizar los dotfiles

Para descargar los últimos cambios en cualquier equipo donde ya esté instalado:

```bash
cd ~/dotfiles
git pull
stow -R kitty fastfetch zsh
```

## Personalizar los logos de Fastfetch

Agrega o elimina imágenes (`.png`, `.jpg`, `.jpeg`, `.webp`) dentro de:

```text
~/.config/fastfetch/logos/
```

Cada nueva ventana o pestaña de Kitty elegirá una imagen al azar.

> **Nota:** normalmente esta carpeta es un enlace al repositorio, así que las imágenes que agregues o elimines aparecerán como cambios en `git status`.

## Créditos

* La configuración de Fastfetch está basada en parte en [`config.jsonc`](https://raw.githubusercontent.com/harilvfs/fastfetch/refs/heads/old-days/fastfetch/config.jsonc) de [harilvfs/fastfetch](https://github.com/harilvfs/fastfetch) (rama `old-days`).