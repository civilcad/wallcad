# WallCAD

WallCAD is a 2D home-plan drawing app (walls, doors, windows, furniture blocks, dimensions,
PDF, AutoCAD DXF, 3D view) by Devendra Kumar · ITI Civil Pro.

The same files run in two ways:

1. **Browser app** (Android Chrome, PC, Smart TV) — GitHub Pages serves this folder.
2. **Android app (APK)** — GitHub builds it automatically from the same files.

## Files

| File / folder | What it is |
|---|---|
| `index.html` | the page (layout only) |
| `css/app.css` | colours and layout |
| `js/01-core.js` … `js/15-boot.js` | the app, in parts (loaded in the order of `js/order.json`) |
| `sw.js` | keeps the browser app working offline |
| `version.json` | the newest version number; the app checks it for updates |
| `manifest.json`, `icon-*.png` | app name and icons |
| `package.json`, `capacitor.config.json` | Android app settings |
| `.github/workflows/android-apk.yml` | builds the APK on GitHub |
| `tools/` | helper scripts used by the build |

## Getting the APK

Every upload to GitHub starts **Actions › Android APK**. When it finishes (about 5 minutes):

* With the signing key added (below): the APK appears under **Releases** as `WallCAD.apk`.
  Updates install over the old app and **all plans stay**.
* Without the key: open the finished run and download **Artifacts › WallCAD-…-apk** (a test build).

### Add the signing key (once)

GitHub › your repository › **Settings › Secrets and variables › Actions › New repository secret**:

* `WALLCAD_KEYSTORE_BASE64` — the long text from `wallcad-signing-key.txt`
* `WALLCAD_KEYSTORE_PASSWORD` — the password from the same file

Keep that file private and safe. Every future APK must be signed with the same key,
otherwise Android will not update the installed app.

## Offline single file

`python3 tools/build_single.py` makes `dist/WallCAD.html`: the whole app in one file that opens in Chrome with no internet.
