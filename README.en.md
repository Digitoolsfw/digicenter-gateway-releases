# DigiCenter Gateway — Releases

Languages: [Español](README.md) · [English](README.en.md) · [Magyar](README.hu.md)

Public repository **for binaries and signed update manifests only** of the
DigiCenter gateway. The source code is not published here.

## Download

- [gateway-1.1.10.exe](gateway-1.1.10.exe)
- [manifest.json](manifest.json) — signed inventory of the current version

Version: **1.1.10**  
SHA-256 of the executable: `d697908639f11f089fe55ea8ccf45f6106b2ca3edaa0089706771b7eb7eacec1`  
Size: `59273364` bytes

**What's new in 1.1.10 (DCCext 0x54 safety):** fixes the timing byte to RZZZZZZZ: R is bit 7 and time (×100 ms) is bits 0–6. The turnout form accepts 1–126, starts at 2 (200 ms), rejects 0 and 127 (127 = permanent-on, coil burnout risk), shows R/milliseconds/data byte and asks for confirmation; polarity changes also require confirmation. LOCO info/Direct and developer-only diagnostics are retained.

## Usage

Put `gateway.exe` in a folder with its `data\` folder (or create the first
administrator from the web UI). Keep your local files: `users.json`,
`board-pass.txt`, `cvtable.json`, `board.json` and `audit.log`. The `.exe` reads
`data\` next to the executable itself.

Startup example (change the board IP if needed):

```powershell
.\gateway.exe --board 192.168.0.102:21105 --listen 8080
```

The web UI is available at `http://127.0.0.1:8080/`. The executable includes the
web interface and the gateway; Node.js is not required.

At startup, the executable opens the web UI in the user's default browser.
This can be disabled with `--no-open` or `DIGICENTER_OPEN_BROWSER=0`.

## Updates

By default the executable checks:

`https://raw.githubusercontent.com/Digitoolsfw/digicenter-gateway-releases/main/manifest.json`

At startup and every 6 hours it checks whether a newer version is available.
Before applying it, it verifies the manifest's Ed25519 signature, the size and
the executable's SHA-256. If a configuration, CV read/write or download is in
progress, the update waits. It then restarts the gateway; local data is
preserved and in-memory sessions are invalidated (you must log in again).
The **DigiCenter settings** page shows the status in a pill ("Updates: up to
date" or "Update available") and an `aria-live` region announces changes to
screen readers. After an automatic restart no new browser tab is opened.

The update manifest is signed with Ed25519, but the executable itself **is not
Authenticode-signed**. Windows may show a SmartScreen warning when downloading
or running it; this does not affect the updater.

Optional environment variables:

- `DIGICENTER_UPDATE_DISABLE=1` — disables update checks.
- `DIGICENTER_UPDATE_URL` — overrides the manifest URL.
- `DIGICENTER_UPDATE_INTERVAL_MS` — changes the check interval.

The private signing key is not in this repo or in the executable. Only the
public half is built into the gateway. Do not edit `manifest.json` by hand unless
you are going to sign it again.
