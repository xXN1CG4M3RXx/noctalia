# Noctalia Config

Bar / shell config, reworked for a clean minimal macOS-like bar (Dec 2026).

## Important: two config layers

- `config.toml` — hand-written config (this repo)
- `~/.local/state/noctalia/settings.toml` — Settings-UI overrides, **loads last
  and wins**

The bar section is mirrored in both files. If you change the bar in the
Settings UI, update both files or the UI state overrides this repo's config.

Desktop widgets (calendar/clock/sysmon on the wallpaper) are Settings-UI
state in `settings.toml` only — none are defined by default. Re-add them
with `noctalia msg desktop-widgets-edit`.
