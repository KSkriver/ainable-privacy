# ainable.dk

Static GitHub Pages site for Ainable: portfolio, product pages and legal docs (Privacy Policy, Terms of Service) for the Android apps WaveLauncher and Wave Quick. Served from `main`, custom domain via `CNAME` (`ainable.dk`).

## Stack

- Plain HTML + one shared stylesheet. No build step, no JS framework, no package manager.
- **Fully self-contained**: no external scripts, fonts, analytics, trackers or CDNs. System font stack only. The only allowed outbound link is to Google's privacy policy / Play Store.
- Only inline JS on the site: `onerror="this.hidden=true"` on screenshot `<img>` tags (hides missing images so the placeholder shows). Keep it that way.

## Layout

```text
index.html                  Home: intro + cards linking to each app
CNAME                       ainable.dk
_config.yml                 Jekyll exclude list – repo-only files (CLAUDE.md, .claude/) stay off the live site
assets/style.css            Shared styles, light/dark via prefers-color-scheme
<app>/index.html            Product page: hero, Play Store button, screenshots, features
<app>/images/               screenshot-1.webp … screenshot-3.webp (missing files show a placeholder)
                            favicon-32.png, favicon-192.png, apple-touch-icon.png (from the app's ic_launcher-playstore.png)
<app>/privacy/index.html    Privacy Policy (English)
<app>/terms/index.html      Terms of Service (English)
```

`<app>` = `wavelauncher` | `wave-quick`.

## Conventions

- **Relative links only** (`../`, `../../`), never root-absolute `/`. Pages must work on `ainable.dk`, on `<user>.github.io/ainable.dk/` and via `file://`.
- Every subpage has the same header nav (Ainable home · app · Privacy · Terms, current page marked `aria-current="page"`) and footer (same links + contact email).
- Design tokens are CSS variables in `:root` in `assets/style.css`. Accent `#4c3b7a` (light) / `#a78bfa` (dark). Add colors as tokens with a dark-mode counterpart, never hard-coded in HTML.
- Both apps' privacy and terms pages are **identical except for the app name**. When changing one, apply the same change to the other app's page.
- Legal pages: English, "Last updated" line in the header meta. Bump it whenever legal content changes.

## Legal content must match the apps

Source app repo: `C:\Users\krist\apps\WaveLauncher` (one codebase, two flavors: `launcher` = WaveLauncher `dk.ainable.wavelauncher`, `quickApp` = Wave Quick `dk.ainable.wavelauncher.quick`). Check its manifest/code before changing claims. Current facts:

- No data collection, ads, analytics or third-party SDKs besides Google Play Billing.
- Settings, favorites and trial state in `SharedPreferences` on device only.
- Package visibility via `<queries>` (MAIN/LAUNCHER) — **not** `QUERY_ALL_PACKAGES`.
- 7-day free trial, then one-time purchase (`wave_pro_unlock`) via Google Play Billing. Refunds per Google Play.
- Feedback opens the user's own mail app with app version + device model pre-filled; nothing sent automatically.

The privacy URLs `https://ainable.dk/<app>/privacy/` are meant for Play Console — don't move them without updating Play Console too.

## Contact & links

- Contact email on all pages: `info@ainable.dk`.
- Play Store buttons link to `https://play.google.com/store/apps/details?id=<applicationId>`.

## Preview

Open files directly in a browser (`file://`), or serve the repo root:

```powershell
python -m http.server 8000   # http://localhost:8000
```

Check both light and dark mode and a ~390px mobile width.

## Git

- Default branch: `main`. Pushing to `main` publishes live — only push when asked.
- Conventional Commits. Use the `/commit` skill (`.claude/skills/commit`).
- Never commit `.claude/settings.local.json` or OS junk (`Thumbs.db`, `.DS_Store`, `desktop.ini`).
