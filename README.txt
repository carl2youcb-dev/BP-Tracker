# Blood Pressure Tracker — PWA (v2, safer SW)

This version uses a safer **network‑first** Service Worker with automatic cache busting.
If anything looks stale after publishing, just refresh once.

## Upload (no command line)
1) Create a **public** repo on GitHub (e.g., `bp-tracker`), tick **Add a README**.
2) **Add file → Upload files** → drag all files from this folder (not the folder itself).
3) **Commit changes**.

## Enable Pages
1) **Settings → Pages** → Source: `main`, Folder: `/ (root)` → **Save**.
2) Your site: `https://<your-username>.github.io/<repo-name>/`

## Install
- **Android (Chrome):** ⋮ → **Install app** (or **Add to Home screen**)
- **iPhone (Safari):** Share → **Add to Home Screen**

## Troubleshooting
- **Functions stopped working after deploy?** Likely a cached old file.
  - Open the site → **Refresh** (pull‑to‑refresh on mobile) once.
  - Or in Chrome mobile: **⋮ → Site settings → Clear & reset** for the site.
- **External CDNs** (e.g., Chart.js) are not cached; they load when online.