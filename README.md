# reisift-inbox

Release builds of the **ReiSift + Reireply SMS inbox** browser extension: read and send Reireply texts inside ReiSift without leaving it.

This repository only holds **built releases**. The source code is private.

## Get it

Open **[Releases](../../releases/latest)** and download:

| File | For |
|---|---|
| `reisift-reireply-sms-chromium-<version>.crx` / `.zip` | Chrome, Edge, Brave, Kiwi (Android) |
| `reisift-reireply-sms-firefox-<version>.zip` | Firefox |
| `SHA256SUMS.txt` | checksums to verify the download |

Chrome/Edge/Brave: open the extensions page, turn on Developer mode, then load the unzipped folder (or install the CRX where your browser allows it).
Kiwi: `kiwi://extensions` > Developer mode > **+ (from .zip/.crx/.user.js)**.

## Update feed

Every release also publishes `version.json` and `update.xml`. The extension's server reads
`https://github.com/Mustafahubs/reisift-inbox/releases/latest/download/version.json` (a static file, not the GitHub API) to show an
"Update available" notice. `update.xml` is the update manifest for browsers that install the CRX under a force-install policy.
