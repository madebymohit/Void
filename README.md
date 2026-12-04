# VOID•

> **A Nothing OS–inspired native Android music player powered silently by your own Windows PC over Wi-Fi & 5G.**
> Built from scratch in 72 hours — **MadeBYMOhit**.

---

## Downloads (v1.0.0)

Grab both files from the **[Releases](https://github.com/madebymohit/Void/releases/latest)** page (or use the interactive guide at **[void-madebymohit.netlify.app](https://void-madebymohit.netlify.app)**):

| File | Platform | What it does |
|---|---|---|
| **`VOID-android.apk`** | Android 10+ | Native Jetpack Compose music player + 3 rotating vinyl home widgets |
| **`VOID-PC-Setup.msi`** | Windows 10 / 11 (64-bit) | Native 1-click Windows Installer (`540 KB`) |

---

## Features

- **Nothing OS Design Language** — Spinning vinyl disc, 60-dot circular glyph timeline, 16-band dot-matrix EQ, square-dot `VOID•` identity, and automatic System Dark / Light mode.
- **3 Rotating Home-Screen Widgets** — `VOID Vinyl Disc` (2×2 with Left/Center/Right touch zones), `VOID Mini Bar` (4×1), and `VOID Player` (4×2) with smooth 24-frame rotation.
- **Full Playback Control** — Synced live lyrics (`-0.5s / +0.5s` offset), drag-to-reorder **Up Next** queue (`Play Next`, `Add to Queue`, `Remove`), Like sync, Search, Library, and Daily Listening Telemetry.
- **Silent PC Streaming Engine** — Runs an isolated, extensionless Chrome DevTools Protocol (CDP) YouTube Music engine hidden off your taskbar, captures 48kHz stereo via VB-Cable, and streams 96–320 kbps MP3 over batched binary WebSockets.
- **Zero Cloud Servers, Zero Subscriptions** — Connects directly to your own Windows PC over local Wi-Fi or anywhere on 4G/5G via free **Tailscale**.

---

## 4-Step Setup (Under 5 Minutes)

### Step 1 — Install Silent Audio Cable (Windows PC)
1. Download and install the free **[VB-Cable Virtual Audio Device](https://vb-audio.com/Cable/)**.
   *(Extract ZIP → right-click `VBCABLE_Setup_x64.exe` → **Run as Administrator** → Install Driver → reboot if asked.)*
2. *(Optional — for 4G/5G away from home)* Install **[Tailscale](https://tailscale.com/download/windows)** on your PC and **[Tailscale](https://play.google.com/store/apps/details?id=com.tailscale.ipn)** on your Android phone, signed into the same account.

### Step 2 — Run `VOID-PC-Setup.msi` (Windows PC)
1. Double-click **`VOID-PC-Setup.msi`** → click **Next → Install → Finish**.
2. Wait ~20 seconds while it installs Node audio packages and automatically opens the VOID Dashboard (`http://127.0.0.1:8765`).
   - Auto-installs Node.js LTS (if missing) and audio packages (`ws` + `ffmpeg-static`).
   - Adds Windows Firewall TCP port `8765` and auto-start tray launcher.
   - Opens the VOID Dashboard (`http://127.0.0.1:8765`) and displays your **Hub URL** and **Pairing PIN**.

### Step 3 — Sign Into YouTube Music Once + Route Silent Audio (Windows PC)
1. In the bottom-right Windows System Tray (`^`), right-click the **red VOID icon** → click **Show YouTube Music Window**.
2. Sign into your YouTube Music account once, play any track for 2 seconds so Windows registers the audio session, then right-click the tray icon → **Hide YouTube Music Window**.
3. Open **Windows Settings → System → Sound → Volume mixer** → find **Microsoft Edge** (VOID's isolated player) and set Output Device to **`CABLE Input (VB-Audio Virtual Cable)`**.
   *(Your PC speakers stay 100% silent while VOID captures crisp 48kHz stereo audio from `CABLE Output`!)*

### Step 4 — Install `VOID-android.apk` & Connect (Android Phone)
1. Transfer **`VOID-android.apk`** to your Android phone and install it *(allow "Install unknown apps" when prompted)*.
2. Open **VOID•** → tap the **HUB** tab (far-right icon in the bottom dock).
3. Enter your **Hub URL** (your Tailscale URL `http://100.x.y.z:8765` for anywhere 5G, or Wi-Fi URL `http://192.168.x.x:8765` for home Wi-Fi) and your **Pairing PIN** from Step 2.
4. Tap **SAVE & CONNECT** → switch to **PLAY** or **LIB** and hit play!

---

## Troubleshooting

- **Phone says "Offline" / won't connect?**
  - Make sure the red **VOID** icon is running in your PC System Tray.
  - If on 4G/5G, confirm **Tailscale** is connected on both PC and phone and you used the `100.x.y.z:8765` URL.
  - Check Windows Defender Firewall allows **TCP port 8765**.
- **Track plays on PC, no audio on phone?**
  - Open `http://127.0.0.1:8765` on your PC → verify **Audio Capture Device** is set to **`CABLE Output (VB-Audio Virtual Cable)`**.
  - Check **Windows Volume Mixer** that VOID's Edge output is routed to **`CABLE Input`**.
- **PC sleeps when I'm away from home?**
  - In **Windows Settings → System → Power & battery**, set *"Put my device to sleep"* to **Never** (when plugged in).

---

## Architecture

```text
[Isolated Edge CDP :9223]  ──►  [VB-Cable 48kHz Stereo]  ──►  [FFmpeg LAME MP3]
                                                                      │
                                                       Batched Binary WebSocket (/ws/audio)
                                                                      │
                                                        Tailscale 5G / Local Wi-Fi
                                                                      ▼
[Android Media3 + Widgets]  ◄──  [Hardware MediaCodec + AudioTrack]  ◄──  [VOID Android App]
```

---

## Credits

Designed & built from scratch by **MOhit** (`MadeBYMOhit`).
- Started: **Nov 30, 2026 — 02:26 AM IST**
- Shipped: **Dec 03, 2026 — 04:57 AM IST**

*Note: VOID is an independent community-built project inspired by Nothing OS design language and is not affiliated with Nothing Technology Limited or Google/YouTube.*
