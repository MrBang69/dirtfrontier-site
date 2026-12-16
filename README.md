# Dirt Frontier website

Static one-page site for https://dirtfrontier.com, served by GitHub Pages (branch `main`, folder `/`). No build step, no tracking.

Edit before launch: the Steam link (`store.steampowered.com`) and Discord link (`discord.gg/PLACEHOLDER`) in `index.html` (search the TODO comments). Swap the renders in `img/` for real gameplay screenshots. Do not delete `CNAME`.

## Swapping the logo
Replace `img/logo.webp` (shown in the hero, `index.html` line ~57, 900x478) with the new logo, same file name and roughly the same aspect ratio. Also update `img/favicon.png` (small icon) and `img/og.jpg` (social share image, 1200x630) if they show the old logo.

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
