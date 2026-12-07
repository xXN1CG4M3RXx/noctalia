# Noctalia Config

A minimal, macOS-inspired Noctalia setup: a notch-style top bar, a clean
dock, and a calm lockscreen.

## Highlights

- **Notch bar** — attached to the top edge with 8px side margins, rounded
  bottom corners, subtle background, and only the essentials: launcher,
  workspaces, tray, network, volume, battery, clock, session.
- **Lockscreen** — frosted backdrop, minimal login panel (no media/weather
  clutter), a large clock, and a quick fade transition.
- **Wallpaper-driven theming** — colors follow the current wallpaper.

## Important: two config layers

Noctalia reads config in two layers, and the second one wins:

1. `config.toml` — hand-written config (this repo)
2. `~/.local/state/noctalia/settings.toml` — written by the Settings UI,
   **loads last and overrides** `config.toml`

The bar and lockscreen sections are mirrored in both files. If you change
them in the Settings UI, update both files or the UI state wins.

## Notices

- **Desktop widgets** are Settings-UI state only (none by default). Re-add
  them with `noctalia msg desktop-widgets-edit`.
- **Lockscreen widgets** are declarative here and mirrored in
  `settings.toml`; the app re-creates default state there if the section
  is missing, so keep both in sync.
- **`[hooks]`** — `colors_changed` runs `hyprctl reload` so the Hyprland
  window borders follow the wallpaper accent (see the Hyprland config's
  `colors.lua`).
- The kitty/GTK themes are generated from the wallpaper via
  `[theme.templates]` — they regenerate on wallpaper changes.

## Requirements

- [noctalia](https://noctalia.dev) 5.x
- Hyprland (for the `hyprctl reload` hook)
