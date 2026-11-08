# Aura Studio Documentation Wiki

Welcome to the official documentation wiki for **Aura Studio**, a professional-grade desktop media archiver and stream ingest utility built with Tauri, React, and a local FastAPI and `yt-dlp` sidecar engine.

---

## Table of Contents

1. [Overview & Philosophy](#-overview--philosophy)
2. [Architecture & Process Isolation](#-architecture--process-isolation)
3. [System Requirements & Installation](#-system-requirements--installation)
4. [Core Features & Workflows](#-core-features--workflows)
   - [Ingest Studio & Format Inspector](#ingest-studio--format-inspector)
   - [Gallery Image Scraper & Pagination](#gallery-image-scraper--pagination)
   - [Transfer Queue & Live Telemetry](#transfer-queue--live-telemetry)
   - [Local Media Vault](#local-media-vault)
   - [Studio Preferences & Theme Engine](#studio-preferences--theme-engine)
5. [Advanced Anti-Bot & Cloudflare Bypass](#-advanced-anti-bot--cloudflare-bypass)
6. [Building from Source & Packaging Releases](#-building-from-source--packaging-releases)
7. [Troubleshooting & FAQ](#-troubleshooting--faq)

---

## Overview & Philosophy

Aura Studio was built to solve a very specific problem: managing offline media for a personal homelab server and pulling clean, high-bitrate reference clips for video editing without dealing with ad-ridden web scrapers, annoying popups, or arbitrary resolution caps.

Aura pairs a multi-threaded Python extraction backend inside a native desktop shell with real-time WebSocket telemetry, dynamic stream probing, a full gallery image scraper, and persistent user configuration.

---

## Architecture & Process Isolation

Aura separates UI rendering from heavy disk and network I/O across two isolated processes:

* **Frontend Shell:** React 18, Vite, Tailwind CSS v4, and Framer Motion running inside a native Tauri desktop window. Communicates with the backend via REST for configuration and probing and a persistent WebSocket connection for live byte-stream progress.
* **Sidecar Engine:** A Python FastAPI server (`main.py`) compiled into a standalone Windows executable (`aura-engine.exe`) via PyInstaller. Tauri's Rust core spawns this sidecar silently on launch with hidden console flags and terminates it when the desktop window closes.

```text
aura-downloader/
├── backend/
│   └── main.py              # FastAPI server, WebSocket broadcaster, yt-dlp/gallery-dl hooks & config persistence
└── frontend/
    ├── src/
    │   ├── App.jsx          # Studio UI, stream inspector, image grid, transfer queue, vault and preferences
    │   └── index.css        # Tailwind CSS and theme variable definitions
    └── src-tauri/
        ├── src/main.rs      # Rust process manager for spawning and killing the Python sidecar
        └── tauri.conf.json  # Application bundle and window configuration
```

---

## System Requirements & Installation

### Prerequisites
Before running or compiling Aura Studio from source, make sure you have the following installed on your system:
1. **Node.js (v18 or higher):** Required for frontend dependencies.
2. **Python (v3.10 or higher):** Required for the FastAPI backend engine. *Make sure to check "Add Python to PATH" during installation.*
3. **Rust and Cargo:** Required for compiling the Tauri desktop shell (`winget install Rustlang.Rustup`).
4. **FFmpeg:** Required for merging video/audio streams and transcoding. Add the `bin` folder to your Windows System PATH.
5. **gallery-dl:** Required for image gallery scraping (`pip install --upgrade gallery-dl`).

### Running Locally for Development
1. **Start the Backend Engine:**
   ```cmd
   cd backend
   pip install fastapi uvicorn yt-dlp websockets pydantic curl_cffi requests gallery-dl
   python main.py
   ```
2. **Start the Tauri Desktop Shell:**
   ```cmd
   cd frontend
   npm install
   npx tauri dev
   ```

---

## Core Features & Workflows

### Ingest Studio & Format Inspector
* **Live Codec & Resolution Probing:** Automatically inspects target URLs before downloading to display available resolution tiers, framerates, video codecs (`AVC1`, `VP9`, `AV01`), dynamic range (`HDR`/`SDR`), and estimated file sizes.
* **Timecode Sub-Clip Extraction:** Slice specific timestamp ranges directly from long-form VODs, lectures, or streams using frame-accurate cuts without downloading the entire file.
* **Interactive Playlist Batch Picker:** Automatically detects playlists, channels, or multi-part feeds, letting you check or uncheck individual videos, filter by title, invert selections, and batch-queue them with your chosen export profile.
* **Global Paste Shortcut (`Ctrl+V`):** Press `Ctrl+V` anywhere in the Ingest Studio or Image Scraper workspace to immediately parse and probe a copied stream link.

### Gallery Image Scraper & Pagination
* **Full-Resolution Image Harvesting:** Powered by `gallery-dl` and automated HTML fallback scrapers to harvest complete photo albums, sets, and multi-image galleries.
* **Memory-Safe Pagination:** Configurable pagination (`12`, `24`, `48`, or `96` images per page) ensures zero UI lag or freezing when browsing massive 500+ image galleries.
* **Parallel Batch Downloader:** Utilizes an adjustable async worker pool (`1x` to `8x` threads) to download full-resolution images concurrently into dedicated vault subfolders.
* **Immersive Lightbox Preview:** Inspect full images in a zoomable lightbox with keyboard arrow navigation (`Left`/`Right`) and quick-selection (`Spacebar`).

### Transfer Queue & Live Telemetry
* Real-time WebSocket telemetry tracking download speeds in MB/s, downloaded megabytes, formatted ETA, and percentage completion.
* Ability to cancel active downloads, clear completed jobs, or retry failed transfers directly from session memory.

### Local Media Vault
* Built-in disk browser that indexes your output directory with category filters (*Video*, *Audio*, *Images*), search filtering, sorting (*Newest*, *Largest*, *Name*), size telemetry, and one-click file management.

### Studio Preferences & Theme Engine
* **8 Professional Studio Themes:** *Obsidian Dark*, *OLED Pitch Black*, *Broadcast Slate*, *Tokyo Night*, *Catppuccin Mocha*, *Dracula Studio*, *Matrix Terminal*, and *Daylight Studio*.
* **6 Accent Palettes:** *Studio Mono*, *Signal Emerald*, *Broadcast Cyan*, *Electric Violet*, *Cinema Amber*, and *Crimson Master*.
* **Audio Synthesizer:** Web Audio API sound feedback with customizable sound profiles (*Harmonic Chime*, *Analog Synth*, *Minimal Click*) and volume sliders.

---

## Advanced Anti-Bot & Cloudflare Bypass

Aura integrates **`curl_cffi`** Chrome TLS fingerprinting and an automated off-screen Chromium CDP browser fallback. When a streaming site or gallery enforces Cloudflare JavaScript challenges or Turnstile walls, Aura automatically evaluates the challenge, extracts the master `.m3u8` playlist, and passes valid session cookies directly to `yt-dlp`.

---

## Building from Source & Packaging Releases

To package both the Python backend and Tauri frontend into a single standalone `.exe` release or `.msi` installer:

1. **Compile the Python Sidecar:**
   ```cmd
   cd backend
   pyinstaller --onefile --noconsole --collect-all curl_cffi --hidden-import=yt_dlp.networking._curlcffi --name aura-engine main.py
   mkdir ..\frontend\src-tauri\bin 2>nul
   copy /Y dist\aura-engine.exe ..\frontend\src-tauri\bin\aura-engine-x86_64-pc-windows-msvc.exe
   ```
2. **Build the Tauri Installer:**
   ```cmd
   cd ..\frontend
   npx tauri build
   ```

---

## Troubleshooting & FAQ

* **Q: Port 8000 Address Already in Use?**
  A: Kill any lingering background Python processes by running `taskkill /F /IM python.exe` or waiting a few seconds for Windows to release TIME_WAIT sockets.
* **Q: File Lock Error during Tauri Build?**
  A: Ensure `aura-engine.exe` is not running in Task Manager before running `npx tauri dev` or `npx tauri build`.