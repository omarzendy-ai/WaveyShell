<p align="center"><img src="logo.png" width="140" alt="WeavyShell logo"></p>

<h1 align="center">WeavyShell</h1>

<p align="center">A Quickshell frame for Hyprland that looks like water, venom, fire or leaves.</p>

## Features

**The frame**
- Nine themes: Water, Chrome, Colour chrome, Venom, Fire, Leaves, Yellow flowers, Autumn, Sakura
- Grab an edge and pull it
- Colours taken from your wallpaper, or picked from presets
- Reacts to music, and hides completely behind fullscreen apps

**Dock and launcher**
- Drag icons to arrange them, in the dock and in the launcher
- Right-click menu drawn in the running theme: open, pin, remove, settings
- Dots under running apps

**Extras**
- Wallpaper picker with favourites and an animated transition
- GTK and icon theme switcher
- Workspace indicator: dots, numbers, squares or bars, with a stretch animation
- Spotify player and synced lyrics
- Quick panel: volume, brightness, Wi-Fi, Bluetooth, screenshot, power
- Clock, screenshot notification and a matching cursor theme
- Saved looks: store a wallpaper, theme and layout under a name

## Requirements

- Arch Linux or an Arch-based distribution (the installer uses `pacman`)
- Hyprland, with a `hyprland.conf` or `hyprland.lua` config

The installer adds: `quickshell`, `qt6-shadertools`, `cava`, `grim`, `slurp`, `wl-clipboard`, `brightnessctl`, `ttf-material-symbols-variable`, `gsettings-desktop-schemas`, `dconf`, and `python`.

Optional, for the quick panel: `networkmanager`, `bluez`, and `kitty` (opens `nmtui`).

## Install

Download the zip from the latest release, then:

```bash
cd ~/Downloads
unzip -o water-shell-v49.zip -d ~
~/water-shell/install.sh ~/Pictures/wall.jpg
```

The wallpaper argument is optional.

### What the installer changes

Back up your Hyprland config first. The installer:

- copies the shell to `~/.config/quickshell/water`
- appends keybinds, autostart and cursor settings to your Hyprland config
- replaces any existing binds on `ALT+Space`, `SUPER+W`, `SUPER+O`, `Print` and `SHIFT+Print`
- stops `hyprpaper` and `swww`, because the shell draws the wallpaper itself
- installs and applies the `water-cursor` theme

## Usage

| Action | How |
|---|---|
| Launcher | `ALT+Space`, or the first dock button |
| Wallpapers | `SUPER+W` |
| Pause the waves | `SUPER+O` |
| Screenshot an area | `Print` |
| Screenshot the screen | `SHIFT+Print` |
| Dock | Hover the bottom edge |
| Quick panel | Hover the bottom-right corner |
| Clock | Hover the top-right corner |
| Pin or remove an app | Right-click it |
| Arrange apps | Drag them |
| Favourite a wallpaper | `F` in the picker, or the heart |

Wallpapers are read from `~/Pictures/Wallpapers` (JPG and PNG). Change the folder in Settings.

### GTK themes

Put themes in `~/.themes` or `~/.local/share/themes`, then open the **Themes** tab. For GTK4 apps the theme's files are linked into `~/.config/gtk-4.0`. A file of your own that would be replaced is kept with a `.bak-water` suffix. Restart the app to see the change. Qt apps are not affected.

### Commands

```bash
qs -c water ipc call water flip apps      # apps, walls, themes, settings, about
qs -c water ipc call water style venom    # water, chrome, tinted, venom, flame, leaves, flowers, autumn, sakura
qs -c water ipc call water wall ~/Pictures/wall.jpg
qs -c water ipc call water look "name"    # restore a saved look
```

Settings are stored in `~/.config/water-shell.json`.

## Privacy

To show synced lyrics, the shell sends the current song title and artist to [lrclib.net](https://lrclib.net).

## Uninstall

```bash
pkill -f '(qs|quickshell) .*-c water'
```

Then delete the blocks marked `water-shell` from your Hyprland config, remove the `~/.config/quickshell/water` folder, and pick another cursor theme.

## Troubleshooting

```bash
qs -c water log | tail -20
```

Include that output when you open an issue.

## Author

OmarZendy · [github.com/omarzendy-ai](https://github.com/omarzendy-ai)
