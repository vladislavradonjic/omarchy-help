---
name: omarchy-help
description: Help with using and configuring Omarchy (Basecamp's Arch+Hyprland Linux desktop). Use when the user asks about Omarchy, Hyprland keybindings, waybar, walker, ghostty, dotfiles in ~/.config for this setup, installation, or troubleshooting. Search the web and official manual when necessary.
---

# Omarchy help

## When to use this skill

Apply when the user:
- Asks about Omarchy, "Basecamp Linux", or this Arch+Hyprland setup
- Needs to change keybindings, default apps, monitors, waybar, launcher, or terminal
- Asks about config files under `~/.config/hypr`, `~/.config/waybar`, `~/.config/walker`, `~/.config/ghostty`
- Has installation, update, or troubleshooting questions about Omarchy

## Core rules

1. **Override in `~/.config/`** — User-editable config lives in `~/.config/`. Do not suggest editing `~/.local/share/omarchy`; override the same keys in `~/.config` so upgrades stay clean.
2. **Edit via menu when possible** — **Super + Alt + Space** → Setup > Configs > [process] opens the right file in Neovim and restarts the process on `:wq`.
3. **Custom shell stuff** — User aliases, exports, and functions go in `~/.bashrc`; it is not overwritten on updates.
4. **Internal changes** — If the user must change something under `~/.local/share/omarchy`, they must commit there before running `omarchy-update`.

## Key config files

| Path | Purpose |
|------|--------|
| `~/.config/hypr/hyprland.conf` | Keybindings, default apps, Hyprland options |
| `~/.config/hypr/monitors.conf` | Monitor resolution and position |
| `~/.config/hypr/input.conf` | Keyboard, mouse, trackpad (or Setup > Input) |
| `~/.config/waybar/config.jsonc` | Top bar |
| `~/.config/walker/config.toml` | App launcher (Walker) |
| `~/.config/ghostty/config` | Terminal |
| `~/.config/uwsm/default` | Default `$EDITOR` (restart Hyprland after change) |
| `~/.XCompose` | Emoji/autocomplete; run `omarchy-restart-xcompose` after edits |

## Shortcuts (reference)

- **Super + Alt + Space** — Omarchy menu (Setup > Configs, etc.)
- **Super + Space** — App launcher / emoji
- **Super + K** — Hotkeys overview
- **Alt + Space** — Keyboard layout switcher

## Official references

- **Manual**: https://learn.omacom.io/2/the-omarchy-manual
- **Dotfiles**: https://learn.omacom.io/2/the-omarchy-manual/65/dotfiles
- **Repo**: https://github.com/basecamp/omarchy
- **Install**: https://omarchy.org — `curl -fsSL https://omarchy.org/install | bash` (on Arch with LUKS)

## When to search or fetch

- **Installation / requirements** — Arch with LUKS, wired or 2.4GHz keyboard; search for "omarchy install" or fetch manual installation page if needed.
- **Keybindings / Hyprland** — Wiki: https://wiki.hypr.land/Configuring/
- **Waybar** — https://github.com/Alexays/Waybar/wiki/Configuration
- **Ghostty** — https://ghostty.org/docs/config
- **Errors or odd behavior** — Search the web for the exact message or scenario; prefer `site:learn.omacom.io` or `site:github.com/basecamp/omarchy`.

When you find a solution, cite the source (manual, GitHub issue/discussion, or doc link).
