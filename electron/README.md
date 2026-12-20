# Desktop app (Electron)

This folder turns Quire's web app in `www/` into the Windows and Mac app. iPhone and Android use Capacitor instead (see `ios/` and `android/`).

| File | What it does |
| --- | --- |
| `main.cjs` | Creates the window, serves `www/` through a private `app://quire/` scheme, opens `.epub` files passed by the system, and handles the few tasks that need Node |
| `preload.cjs` | Exposes a small `window.quireNative` API to the reader, and nothing else |

## What the reader can ask the desktop app to do

| `window.quireNative` call | Purpose |
| --- | --- |
| `platform` | The operating system, so the reader can adjust shortcuts and layout |
| `onOpenBook(callback)` | Receive a book opened from the file system or a second app launch |
| `setChromeColor(color)` | Match the window frame to the current theme |
| `capturePage(rect)` | Take a picture of the page, used for the page curl |
| `searchBooks(title, author)` | Look up book details on Open Library for the metadata editor |
| `fetchCover(coverId, size)` | Download an Open Library cover for the metadata editor |

## Security

- `contextIsolation: true`, `nodeIntegration: false` and `sandbox: true`, so the reader page has no access to Node.
- Only `app://quire/` pages load in the window. Any `http` or `https` link opens in the normal browser instead.
- Book files never leave the device. The only network requests are the optional Open Library lookups, and the main process accepts them only from the Quire window.

## Run and build

From the repository root:

```sh
npm install
npm run desktop     # run the app
npm run dist:win    # Windows installer (NSIS, x64)
npm run dist:mac    # Mac disk image (Apple silicon and Intel)
```

The installers include only `electron/`, `www/` and `package.json` (`build.files` in `package.json`). GitHub Actions builds all platforms on every push; see [INSTALL.md](../INSTALL.md).
