# Linuxing Max

A **Linux / software / cyber-security** theme for [Omarchy](https://omarchy.org/).
One coherent **green** palette for the whole system — terminal, editor, browser,
bar / menu / launcher / lock / OSD, Hyprland window borders and native GTK apps
— with a set of hacker / developer / Linux / Omarchy **terminal-scene
wallpapers** all in the same green look. Soft squircle corners, glassmorphism
blur, reduced window opacity and a rich animation set round out the "Linuxing
glides through the terminal" feel.

> **Code-free theme.** This repository ships theme data only: colours, shell
> and GTK tokens, backgrounds and previews. Omarchy's `omarchy theme install`
> clones it and never runs code from it. The optional soft look and the
> wallpaper switcher live in the separate
> [**linuxing-max-tools**](https://github.com/l1secx/linuxing-max-tools)
> repository, as Omarchy's theme rules require.

![Linuxing Max on an Omarchy desktop](screenshot.webp)

---

## Quick start

```bash
# 1. the theme itself (colour/config data, no code)
omarchy theme install https://github.com/l1secx/linuxing-max
omarchy theme set 'Linuxing Max'

# 2. optional: soft glass look + wallpaper switcher
bash <(curl -fsSL https://raw.githubusercontent.com/l1secx/linuxing-max-tools/main/bootstrap.sh)

# 3. switch the wallpaper (the palette stays green)
linuxing-scheme            # next wallpaper
linuxing-scheme recon      # jump to one by name
linuxing-scheme prev       # previous
linuxing-scheme list       # show them
```

Step 2 is optional — the theme works without it. It adds the rounded/blurred
look, terminal translucency, eza colours, GTK overrides and a `theme-set`
hook that keeps them current after `omarchy theme update`.

---

## The wallpapers

Every wallpaper is a terminal scene in the same green palette:

| Name | Scene |
|------|-------|
| **terminal** (default) | `linuxing@max:~$ systemctl start …` |
| **recon** | an `nmap -sV` port scan |
| **developer** | a `git log --graph` session |
| **editor** | a Python source file |
| **root** | a root shell watching the firewall / auth log |
| **omarchy** | `pacman -Sy omarchy-theme` install |

| terminal | recon | developer |
|---|---|---|
| ![terminal](docs/thumb-terminal.webp) | ![recon](docs/thumb-recon.webp) | ![developer](docs/thumb-developer.webp) |

| editor | root | omarchy |
|---|---|---|
| ![editor](docs/thumb-editor.webp) | ![root](docs/thumb-root.webp) | ![omarchy](docs/thumb-omarchy.webp) |

---

## What `omarchy theme install` does

Omarchy clones this repo into `~/.config/omarchy/themes/linuxing-max`, keeps
every colour/config file, and **drops the files that would run code**.
Regenerated files such as `*.lua`, terminal configs and `vscode.json` come
from `colors.toml`, so a repo-installed theme can never run code on your
machine by itself.

That is why this repository contains **no `tools/` directory** and no Lua
sources. The optional extras are installed from the separate
[linuxing-max-tools](https://github.com/l1secx/linuxing-max-tools) repository.

## What the optional bootstrap adds

The tools bootstrap installs, idempotently:

- **`~/.config/hypr/looknfeel.lua`** — rounded squircle corners
  (`rounding 16`), glassmorphism blur, soft shadows, reduced window opacity
  (`0.92 / 0.85`) and the full animation set.
- **foot terminal translucency** — `alpha=0.82`, text stays crisp.
- **eza file-kind colours** — folders phosphor green, text stays white.
- **native GTK overrides** — symlinked at `~/.config/gtk-{3,4}.0/gtk.css` so
  they follow `omarchy theme set`.
- **`linuxing-scheme` on your PATH** (the wallpaper switcher), plus a
  `theme-set` hook so `omarchy theme update` / re-applying the theme keeps
  everything current.

Uninstall by running `install.sh --uninstall` from the tools repository (or
from the fetched `~/.local/share/linuxing-max/tools` copy).

---

## Layout

```
linuxing-max/
├── colors.toml            # the green palette — drives everything
├── shell.toml             # bar / menu / launcher / lock / OSD glass surfaces
├── waybar.css             # waybar parity (frosted-glass cards)
├── hyprland.conf          # legacy/non-Omarchy Hyprland parity
├── gtk.css + gtk-3.0/ + gtk-4.0/   # native GTK tokens
├── icons.theme            # Yaru-prussiangreen (change to taste)
├── chromium.theme         # browser chrome tint
├── eza/theme.yml          # file-kind colours
├── backgrounds/           # the green terminal wallpapers
├── preview.webp / .jpg    # theme-picker thumbnail
├── screenshot.webp        # real desktop shot (README hero)
├── docs/                  # wallpaper thumbnails embedded in this README
└── distribution/          # for the omarchy-site community listing
```

All executable tooling — palette renderer, wallpaper generator, switcher,
soft-look installer and one-command bootstrap — lives in
[linuxing-max-tools](https://github.com/l1secx/linuxing-max-tools).

---

## Tuning

**Softer / more rounded** — edit `~/.config/hypr/looknfeel.lua` after the
bootstrap, or change `looknfeel.lua.example` in the tools repository and
re-run `linuxing-bootstrap`:

- `decoration.rounding` — `10` subtle, `16` this, `22` bubbly.
- `o.window(... { opacity = "0.92 0.85" })` — `"0.96 0.92"` barely there,
  `"0.88 0.80"` bold.
- foot `alpha` — `0.82` default, `0.78` more transparent.

**More/less translucent surfaces** — the `*-alpha` keys in `shell.toml` (or in
the tools repository's `template/shell.toml`, then re-render with
`linuxing_generate.py`).

**Different icons** — edit `icons.theme` (any installed icon theme).

---

## Wallpapers

Original, procedurally generated 1920×1080 green terminal scenes (terminal,
recon, developer, editor, root, omarchy). Regenerate them with
`generate-wallpapers.sh` from the
[tools repository](https://github.com/l1secx/linuxing-max-tools) (needs
ImageMagick 7 and the JetBrainsMono Nerd Font). Drop your own into
`~/.config/omarchy/backgrounds/linuxing-max/`.

---

## License

MIT — see [LICENSE](LICENSE). The wallpapers are original procedural artwork
generated for this theme.
