# qto-dist — update channel for QTO 🌐

Public distribution channel for the **QTO — Quick Travel Overseas** Brave/Chrome
extension. This repo holds **no source code and no secrets** — only:

- `updates.xml` — the Omaha/gupdate manifest Brave polls for OTA updates
- `qto-<version>.crx` — the signed, packed extension
- `qto-policy.reg` — one-time Windows policy to force-install + enable auto-update

> Source code lives in the **private** repo `jaslr/qto`. Proxy credentials are **not**
> baked into the `.crx`; you enter them once in the extension's Settings.

Served over HTTPS via GitHub Pages: <https://jaslr.github.io/qto-dist/>

## Install (one time)

1. Download **[`qto-policy.reg`](https://jaslr.github.io/qto-dist/qto-policy.reg)** → double-click → **Yes** to the admin prompt.
2. Fully quit Brave (check the tray) and reopen it.
3. Brave force-installs QTO from `updates.xml` and pins it. Open the popup → **Settings** → enter your proxy `username`/`password` once → **Save**.

## Updates (automatic, forever)

Brave periodically polls `updates.xml`. When a newer `version` is published here, it
auto-downloads and applies the new `.crx` — no action from you. Your saved credentials
and on/off state persist across updates.

Current published version: **0.1.1** · Extension ID: `lgblbnakhhpmpacfbdacilkedldlpalg`
