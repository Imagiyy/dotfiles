<div align="center">

# ✨ Aesthetic Hyprland Dotfiles

[![OS](https://img.shields.io/badge/OS-Arch%20%7C%20Fedora%20%7C%20Ubuntu-blue?style=for-the-badge&logo=linux)](https://archlinux.org)
[![WM](https://img.shields.io/badge/WM-Hyprland-58E189?style=for-the-badge&logo=hyprland)](https://hyprland.org)
[![Config](https://img.shields.io/badge/Config-Lua-000080?style=for-the-badge&logo=lua)](https://lua.org)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](./LICENSE)

A complete Hyprland ecosystem configuration featuring Lua-based window management, dynamic wallpaper theming with **Noctalia** + **Wallust**, triple-terminal support (Kitty / Ghostty / Wezterm), HDMI mirror/extend toggling, and an automated 7-step GNU Stow deployment script across Arch, Fedora, and Ubuntu.

</div>

```mermaid
flowchart LR
    Install["install.sh<br/>(Arch / Fedora / Ubuntu)"] --> Stow["GNU Stow<br/>Symlinks 14 Modules"]
    Stow --> WM["Hyprland Lua WM<br/>(hyprland.lua + monitors.lua)"]
    Stow --> Shell["Noctalia Shell +<br/>Waypaper + Wallust Palette"]
    Stow --> Term["Kitty · Ghostty · Wezterm<br/>+ Zsh / Oh-My-Posh"]
```

<details>
<summary>🖼️ Desktop theme wallpaper preview (bundled in <code>hypr/.config/hypr/wallpapers/</code>)</summary>

![Default Ghost of Tsushima dark desktop wallpaper](hypr/.config/hypr/wallpapers/got_1920x1080.png)

</details>

---

## ⚡ Quickstart

```bash
git clone https://github.com/Imagiyy/dotfiles.git ~/dotfiles
cd ~/dotfiles && chmod +x install.sh && ./install.sh
```

The script shows a full summary of every action and asks for `y/N` confirmation before making any changes. Use `./install.sh -y` for unattended setups.

<details>
<summary>What <code>install.sh</code> does (7 steps)</summary>

| Step | Action | Details |
| :---: | :--- | :--- |
| 1 | **📦 Package Installation** | Detects `pacman`/`dnf`/`apt` and installs Hyprland, terminals, fonts, theme engines, and utilities. On Ubuntu, adds PPA and uses `pip`/`cargo` where needed. |
| 2 | **🐚 Oh-My-Zsh & Plugins** | Installs Oh-My-Zsh, `zsh-autosuggestions`, and `zsh-syntax-highlighting`. |
| 3 | **🔑 Permissions** | Makes all scripts in `scripts/.local/bin/` executable. |
| 4 | **🌐 PATH Setup** | Ensures `~/.local/bin` is in `$PATH`. |
| 5 | **📂 Directories** | Creates `~/Pictures/Screenshots` and `~/Pictures/wallpapers`. |
| 6 | **🔗 Symlinking** | Deploys all 14 config modules via GNU Stow (or `ln -sf` fallback). |
| 7 | **🐚 Shell & Session** | Changes default shell to Zsh and reloads Hyprland if active. |

</details>

---

## 🌟 Key Features

- **Lua-based Hyprland Config** — Modular `hyprland.lua` with declarative monitors, keybindings, window rules, and smart Alt+Tab cycling that preserves fullscreen state.
- **Dynamic Theming** — **Wallust** generates color palettes from the active wallpaper; **Noctalia** manages shell state; **Catppuccin** Kvantum themes handle Qt apps.
- **HDMI Mirror / Extend Toggle** — `Super + Shift + P` or `Fn + F8` instantly switches between mirrored and extended dual-monitor layouts via `hypr-hdmi-toggle`.
- **Multi-Terminal Suite** — Preconfigured **Kitty**, **Ghostty**, and **Wezterm** with shared font and color settings.
- **Zsh + Oh-My-Posh** — Custom Zsh environment with `fzf` fuzzy history, autosuggestions, syntax highlighting, and a styled prompt.
- **Screenshots & OCR** — Region / fullscreen capture saved to disk and clipboard (`grim` + `slurp`), plus Tesseract OCR-to-clipboard via `Super + Print`.

---

## 📂 Repository Structure

```text
dotfiles/
├── hypr/          # hyprland.lua, monitors, hyprlock, hypridle, wallpapers
├── kitty/         # Kitty terminal config & palettes
├── ghostty/       # Ghostty terminal config
├── wezterm/       # Wezterm Lua config & keybindings
├── noctalia/      # Noctalia shell state, plugins, themes
├── waypaper/      # Waypaper GUI wallpaper engine settings
├── fastfetch/     # System info layout & logo presets
├── btop/          # Btop resource monitor theme
├── htop/          # Htop configuration
├── gtk/           # GTK3 / GTK4 theme & icon settings
├── qt/            # Qt5ct / Qt6ct / Kvantum (Catppuccin)
├── nwg/           # nwg-displays & nwg-look config
├── scripts/       # Custom utilities in ~/.local/bin
├── zsh/           # .zshrc with Oh-My-Zsh + Oh-My-Posh
└── install.sh     # Automated 7-step setup & deployment
```

---

## ⌨️ Keybindings

### Core & Window Management

| Keys | Action |
| :--- | :--- |
| `Super + Return` | Launch Kitty terminal |
| `Super + Q` | Close focused window |
| `Super + E` | Open Dolphin file manager |
| `Super + D` | Toggle Noctalia launcher |
| `Super + V` | Toggle floating mode |
| `Super + L` | Maximize window (monocle) |
| `Super + P` | Pseudo-tile (Dwindle) |
| `Super + J` | Toggle split direction |
| `Super + ←/→/↑/↓` | Move focus |
| `Super + 1–0` | Switch to workspace 1–10 |
| `Super + Shift + 1–0` | Move window to workspace |
| `Alt + Tab` | Cycle windows (current workspace) |
| `Super + Tab` | Switch windows (all workspaces, Noctalia) |
| `Super + LMB/RMB Drag` | Move / resize window |

### Apps, Screenshots & Media

| Keys | Action |
| :--- | :--- |
| `Super + C` | Google Chrome |
| `Super + B` | Brave Browser |
| `Super + O` | Obsidian (Flatpak) |
| `Super + A` | Antigravity IDE |
| `Super + M` | MATLAB |
| `Super + S` | Noctalia Settings |
| `Super + H` | Keybindings cheat sheet |
| `Super + Shift + P` / `Fn+F8` | Toggle HDMI mirror ↔ extend |
| `Super + Shift + S` | Fullscreen screenshot (save + clipboard) |
| `Print` | Region screenshot (save + clipboard) |
| `Super + Print` | OCR region → clipboard (Tesseract) |
| `XF86Audio*` / `XF86MonBrightness*` | Volume, mute, brightness (5% steps) |

---

## 🔧 Customization

### Monitors & Displays

Edit `~/.config/hypr/monitors.lua` to set resolution, scaling, and mirroring:

```lua
hl.monitor({
    output   = "eDP-1",
    mode     = "1920x1080@60.01",
    position = "0x0",
    scale    = 1.5,
})

hl.monitor({
    output   = "HDMI-A-1",
    mode     = "1920x1080@60",
    position = "0x0",
    scale    = 1.5,
    mirror   = "eDP-1",    -- remove this line for extended mode
})
```

Or launch `nwg-displays` for a GUI.

### Wallpapers & Theming

Add images to `~/Pictures/wallpapers`, then use **Waypaper** (GUI) or **Noctalia** (auto-rotation). **Wallust** generates matching color palettes automatically. Qt apps are themed via **Kvantum** with bundled **Catppuccin** themes (adjust in `qt5ct` / `qt6ct`); GTK themes are set via `nwg-look`.

---

## ❓ Troubleshooting

| Problem | Solution |
| :--- | :--- |
| Hyprland fails to parse `hyprland.lua` | Requires Hyprland v0.42+ with Lua support. |
| Stow conflicts on install | Remove existing files in `~/.config/<module>` and re-run `./install.sh`. |
| Icons/fonts render as boxes | Install Nerd Fonts: `sudo pacman -S ttf-jetbrains-mono-nerd ttf-font-awesome` |
| `fzf` key bindings not working | `sudo pacman -S fzf` / `sudo apt install fzf` |
| Screenshots fail silently | Ensure `~/Pictures/Screenshots/` exists and `grim`, `slurp`, `wl-clipboard` are installed. |
| Volume/brightness keys not working | Install `wireplumber`, `brightnessctl`, and `playerctl`. |

<details>
<summary>📦 Full package dependency matrix (Arch / Fedora / Ubuntu)</summary>

| Component | Arch (`pacman` / AUR) | Fedora (`dnf`) | Ubuntu (`apt` / `pip` / `cargo`) |
| :--- | :--- | :--- | :--- |
| **Window Manager** | `hyprland` | `hyprland` | `hyprland` *(PPA)* |
| **Screen Lock & Idle** | `hyprlock`, `hypridle` | `hyprlock`, `hypridle` | `hyprlock`, `hypridle` *(PPA)* |
| **Portal** | `xdg-desktop-portal-hyprland` | — | — |
| **Deployment** | `stow` | `stow` | `stow` |
| **Terminals** | `kitty`, `ghostty` *(AUR)*, `wezterm` *(AUR)* | `kitty` | `kitty`, `ghostty`/`wezterm` *(GitHub)* |
| **Launcher** | `wofi` | `wofi` | `wofi` |
| **File Manager** | `dolphin` | `dolphin` | `dolphin-fm` |
| **Wallpaper & Colors** | `waypaper`, `wallust` | `waypaper` | `waypaper` *(pip)*, `wallust` *(cargo)* |
| **Capture & OCR** | `grim`, `slurp`, `wl-clipboard`, `tesseract` | `grim`, `slurp`, `wl-clipboard`, `tesseract` | `grim`, `slurp`, `wl-clipboard`, `tesseract-ocr` |
| **Media & Brightness** | `brightnessctl`, `playerctl`, `wireplumber` | `brightnessctl`, `playerctl`, `wireplumber` | `brightnessctl`, `playerctl`, `wireplumber` |
| **Monitors** | `fastfetch`, `btop`, `htop` | `fastfetch`, `btop`, `htop` | `fastfetch`, `btop`, `htop` |
| **Fuzzy Finder** | `fzf` | `fzf` | `fzf` |
| **Qt Theming** | `kvantum`, `nwg-look` | `kvantum`, `nwg-look` | `qt5-style-kvantum` |
| **Fonts** | `ttf-jetbrains-mono-nerd`, `ttf-font-awesome`, `papirus-icon-theme` | `jetbrains-mono-fonts`, `fontawesome-fonts`, `papirus-icon-theme` | `fonts-jetbrains-mono`, `fonts-font-awesome` |

</details>

<details>
<summary>🙏 Credits & acknowledgments</summary>

### Window Manager & Desktop

| Project | Author | License |
| :--- | :--- | :--- |
| [Hyprland](https://github.com/hyprwm/Hyprland) | [@vaxerski](https://github.com/vaxerski) | BSD-3-Clause |
| [Hyprlock](https://github.com/hyprwm/hyprlock) / [Hypridle](https://github.com/hyprwm/hypridle) | [@vaxerski](https://github.com/vaxerski) | BSD-3-Clause |

### Shell, Terminals & Theming

[Oh-My-Zsh](https://github.com/ohmyzsh/ohmyzsh) (MIT) · [zsh-autosuggestions](https://github.com/zsh-users/zsh-autosuggestions) (MIT) · [zsh-syntax-highlighting](https://github.com/zsh-users/zsh-syntax-highlighting) (BSD-3) · [Oh-My-Posh](https://github.com/JanDeDobbeleer/oh-my-posh) (MIT) · [fzf](https://github.com/junegunn/fzf) (MIT) · [Kitty](https://github.com/kovidgoyal/kitty) (GPL-3.0) · [Ghostty](https://github.com/ghostty-org/ghostty) (MIT) · [Wezterm](https://github.com/wez/wezterm) (MIT)

### Wallpaper, Colors & Icons

[Noctalia](https://github.com/niceBuddha/noctalia) · [Waypaper](https://github.com/anufrievroman/waypaper) (GPL-3.0) · [Wallust](https://github.com/explosion-mental/wallust) (MIT) · [Catppuccin](https://github.com/catppuccin/catppuccin) (MIT) · [Flat Remix GTK/Icons](https://github.com/daniruiz/flat-remix-gtk) (GPL-3.0) · [Bibata Cursor](https://github.com/ful1e5/Bibata_Cursor) (GPL-3.0) · [Papirus Icons](https://github.com/PapirusDevelopmentTeam/papirus-icon-theme) (GPL-3.0) · [Kvantum](https://github.com/tsujan/Kvantum) (GPL-3.0)

### Utilities

[GNU Stow](https://www.gnu.org/software/stow/) (GPL-3.0) · [Fastfetch](https://github.com/fastfetch-cli/fastfetch) (MIT) · [Btop](https://github.com/aristocratos/btop) (Apache-2.0) · [grim](https://sr.ht/~emersion/grim/) / [slurp](https://github.com/emersion/slurp) (MIT) · [wl-clipboard](https://github.com/bugaevc/wl-clipboard) (GPL-3.0) · [Wofi](https://hg.sr.ht/~scoopta/wofi) (GPL-3.0) · [Tesseract OCR](https://github.com/tesseract-ocr/tesseract) (Apache-2.0) · [nwg-displays](https://github.com/nwg-piotr/nwg-displays) / [nwg-look](https://github.com/nwg-piotr/nwg-look) (MIT) · [JetBrains Mono Nerd Font](https://github.com/ryanoasis/nerd-fonts) (OFL-1.1)

### Special Thanks

[@JaKooLit](https://github.com/JaKooLit) (hyprlock/hypridle configs from [Hyprland-Dots](https://github.com/JaKooLit/Hyprland-Dots)) · [@SherLock707](https://github.com/SherLock707) (hyprlock/hypridle templates) · [@mylinuxforwork](https://github.com/mylinuxforwork) (ML4W dotfiles scripts) · The [Hyprland Community](https://wiki.hypr.land/)

</details>

---

## 📄 License & Contact

MIT License — see [LICENSE](./LICENSE). Third-party tools retain their original licenses as listed in the credits above.

- **Direct Contact:** [zuwiabrar@gmail.com](mailto:zuwiabrar@gmail.com)

<div align="center">

**© 2026 [Imagiyy](https://github.com/Imagiyy)** · Crafted with ❤️ for Linux enthusiasts

</div>
