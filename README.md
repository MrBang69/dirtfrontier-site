# Dirt Frontier website

Static one-page site for https://dirtfrontier.com, served by GitHub Pages (branch `main`, folder `/`). No build step, no tracking.

Before launch: put the Steam link in `index.html` (hero and the last section, where it says "Coming to Steam in Early Access"). Do not delete `CNAME`.

## What is where
- `index.html`: the text. `style.css`: the look. The page is a cut through the ground: topsoil, clay, sand, rock.
- `img/dozer.webp`, `img/dump-truck.webp`, `img/loader.webp` and `img/game-*.webp` are real screenshots from test round 130 (Dec 24 2026), only cropped and scaled. Each says "In-game screenshot" on the page.
- The other pictures in `img/` are renders of the game's own models, made by `Tools/GroupPicture/site.sh` in `digging-sandbox`. The page says so in the footer; mark a picture as an in-game screenshot when a real one replaces it. `hero-phone.webp` is the hero on phones.
- `img/soil-*.webp` are the game's ground photos (Poly Haven and ambientCG, CC0), darkened; `img/edge*.svg` are the ragged edges between the layers.
- `fonts/`: Sofia Sans and Sofia Sans Extra Condensed (SIL Open Font License, `OFL.txt`).
- Prices, depths and other numbers come from the game's code and vault. Check them when the game changes.

To see it: `python3 -m http.server` in this folder. Opened straight from disk, the ragged edges may not show.

## Swapping the logo
Replace `img/logo.webp` (900x905) under the same name; if its shape differs, change `width` and `height` in `index.html`. Also update `img/favicon.png` and `img/og.jpg` (share image, 1200x630).

## DNS for dirtfrontier.com (at the registrar)
| Type | Host | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| AAAA | @ | 2606:50c0:8000::153 |
| AAAA | @ | 2606:50c0:8001::153 |
| AAAA | @ | 2606:50c0:8002::153 |
| AAAA | @ | 2606:50c0:8003::153 |
| CNAME | www | mrbang69.github.io. |

Then in the repo: Settings > Pages > Source `main` / root, Custom domain `dirtfrontier.com`, tick Enforce HTTPS once the certificate is ready (can take up to an hour).

## dirtfrontier.no
GitHub Pages can't redirect a second domain, so do it at the registrar: use its web forwarding ("videresending") for dirtfrontier.no and www.dirtfrontier.no to `https://dirtfrontier.com`, type 301 permanent. If the registrar has no forwarding, move the .no DNS to Cloudflare (free) and add a Redirect Rule to `https://dirtfrontier.com` (301).
