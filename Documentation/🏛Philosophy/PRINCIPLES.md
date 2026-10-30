# SCANALYZER.Launcher principles

SCANALYZER.Launcher is a launcher alias. It puts an entry called "Scanalyzer" in the APK:OS launcher and, when opened, redirects to the Scanalyzer web front (`SCANALYZER.Like.audio/Web_Front/dist/index.html`), the bundle built by the sibling SCANALYZER.Like.audio repository. It holds no code of its own; it exists so the Scanalyzer has one plain launcher entry beside the per-screen entries other Softapps folders declare with `?solo=1#/<screen>` URLs (for example `MANAGEMENT_AND_UTILITIES/UTILITY.Rename/display.json`).

## The rules it keeps

1. **No copy of the app.** The page is a meta refresh and nothing else (`index.html:4`); the
   Scanalyzer bundle is never duplicated here.
2. **A relative target.** The redirect is `../SCANALYZER.Like.audio/Web_Front/dist/index.html`
   (`index.html:4`), so it lands on the sibling folder on whatever origin serves it: web-static,
   the Storage-Portal proxy, or a checkout.
3. **The folder describes itself.** `display.json` gives the launcher its name, icon and
   description (`display.json:2`, `display.json:3`, `display.json:4`); nothing is registered
   anywhere else.

## Where it breaks them

- **A duplicate alias.** CONFIG.MENU (`../CONFIG.MENU/index.html:4`) redirects to the same URL under the name "Config Menu". The two folders are one alias under two names.
- **The target is not in any repository.** `Web_Front/dist/` is ignored by
  SCANALYZER.Like.audio (`Web_Front/.gitignore:11`), and no Docker stage builds it. Web-static
  copies the Softapps tree as it sits on the builder's disk
  (`PODS/POD.THIN/WEB.Frontend-Assets/Docker/Dockerfile:29`), so a fresh clone, or a build host
  that never ran `npm run build` in `Web_Front`, ships a redirect to a 404.
- **The local build would not load under the served path.** `Web_Front/vite.config.ts` sets no
  `base`, so a fresh `vite build` writes root-absolute asset URLs. The `dist/index.html` in this
  checkout on 2026-10-30 references `/assets/index-CptXlBhs.js`, which answers 404 at
  `https://apk.audio/assets/…`; the copy live on apk.audio was built with `./assets/…` and loads.
  An image built from this checkout would ship a page with no script.
- **The launcher manifest is the wrong half.** The file carries `app` (`display.json:5`), which the
  project-app walker ignores for a folder under Softapps; it needs `entry` and `tech`
  (`PODS/POD.THIN/WEB.OsApi/SRC/server.py:2757`). The folder is still found, because `index.html`
  is an entry marker (`server.py:3815`), but it has no stage, so it is unfiled in the launcher
  (`stage: null` in `PODS/POD.THIN/OS/system/project-apps.json`).
- **The icon is a link glyph.** `display.json:3` is 🔗, the same as the other alias, so the two
  entries cannot be told apart by icon.
