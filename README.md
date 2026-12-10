# PromptForge Studio v2.4: Install Guide

PromptForge Studio is one HTML file. You can still double-click `index.html` and use it offline as before. To **install** it as an app (its own window, a Start menu or dock entry, a phone home-screen icon), the browser must load it from an `https://` web address. The other files in this folder exist only for that:

| File | Purpose |
| :--- | :--- |
| `index.html` | The whole app (unchanged way of working) |
| `manifest.webmanifest` | App name, colours and icons the browser uses when installing |
| `sw.js` | Service worker: lets the installed app open with no internet |
| `icons/` | App icons (desktop, Android, iPhone/iPad) |

Keep all of them together in one folder.

## 1. Put the folder on an https address (once)

Any static host that serves https works. GitHub Pages is free:

1. Create a GitHub repository (for example `promptforge-studio`) and upload the contents of this folder to it, with `index.html` at the top level.
2. In the repository, open **Settings > Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
3. After a minute or two the page shows your address, for example `https://<your-username>.github.io/promptforge-studio/`.

Note: a public GitHub repository makes the app code (not your data) visible to anyone. Your presets, rules and history never leave your browser.

## 2. Install it

| Device | Steps |
| :--- | :--- |
| Windows or Mac, Chrome or Edge | Open the address, click **Install App** in the header (or the install icon at the right of the address bar), then **Install**. |
| Android, Chrome | Open the address, tap **Install App** (or menu > **Install app**). |
| iPhone or iPad, Safari | Open the address, tap **Share**, then **Add to Home Screen**, then **Add**. |
| Firefox on a computer | Does not install web apps. Use Chrome or Edge for installing. |

The first time the app loads online, a message confirms "Offline mode ready". From then on it opens without internet.

## 3. Move your existing data (important)

Browsers keep saved data separately for each address. Presets, custom rules and history from the copy you opened as a local file **do not** appear in the installed app automatically:

1. In the old copy: **Export Backup** (downloads a `.json` file).
2. In the installed app: **Import Backup** and choose that file.

Import replaces the installed app's presets and custom rules with the backup's, so do this first, before you create new presets there.

## 4. Updating later

1. Replace the changed files in the repository.
2. In `sw.js`, change `CACHE_VERSION` (for example `promptforge-v2.4.0` to `promptforge-v2.4.1`). Without this change, installed copies may keep the old version.
3. The next time the installed app opens online, it shows "A new version of PromptForge is ready". Reload or reopen it.

## Privacy

The app makes no network requests apart from loading its own files. The service worker ignores every other address.
