# ClipCraft Studio — public website for app review

A small static site for the TikTok (and Meta) developer app review. The app name, page titles, URL and favicon all say **ClipCraft Studio** and use the same icon (`app-icon.png`).

| Page | Path |
|---|---|
| Home | `index.html` |
| Privacy Policy | `privacy-policy/index.html` |
| Terms of Service | `terms-of-service/index.html` |
| Favicon | `favicon.ico`, `favicon-32.png`, `apple-touch-icon.png` (made from `app-icon.png`) |

Policy text comes from `../legal/privacy.html` and `../legal/terms.html`. Edit those, then regenerate these pages, or edit the pages here directly.

## Hosting (GitHub Pages)
1. On GitHub, create a public repo named **clipcraft-studio**.
2. Push the contents of this folder to it (the files sit at the repo root).
3. Repo → Settings → Pages → Source: *Deploy from a branch*, `main`, `/ (root)`.
4. Site: `https://wilsonhamiltond.github.io/clipcraft-studio/`

## What to enter in TikTok for Developers
| Field | Value |
|---|---|
| App name | `ClipCraft Studio` |
| App icon | `app-icon.png` (1024×1024) |
| Website URL | `https://wilsonhamiltond.github.io/clipcraft-studio/` |
| Terms of Service URL | `https://wilsonhamiltond.github.io/clipcraft-studio/terms-of-service/` |
| Privacy Policy URL | `https://wilsonhamiltond.github.io/clipcraft-studio/privacy-policy/` |

The URL prefix changed, so verify it again in TikTok (URL properties). Download the new `tiktok….txt` file, put it in this folder, push, then click Verify. The old verification file is still here and does no harm.

A custom domain (for example `clipstudio.app`) matches TikTok's example even more closely. Add a `CNAME` file and point DNS to GitHub Pages if review still rejects the `github.io` address.
