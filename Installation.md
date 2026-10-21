# Installation

> 🇫🇷 Version française : [[Installation (FR)|Installation-FR]]

## macOS (Apple Silicon) — recommended

1. Download **[Snitch-1.0.5-macos-arm64.zip](https://github.com/aixisstudio/Snitch/releases/download/v1.0.5/Snitch-1.0.5-macos-arm64.zip)** from the [releases page](https://github.com/aixisstudio/Snitch/releases) — or `brew install --cask aixisstudio/tap/snitch` (auto-removes quarantine).
2. Unzip and drag `Snitch.app` to `/Applications`.
3. **The build is unsigned** (no Apple Developer certificate). macOS will block it on first open:
   - Right-click the app → **Open** → confirm **Open** in the dialog, **or**
   - System Settings → Privacy & Security → **Open Anyway**.
4. Live packet capture needs elevated privileges — the app asks for your password (sudo) once when capture starts. This is inherent to libpcap/BPF, same as Wireshark or Little Snitch.

> Just want a look? Snitch has a **demo mode** (`SNITCH_DEMO=1`) with synthetic traffic — no root required. See [[Usage Guide|Usage-Guide]].

## Linux — Docker

The Docker deployment is for Linux: capture works via `network_mode: host`, so the container sees real host traffic.

```bash
git clone https://github.com/aixisstudio/Snitch.git snitch
cd snitch
sudo docker compose up --build
```

Then get the API token (printed once in the backend logs, or `cat data/api_token.txt`) and open **http://localhost:8000/?token=TOKEN** in your browser.

Background mode: `sudo docker compose up -d --build`

**Docker limitations**
- Process attribution is limited to container processes (host PIDs are not shared by default).
- The LAN scanner may be unavailable on some network configurations.
- ⚠️ Docker Desktop on macOS/Windows runs inside a VM and **cannot** capture host traffic — use the native app on those platforms.

## Windows — supported since v1.0.5

**winget:** a package is [under review by Microsoft](https://github.com/microsoft/winget-pkgs/pull/455520) — once merged: `winget install aiXisStudio.Snitch` (installs the portable backend + Npcap dependency).

**One-click installers (from v1.0.6):** CI builds two `.exe` installers on every tag — **Snitch Setup** (Electron NSIS: native window, tray, built-in Npcap check, UAC prompt at launch) and **Snitch-Lite-Setup** (Inno Setup: backend only, UI opens in the browser). Both install to Program Files and need [Npcap](https://npcap.com/) for live capture — the installer detects it and points to the official download page (Npcap is never bundled: its free license forbids redistribution).

**Prebuilt backend (manual):** download `snitch-backend-windows-latest.tar.gz` from the [latest release](https://github.com/aixisstudio/Snitch/releases/latest), extract it, install [Npcap](https://npcap.com/), then run `snitch-backend.exe` **as Administrator** — it prints the API token once. Open `http://127.0.0.1:8000/?token=TOKEN` in your browser, or pair it with the Electron app.

The packaged app now boots and captures correctly on Windows: `console=False` startup crash fixed, and the capture picks the interface carrying the default route (no more `vEthernet (WSL)` showing 0 external hosts).

**Build from source** — Requirements: Python 3.11+, Node.js 18+, [Npcap](https://npcap.com/) installed, and an **Administrator** terminal (raw packet capture needs it).

```powershell
# Backend — API at http://127.0.0.1:8000
cd backend
pip install -r requirements.txt
python run_backend.py   # prints the API token once

# Frontend (separate terminal) — UI at http://localhost:5173/?token=TOKEN
cd frontend
npm install
npm run dev

# Electron (optional, admin terminal) — token injected automatically
cd electron
npm install
set VITE_DEV=1
npx electron .
```

## Build the macOS installer yourself

```bash
# 1 — Compile the backend (PyInstaller)
cd backend
pip install pyinstaller
pyinstaller backend.spec --distpath ../dist/backend

# 2 — Build the frontend
cd frontend
npm run build

# 3 — Build the Electron app
cd electron
npm run build:dir
```

Output: `dist/installer/mac-arm64/Snitch.app`.

## Where your data lives

| Path | Contents |
|---|---|
| `~/Library/Application Support/Snitch/` (macOS) or `data/` | SQLite DB (`snitch.db`), logs, `api_token.txt`, extracted GeoIP DBs |

Everything stays on your machine — see [[Security & Privacy|Security-and-Privacy]].
