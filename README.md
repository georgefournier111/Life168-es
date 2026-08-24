# Life 168 | Equilibrio 24*7 — versión en español

Spanish (es-419, Latin American) edition of the Life 168 strategic life survey.
English original: [app.life168.org](https://app.life168.org) · [life168.org](https://life168.org)

Based on Dr. Rainer Strack's Strategic Life Portfolio method, with PERMA-V practices
(Seligman's PERMA, plus Vitality per Zhivotovskaya / The Flourishing Center).

## Language decisions

| Decision | Choice |
|---|---|
| Variant | **es-419** — neutral Latin American Spanish |
| Address | **tú** (warm/informal), **ustedes** for plurals — never *vosotros* |
| Decimal separator | **period** (14.5), matching Mexico, Central America and US Spanish |
| Dates | `23 de septiembre de 2026` — lowercase months, no ordinals |
| PERMA-V | acronym kept in English, pillars glossed in Spanish |
| Brand | "Life 168" unchanged; tagline localised to "Equilibrio 24*7" |

## Files

| File | Purpose |
|---|---|
| `index.html` | The complete survey app, one file |
| `manifest.webmanifest` | Installable app identity (`lang: es-419`) |
| `sw.js` | Service worker — offline cache, namespace `life168es-v*` |
| `privacy.html`, `support.html` | Served at `/privacy` and `/support` |
| `icon-*.png`, `apple-touch-icon.png` | App icons |
| `hero-1..6.jpg` | Header photo montage |
| `butterfly.png` | The butterfly in "Antes de empezar" |

## Deploying

Every file must sit at the **top level** of the site — no subfolders. The app looks for
its icons, photos and pages right beside `index.html`.

Suggested home: `es.life168.org` (Cloudflare Pages, same setup as the English app).
Whatever the host, make sure clean URLs are on so `/privacy` and `/support` resolve.

If it lands somewhere other than `es.life168.org`, update the `hreflang` tag in
`index.html` to match.

## Kept separate from the English app on purpose

- **Storage key** is `slp-survey-es-v2`, so Spanish answers never overwrite English ones.
- **Cache namespace** is `life168es-v*`, independent of the English `wlll168-v*`.

## Updating

Edit `index.html`, then bump the cache name in `sw.js` (`life168es-v1` → `life168es-v2`)
so installed copies pick up the change.

**Note:** this is a parallel translation, not a shared codebase. A change made to the
English app has to be made here too, or the two will drift.

## Not yet translated

- The linked TED video is in English.
- The **Life 168 Coach** skill (`life168-coach.zip`) is in English, though the Spanish
  app's AI prompts ask the assistant to reply in Spanish.
- The website life168.org is English only.

---

Copyright 2026 George M Fournier, MBA v8.1.26
