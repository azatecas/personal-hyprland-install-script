# Hyprland Environment Installer

One-shot installer that sets up a complete Hyprland (Wayland tiling compositor) desktop environment on a Fedora 43 install so that I can easily reproduce my base configuration in case i catastrophically destroy my env.

This is meant for my usecase, i changed a few default shortcuts to match what i was already used to coming from Cosmic Desktop on Fedora 43.

> **Disclaimer:** This script is built for my personal setup and hardware. There is no guarantee it will work on your machine. Monitor names, workspace assignments, app IDs, wallpaper paths, and autostart applications are all hardcoded to my environment. Use at your own risk, and expect to modify things.

## Target Environment

| Requirement | Value |
|---|---|
| **OS** | Fedora 43 (may work on other Fedora versions, untested) |
| **Display server** | Wayland |
| **Package manager** | `dnf` (Fedora's default) |
| **Shell** | Bash |
| **Monitors** | Dual-monitor: `DP-1` (primary, workspaces 1-10) and `DP-2` (workspaces 11-20) |
| **Privileges** | `sudo` access required for package installation and `pkexec` (polkit) for performance profile switching |

This script will **not** work on non-Fedora distributions without significant modification (different package names, package manager, etc.).

## What It Installs

### System Packages (via `dnf`)

- **Compositor:** Hyprland, hyprlock, hyprpaper, xdg-desktop-portal-hyprland
- **Panel/Launcher/Notifications:** Waybar, Wofi, SwayNC, Mako, swaybg
- **Screenshot/Clipboard:** grim, slurp, wl-clipboard
- **Media/Brightness:** playerctl, brightnessctl
- **Audio:** PipeWire, WirePlumber, pavucontrol
- **Networking/Bluetooth:** NetworkManager, network-manager-applet, nm-connection-editor, blueman
- **Power menu:** wlogout
- **Terminal/File manager:** kitty, thunar
- **Performance profiles:** tuned
- **Utilities:** jq, python3, flatpak

### Flatpak Apps (via Flathub)

- Brave Browser (`com.brave.Browser`)
- Slack (`com.slack.Slack`)
- Teams for Linux (`com.github.IsmaelMartinez.teams_for_linux`)

### Configuration Files

Deployed to `~/.config/`:

| Path | Description |
|---|---|
| `hypr/hyprland.conf` | Main Hyprland config (monitors, keybindings, window rules, autostart) |
| `hypr/hyprlock.conf` | Lock screen config (Catppuccin Mocha theme) |
| `hypr/hyprpaper.conf` | Wallpaper daemon config (placeholder, needs manual setup) |
| `hypr/autostart.sh` | Launches apps on specific workspaces at login |
| `hypr/workspace.sh` | Per-monitor independent workspace switching |
| `hypr/movetoworkspace.sh` | Per-monitor window-to-workspace moves |
| `hypr/maximize.sh` | Fullscreen toggle with gap/border removal |
| `hypr/powermenu.sh` | Wofi-based power menu (legacy fallback) |
| `hypr/performance.sh` | Performance profile switcher (tuned-adm) |
| `waybar/config.jsonc` | Waybar panel layout and modules |
| `waybar/style.css` | Waybar stylesheet (Catppuccin Mocha) |
| `wofi/config` | Application launcher settings |
| `wofi/style.css` | Wofi stylesheet (Catppuccin Mocha) |
| `swaync/config.json` | Notification center settings |
| `swaync/style.css` | SwayNC stylesheet (Catppuccin Mocha) |
| `mako/config` | Mako notification daemon settings |

## Dependencies Not Installed by the Script

These must be set up manually:

- **RobotoMono Nerd Font** -- required for Waybar icons. Install to `~/.local/share/fonts/`.
- **JetBrains Toolbox + IntelliJ IDEA** -- autostart expects it at `~/.local/share/JetBrains/Toolbox/apps/intellij-idea/bin/idea.sh`.
- **Ptyxis terminal** -- used in autostart for workspace 3 (`dnf install ptyxis`).
- **Wallpaper image** -- hardcoded to `~/Downloads/wallpaper/2d-flat-2.jpg`. Update the `swaybg` line in `hyprland.conf`.
- **Brave PWA for Outlook** -- the autostart script launches Outlook as a Brave PWA with a specific app ID (`eoficlgicibekocmfdomjbfnjmehnhcd`). This ID is generated when you install the PWA and may differ on your machine.
- **GTK3 tooltip CSS** -- `~/.config/gtk-3.0/gtk.css` is referenced but not deployed by this script.

## Usage

```bash
chmod +x install.sh
./install.sh
```

After running, log out and select **Hyprland** from your display manager (GDM, SDDM, etc.).

## Hardcoded Assumptions You Will Likely Need to Change

- **Monitor names:** `DP-1` and `DP-2` are hardcoded in `hyprland.conf`, `workspace.sh`, and `movetoworkspace.sh`. Run `hyprctl monitors` after starting Hyprland to find your actual monitor names.
- **Wallpaper path:** `~/Downloads/wallpaper/2d-flat-2.jpg` in the `swaybg` exec line.
- **Autostart apps and workspace layout:** WS 1 = IntelliJ, WS 2 = Brave, WS 3 = Ptyxis, WS 4 = Outlook + Slack + Teams. The launch order on WS 4 matters for dwindle tiling splits.
- **Outlook PWA app ID:** The Brave `--app-id` in `autostart.sh` is specific to my Brave profile.
- **IntelliJ path:** Points to the JetBrains Toolbox default install location.

## Keybindings

| Binding | Action |
|---|---|
| `SUPER + Return` | Terminal (kitty) |
| `SUPER + Space` | App launcher (Wofi) |
| `SUPER + Q` | Close window |
| `SUPER + E` | File manager (Thunar) |
| `SUPER + V` | Toggle floating |
| `SUPER + M` | Maximize toggle |
| `SUPER + Escape` | Lock screen |
| `SUPER + H/J/K/L` | Move focus (vim-style) |
| `SUPER + SHIFT + H/J/K/L` | Move window |
| `SUPER + CTRL + H/J/K/L` | Resize window |
| `SUPER + 1-0` | Switch workspace (per-monitor) |
| `SUPER + SHIFT + 1-0` | Move window to workspace (per-monitor) |
| `SUPER + SHIFT + E` | Exit Hyprland |
| `Print` | Screenshot region to clipboard |
| `SHIFT + Print` | Screenshot full screen to clipboard |

## Theme

Catppuccin Mocha applied across all components. Per-app opacity rules:

| App | Focused | Unfocused |
|---|---|---|
| Ptyxis terminal | 0.94 | 0.85 |
| IntelliJ IDEA | 0.94 | 0.90 |
| Everything else | 1.0 | 0.95 |

## Idempotency

The script is safe to re-run. It will overwrite all config files and skip Flatpak apps that are already installed.

## License

None. Do whatever you want with it.
