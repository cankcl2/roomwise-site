# RoomWise website

Landing page, privacy policy and support page for **RoomWise**, a private, offline tracker for Canada's TFSA, RRSP and FHSA contribution room. The app warns you *before* a contribution goes over the limit.

Live site: https://cankcl2.github.io/roomwise-site/

| Page | URL | Used for |
|---|---|---|
| Landing | [`index.html`](index.html) | Product page, link previews |
| Privacy policy (English + French) | [`privacy.html`](privacy.html) | App Store and Google Play privacy policy URL |
| Support and FAQ | [`support.html`](support.html) | App Store support URL |

![Link preview](img/og.png)

## How it is built

Plain HTML and one CSS file. No build step, no JavaScript, no cookies, no analytics and no external fonts or scripts.

- Colours come from the app's own design tokens, with light and dark mode through `prefers-color-scheme`.
- Text uses the system font stack, like the app.
- Screenshots in `img/` were taken on an Android emulator from the real app with sample data. The status bar uses Android's demo mode (9:41, full battery, no notifications). They are 540×1200 WebP files.
- `img/og.png` (1200×630) is the link preview image.
- `.nojekyll` tells GitHub Pages to serve the files as they are.

The privacy policy was written from the app's source code: what is stored in its SQLite database, which permissions it asks for, and the fact that it has no analytics, ads, sign-in or backend. Update it before shipping anything that changes what leaves the phone, such as in-app purchases.

## Run locally

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Publish

Settings → Pages → Build and deployment → Source: **Deploy from a branch**, Branch: **main**, folder **/ (root)**.

## Contact

Questions and bug reports: [GitHub Issues](https://github.com/cankcl2/roomwise-site/issues). Issues are public, so please don't post real financial details.

RoomWise is an independent app, not affiliated with the Canada Revenue Agency.
