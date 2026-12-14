# Tradecrest — site, press kit, support and privacy

Public host for the pages App Store Connect points at, plus the press kit, served by GitHub Pages from
this repo:

- **Home / marketing** — <https://benjamin-mogensen.github.io/tradewinds-site/>
- **Press kit** — <https://benjamin-mogensen.github.io/tradewinds-site/press.html>
- **Support URL** — <https://benjamin-mogensen.github.io/tradewinds-site/support.html>
- **Privacy Policy URL** — <https://benjamin-mogensen.github.io/tradewinds-site/privacy.html>

```
index.html            the marketing landing page (hero, screenshots, features, App Store link)
press.html            the press kit: fact sheet, screenshots, gameplay clip, icon, press contact
support.html          contact and FAQ
privacy.html          the privacy policy
assets/               hero.jpg, four screenshots, og.jpg, favicon.png, apple-touch-icon.png
press-media/          the press kit's own files: 16 screenshots, gameplay.mp4 + poster, app icon
```

All four pages share one look: the game's sea gradient (`#14404F` → `#0A222C`), parchment text
(`#F3E4C4`), gold accents (`#E6B325`) and the serif wordmark. CSS is inline, there is **no
JavaScript**, and every image is local — nothing loads from another host, so the pages work offline and
with scripting disabled. Keep it that way.

## Where the files come from

This repo is a **copy**. The source of truth is the private `Tradewinds` game repo (the game is called
**Tradecrest** from 1.5), in:

- `Publish/Web/index.html`, `Publish/Web/press.html`, `Publish/Web/support.html`,
  `Publish/Privacy/PrivacyPolicy.html`
- `Publish/Web/assets/` — the committed, downscaled images (hero, screenshots, Open Graph card and
  icons, ≤ 3 MB total). Regenerate them with the script recorded in `Publish/Web/README.md`.
- `Publish/Press/` — the press kit's generated screenshots, clip and poster, which the publish script
  downscales into `press-media/` on the way in. They are not kept in the game repo's history.

Do not edit the pages here: edit them in the game repo and publish from there, or the next sync will
overwrite the change.

## Publishing

From the game repo:

```sh
bash Publish/Tools/publish_site.sh                 # publish
DRY_RUN=1 bash Publish/Tools/publish_site.sh       # prepare a tree, push nothing
```

It pulls this repo, copies the four pages, mirrors `assets/` and rebuilds `press-media/` from the
press kit, commits and pushes. It refuses to publish when the press kit has not been generated or when
a page references a file that is missing, and reports *nothing to push* when the copy already matches.
GitHub Pages rebuilds in under a minute.
