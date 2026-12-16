# Nova OS — offline PWA

This folder is a copy of Nova OS set up as an installable Progressive Web App. The original single-file OS (`../webos.html`) is left untouched.

The shell, built-in local apps, virtual filesystem, and settings work without a network connection after the first load. Live web content and the cloud account backend do not.

## Windows-inspired workspace features

Nova includes half-screen, two-thirds, and corner Snap layouts; virtual desktops with move-window controls; a configurable Focus timer; soft/high-contrast themes; and optional Clipboard History, and a camera permission toggle for direct websites. The clipboard collector is off until enabled, keeps up to 25 text entries in this browser's local storage, and ignores form fields. Camera is off by default; enabling it lets direct, secure websites request it through the browser's normal permission prompt. Pages routed through the Mac proxy cannot request camera access.

Browser Studio (Start → Browser Studio, or Settings → Browser) lets you edit the Browser start page's HTML, CSS, and JavaScript, preview it, then apply or reset it. The preview and custom start page run in a sandboxed iframe without same-origin access to Nova's storage. Export/import let you back up or move your page code. Official YouTube and TikTok video player URLs open directly inside Nova; full feeds can reject proxy requests, and the Browser shows that response instead of treating it as a disconnected Mac server. Advanced Settings also accepts custom CSS for the Nova desktop.

These patterns were informed by Microsoft's documentation for [Snap layouts](https://support.microsoft.com/en-us/windows/experience/snap-your-windows), [virtual desktops and task view](https://support.microsoft.com/en-us/accessibility/windows/keyboard-shortcuts-in-windows), [Focus sessions](https://support.microsoft.com/en-us/windows/experience/focus-stay-on-task-without-distractions-in-windows), [Clipboard History](https://support.microsoft.com/en-gb/windows/apps/using-the-clipboard), [Windows Widgets](https://support.microsoft.com/en-us/windows/experience/personalization/stay-up-to-date-with-widgets-in-windows), and [color contrast themes](https://support.microsoft.com/en-us/accessibility/windows/change-color-contrast-in-windows).

## Files

| File | Role |
| --- | --- |
| `index.html` | Nova OS, plus the manifest link, Apple meta tags, theme color, touch icon, and service-worker registration |
| `manifest.webmanifest` | Web app manifest (`name`: Nova OS, `start_url`/`scope`: `./`, `display`: standalone, 192/512 and maskable icons) |
| `sw.js` | Versioned cache, precache, cache-first for same-origin requests, navigation fallback to `index.html` |
| `apple-touch-icon.png` | 180×180 icon for iOS “Add to Home Screen” |
| `icon-192.png`, `icon-512.png` | Standard PWA icons |
| `icon-192-maskable.png`, `icon-512-maskable.png` | Maskable icons (artwork inset for the safe zone) |
| `vendor/supabase-js.mjs` | Local copy of supabase-js v2, so the library itself does not need a CDN |

All paths in the HTML, manifest, and service worker are **relative** (no leading `/`). Registering the worker with `navigator.serviceWorker.register('./sw.js')` and setting `start_url` / `scope` to `./` means the same files work:

- at the site root on Render, Netlify, or Cloudflare Pages (`https://example.com/`)
- under the GitHub Pages subpath `/nova-os/` (`https://<user>.github.io/nova-os/`)

Do not move or rename files independently. They must be served together from the same directory.

## Deploy

1. Serve this entire directory over **HTTPS**. Service workers and “Add to Home Screen” / standalone display will not work on `file://`, and iOS Safari requires HTTPS (localhost is allowed only for development).
2. Keep the directory structure intact. The service worker can only cache and control pages under its scope, which is this folder (`./`).
3. After you change `index.html`, icons, the manifest, the vendored library, or the worker itself, **bump the cache version** in `sw.js` (`CACHE_NAME`, currently `nova-os-offline-v9`). If you skip this, browsers will keep serving the old cached shell.
4. GitHub Pages: publish this folder as the `/nova-os/` site (or as a `nova-os` directory in the Pages repo). Visit `https://<user>.github.io/nova-os/`.
5. Render / Netlify / Cloudflare: publish this folder as a static site at the root. No build command is required.

### iPhone Safari

- Install via **Share → Add to Home Screen**. Standalone display (`display: standalone`, `apple-mobile-web-app-capable`) is not applied in a regular Safari tab.
- The first visit must happen online (and over HTTPS) so the service worker can cache the shell.
- After that, opening the home-screen icon works offline for the OS and local apps.
- Real iPhone service-worker behavior cannot be fully proven in desktop WebKit emulation.

## Using it offline

On first load the service worker precaches `index.html`, the manifest, the icons, and `vendor/supabase-js.mjs`. The app shell is **network-first**, so a new version appears on the next online visit; if the server is offline, the worker falls back to its cached `index.html`. Other precached same-origin assets are cache-first.

`?guest` still opens guest mode. A previously chosen guest/account session stays in IndexedDB / localStorage on the device.

## What will not work offline

These need a live network and are not (and cannot usefully be) cached as the OS shell:

- **Accounts / cloud sync** — the Supabase project (`*.supabase.co`). Auth, settings sync, cloud files, and the app store depend on it. The supabase-js library is local; the API is not.
- **Weather** — Open-Meteo geocoding and forecast APIs.
- **Browser and web apps** that load remote sites: Wikipedia, Photopea, Excalidraw, tldraw, Desmos, JS Paint, Squoosh, GeoGebra, OpenStreetMap, Hacker News, Internet Archive, YouTube, Google, Bing, DuckDuckGo, Twitch, Vimeo, Spotify, and similar.
- **Sign-in redirect** to the hosted GitHub Pages URL, when the OS is opened from `file://` or plain HTTP.

Local apps such as File Manager, Settings, Notepad, Calculator, Paint, Code Runner, Terminal, Clock, Piano, Snake, Image Viewer, and bundled in-file apps (Photos, etc.) run from `index.html` and work offline.

## Updating

1. Edit the files in this folder.
2. Change `CACHE_NAME` in `sw.js` (for example `nova-os-offline-v9`).
3. Redeploy the whole directory.
4. Clients pick up the new worker on the next online visit; `skipWaiting` and `clients.claim` activate it immediately, and the old cache is deleted.
