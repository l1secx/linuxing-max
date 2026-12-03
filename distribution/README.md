# Publishing Linuxing Max in Omarchy

Omarchy's built-in theme picker lists community themes from the
[`omacom/omarchy-site`](https://github.com/omacom/omarchy-site) repo. Getting
listed is one pull request, and everything it needs lives in this folder.

> **Note:** the listing requires a *public* repository. Linuxing Max lives at
> <https://github.com/l1secx/linuxing-max>. The theme repository is
> deliberately code-free; the optional tools live in the separate
> [linuxing-max-tools](https://github.com/l1secx/linuxing-max-tools) repository.

## What the PR adds

1. **`assets/themes/linuxing-max.webp`** — copy of `linuxing-max.webp` here
   (16:9, 1200×675, under 100 KB).
2. **One figure block in `themes/index.html`** (keep the figures in
   alphabetical order):

```html
<figure class="themes__theme">
  <a href="https://github.com/l1secx/linuxing-max"><img src="/assets/themes/linuxing-max.webp" alt="Linuxing Max theme" loading="lazy" decoding="async"></a>
  <figcaption><a href="https://github.com/l1secx/linuxing-max">Linuxing Max</a></figcaption>
</figure>
```

## Steps

```bash
gh repo fork omacom/omarchy-site --clone --remote
cd omarchy-site
git checkout -b add-linuxing-max
cp /path/to/linuxing-max/distribution/linuxing-max.webp assets/themes/
$EDITOR themes/index.html             # add the figure above, keep alphabetical
npm install && npm run build          # optional local check
git add assets/themes/linuxing-max.webp themes/index.html
git commit -m "Add Linuxing Max theme"
git push -u origin add-linuxing-max
gh pr create --repo omacom/omarchy-site --title "Add Linuxing Max theme" \
  --body "Linuxing Max is a dark Linux/security theme with one green palette and six terminal-scene wallpapers. Repo: https://github.com/l1secx/linuxing-max"
```

## Before submitting — checklist

- [x] `omarchy theme install <url>` works and applies the theme.
- [x] Installed theme is data-only: no scripts, hooks, plugins, widgets,
      installers or build tools. Wallpapers, palettes and the eza/GTK data are
      the only extras.
- [x] Optional soft-look and wallpaper-switcher tooling lives in
      [linuxing-max-tools](https://github.com/l1secx/linuxing-max-tools).
- [x] All wallpapers are original procedural artwork (see `CREDITS.md`).
- [x] `preview.webp` / `linuxing-max.webp` are 16:9.
- [x] `assets/themes/linuxing-max.webp` is 1200×675 and under 100 KB.
