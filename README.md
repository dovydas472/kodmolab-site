# kodmolab.lt

Statinė svetainė (GitHub Pages). Jokio serverio ir jokių slapukų. Vienintelė išorinė užklausa – Cloudflare Web Analytics (be slapukų, nuo 2026-12-12).

## Struktūra
- `index.html` — Kodmo Lab pagrindinis puslapis
- `auto/index.html` — Kodmo Auto puslapis, `auto/img/` — programos ekranai (WebP)
- `fonts/` — šriftai laikomi čia pat (Inter, OFL licencija `fonts/OFL-inter.txt`), Google Fonts nenaudojamas
- `favicon.svg`, `og.jpg`, `auto/og.jpg` — ikonėlė ir dalinimosi vaizdai
- `404.html`, `CNAME` (kodmolab.lt)

## Taisyklės
- Dizainas ir tekstai tvirtinami claude.ai projekte (prototipai), čia tik perkeliami.
- Nedėti slapukų, kitos analitikos, išorinių skriptų ar šriftų iš kitų serverių (išimtis – Cloudflare Web Analytics).
- Ekranų nuotraukos — tik su aiškiai netikrais duomenimis (žr. autoservisas `tools/make_screenshots.py`).
