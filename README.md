# Tradecrest — site, support and privacy

Public host for the pages App Store Connect points at, served by GitHub Pages from this repo:

- **Home / marketing** — <https://benjamin-mogensen.github.io/tradewinds-site/>
- **Support URL** — <https://benjamin-mogensen.github.io/tradewinds-site/support.html>
- **Privacy Policy URL** — <https://benjamin-mogensen.github.io/tradewinds-site/privacy.html>

```
index.html            the marketing landing page (hero, screenshots, features, App Store link)
support.html          contact and FAQ
privacy.html          the privacy policy
assets/               hero.jpg, four screenshots, og.jpg, favicon.png, apple-touch-icon.png
```

All three pages share one look: the game's sea gradient (`#14404F` → `#0A222C`), parchment text
(`#F3E4C4`), gold accents (`#E6B325`) and the serif wordmark. CSS is inline, there is **no
JavaScript**, and every image is local — nothing loads from another host, so the pages work offline and
with scripting disabled. Keep it that way.

## Where the files come from

This repo is a **copy**. The source of truth is the private `Tradewinds` game repo (the game is called
**Tradecrest** from 1.5), in:

- `Publish/Web/index.html`, `Publish/Web/support.html`, `Publish/Privacy/PrivacyPolicy.html`
- `Publish/Web/assets/` — the committed, downscaled images (hero, screenshots, Open Graph card and
  icons, ≤ 3 MB total). Regenerate them with the script recorded in `Publish/Web/README.md`.

Do not edit the pages here: edit them in the game repo and publish from there, or the next sync will
overwrite the change.

## Publishing

From the game repo:

```sh
SITE_DIR=../tradewinds-site bash Publish/Tools/publish_site.sh
```

It pulls this repo, copies the three pages and mirrors `assets/`, commits and pushes. It reports
*nothing to push* when the copy already matches. GitHub Pages rebuilds in under a minute.
