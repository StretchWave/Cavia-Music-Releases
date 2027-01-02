<div align="center">

<img src="assets/cavia-logo.svg" alt="Cavia Music logo" width="112" height="112" />

# Cavia Music

**A local-first, editorial music player for Windows and Android.**

Built with Tauri 2, React, TypeScript, and Rust — engineered for fast native playback, clean typography, and keeping your library firmly in your hands.

<p>
  <a href="https://github.com/StretchWave/Cavia-Music-Releases/releases/latest">
    <img src="https://img.shields.io/github/v/release/StretchWave/Cavia-Music-Releases?label=latest&color=FEBD3E&labelColor=08070D&style=flat-square" alt="Latest release" />
  </a>
  <img src="https://img.shields.io/badge/Windows-x64%20(NSIS)-B69BD8?labelColor=08070D&style=flat-square" alt="Windows x64" />
  <img src="https://img.shields.io/badge/Android-ARM64%20(APK)-B69BD8?labelColor=08070D&style=flat-square" alt="Android ARM64" />
  <a href="https://github.com/StretchWave/Cavia-Music-Releases/issues">
    <img src="https://img.shields.io/badge/feedback-issues-3a3742?labelColor=08070D&style=flat-square" alt="Report an issue" />
  </a>
</p>

**[Browse Releases →](https://github.com/StretchWave/Cavia-Music-Releases/releases)**

</div>

---

## Downloads

| Platform | Version | Package | Size | SHA-256 |
| --- | :---: | --- | ---: | --- |
| **Windows 10 / 11 (x64)** | `v2.1.0` | [`Cavia.Music_2.1.0_x64-setup.exe`](https://github.com/StretchWave/Cavia-Music-Releases/releases/download/v2.1.0/Cavia.Music_2.1.0_x64-setup.exe) | 6.65 MiB | `9832BD42C5BF45200E4178FF5C02DC4A49CE6B4668DEA252367E1FC4FA38E12E` |
| **Android (ARM64, 16 KB aligned, signed)** | `v2.1.0` | [`Cavia-android-arm64.apk`](https://github.com/StretchWave/Cavia-Music-Releases/releases/download/v2.1.0/Cavia-android-arm64.apk) | 19.08 MiB | `82BE9C3BF3EBB370FE9B1D25B9EEDDCE8058DF3ED0D2353F762C0D7AE371D136` |

### What's new in v2.1.0 (Windows & Android)

- **Lean release builds (Cavia Dancers temporarily disabled)** — Dancer assets and windows are excluded at build time via opt-in flags (`VITE_ENABLE_DANCERS` / Cargo `cavia-dancers`, both off by default), shrinking the Windows installer from 24.25 MiB to **6.65 MiB** and keeping the Android APK at **19.08 MiB** with zero bundled dancer assets.
- **Public release updater default** — The built-in app updater now defaults to `StretchWave/Cavia-Music-Releases` (instead of the private source repository) and reads from Supabase `public.cavia_app_releases`, so `v2.1.0`+ installations prompt cleanly for future updates (`v2.2.0`+).
- **Android `v2.1.0` release** — Signed ARM64 APK (`versionCode 2001000`, NDK `29.0.14206865`, 16 KB page-size aligned, APK Signature Scheme v2/v3) matching the `v2.0.0` signing key for in-place upgrades, plus `#[cfg(desktop)]` compilation guards.
- **Auth & first-run onboarding** — Added password recovery and Google OAuth support (Supabase Auth) and an updated first-run onboarding flow (with the Cavia Dancers slide hidden while disabled).
- **Desktop Discord Rich Presence** — Opt-in integration in **Settings → Playback** that shares your currently playing track (with playback-speed-adjusted progress bar and Private Session respect) over Discord's local desktop IPC socket. No Discord login or token is required — supply a free 17–20 digit Discord Developer Portal Application ID.
- **Persistent Import History & placeholder workflow** — Spotify and YouTube Music playlist imports persist in **Import History** across restarts (reconciling interrupted jobs cleanly and backfilling existing imported playlists), let you **Add to Liked Songs** while keeping unmatched songs as explicit non-playable placeholders (never synced to the cloud), add manual **Find song** / **Search myself** across local files and YouTube Music, and provide bulk **Select placeholders** / **Remove placeholders** in both Playlists and Liked Songs.
- **Duplicate import card fix & playlist deletion** — Eliminated a state race where starting a playlist import showed two cards (`ACTIVE (2)`) with one stuck at `0%`, and added **Delete playlist** directly inside **⋯ Playlist options**.
- **Safer startup & upgrade handling** — Added a schema guard when an older build encounters a newer SQLite database (leaves user data untouched) and a native Windows error dialog so release startup failures never exit silently.

### Install notes

- **Upgrading from `v2.0.0`:** Existing `v2.0.0` builds trusted only the private source repository, so they cannot auto-detect `v2.1.0` here. Install `v2.1.0` manually once; from `v2.1.0` onward, in-app update prompts use `StretchWave/Cavia-Music-Releases`.
- **Windows:** The NSIS installer is currently unsigned (no Authenticode certificate yet), so Windows SmartScreen may show a warning. Click **More info → Run anyway** only after verifying the SHA-256 checksum above.
  ```powershell
  Get-FileHash ".\Cavia.Music_2.1.0_x64-setup.exe" -Algorithm SHA256
  ```
  - Installing `v2.1.0` over `v2.0.0` keeps your library, playlists, and settings intact.
- **Android:** Signed `v2.1.0` release APK (R8-optimized, `arm64-v8a`, 16 KB page-size aligned, certificate SHA-256 digest `10:2C:D7:3D:1E:A3:72:F4:85:DB:AD:20:BB:4E:82:91:57:32:25:52:DB:D5:53:01:A2:C5:54:DA:E5:76:AC:DB`). Upgrades directly over signed `v2.0.0`. Allow installation from unknown sources when opening the APK.
  - *Upgrading from an older debug-signed build?* Android requires uninstalling the debug build once because the signing certificates differ (uninstalling clears local app data on that device).
  - Verify checksum: `sha256sum Cavia-android-arm64.apk`

> **Platform scope:** Windows and Android are the active targets. macOS and iOS builds are currently deferred; Linux is not targeted.

---

## Features

- **Local-first music library** — Recursively index FLAC, ALAC, MP3, WAV, AAC, M4A, Ogg Vorbis, Opus, AIFF, and WMA folders without moving or uploading your audio files. Includes SHA-256 duplicate/move detection, displaced-recording protection (so replaced files never silently hijack playlist entries), embedded cover art caching, playlists, and liked songs.
- **Native audio playback** — Shared Rust playback contract backed by **Rodio / WASAPI + Symphonia** on Windows and **Media3 ExoPlayer + MediaSessionService** on Android.
  - **True sample-accurate gapless playback** across both Windows and Android.
  - **Equal-power crossfade** (`Off` to `12 s`), variable playback speed, disc swipe scrubbing, deterministic shuffle, repeat (`Off` / `All` / `One`), and durable queue/position restore across restarts.
- **Online search & progressive streaming** — Integrated YouTube Music search and progressive M4A playback with bounded retries, cooldown handling, cache pruning, and offline fallback to verified cached and local tracks. *(Uses undocumented endpoints; availability may change.)*
- **Spotify & YouTube Music playlist import** — Import public playlists with persistent Import History, background track matching, duplicate/order preservation, **Add to Liked Songs**, manual placeholder search/resolution, bulk placeholder removal, and transactional rollback on failure.
- **Discord Rich Presence (desktop)** — Optional local IPC listening status with track/artist/app display modes, speed-aware progress bar, online HTTPS cover art passthrough (local files stay on disk), and Private Session integration.
- **Synchronized lyrics** — Embedded tag priority (`USLT`, millisecond `SYLT`, Vorbis, MP4) with LRCLIB fallback, offline SQLite caching, LRC offset/word-timing parsing, click-to-seek, and speed-aligned highlighting.
- **System media integration** — Windows SMTC metadata/transport integration, desktop system tray keepalive, Android foreground transport notification with a synchronized Like heart button, lock-screen controls, and background playback.
- **Optional cloud sync, Social & Connect** — When configured and signed in: cross-device library sync with durable outbox & tombstones, private listening controls, direct messaging with OS notifications & inline quick replies, interactive music share cards, **Cavia Connect**, and synchronized **Together** listening. Refresh tokens stay in platform secure storage (Windows Credential Manager / Android Keystore), never plaintext SQLite.
- **In-app update checks** — Checks Supabase `public.cavia_app_releases` against `StretchWave/Cavia-Music-Releases` on launch (with **Ignore for 24h**) and in **Settings → About & updates**.
- **Safe upgrades & storage hygiene** — Automatic WAL-aware SQLite snapshots before schema migrations, newer-database compatibility checks, native Windows startup error dialogs, orphaned artwork cleanup tools, and streaming cache controls.
- **Customizable visual system** — *Afterglow* and *Analog* themes, optional dynamic artwork accents, string/groove vs. straight seek bars, standard/compact track spacing, and full / reduced / off motion controls.
- **Cavia Dancers (temporarily disabled)** — Kept in-tree for future re-enablement (`VITE_ENABLE_DANCERS` / Cargo `cavia-dancers`), currently excluded from `v2.1.0` installers.

---

## Screenshots

<sub>Captured cleanly from the v2.0.0 UI with no fabricated tracks or sample music content. Updated v2.1.0 screenshots (including onboarding, Import History, and Discord Rich Presence settings) are pending.</sub>

### Desktop (Windows — 1440×900)

| Library | Search |
| :---: | :---: |
| ![Desktop Library](assets/screenshots/desktop-library.png) | ![Desktop Search](assets/screenshots/desktop-search.png) |

| Playback Settings | Appearance Settings |
| :---: | :---: |
| ![Desktop Playback Settings](assets/screenshots/desktop-settings-playback.png) | ![Desktop Appearance Settings](assets/screenshots/desktop-settings-appearance.png) |

<p align="center">
  <img src="assets/screenshots/desktop-settings-about.png" alt="Desktop About and updates" width="88%" />
</p>

### Mobile (Android — 390×844)

| Library | Search | Settings | Appearance | About |
| :---: | :---: | :---: | :---: | :---: |
| <img src="assets/screenshots/mobile-library.png" alt="Mobile Library" width="160" /> | <img src="assets/screenshots/mobile-search.png" alt="Mobile Search" width="160" /> | <img src="assets/screenshots/mobile-settings-directory.png" alt="Mobile Settings Directory" width="160" /> | <img src="assets/screenshots/mobile-settings-appearance.png" alt="Mobile Appearance Settings" width="160" /> | <img src="assets/screenshots/mobile-settings-about.png" alt="Mobile About" width="160" /> |

---

## App Icon — Dual Resonance

Adaptive vector launcher artwork built for Windows, legacy Android, Android 13+ Material You themed icons, and monochrome status-bar notifications.

<p align="center">
  <img src="assets/icon-preview.png" alt="Cavia Music Dual Resonance icon pack preview" width="82%" />
</p>

---

## Current status & known notes (v2.1.0)

Verified for `v2.1.0`:
- `cargo fmt --check`, `cargo check`, Rust `commands::updates` unit tests (4/4), Node updater/packaging tests (4/4), clean Windows NSIS and Android ARM64 release builds with Cavia Dancers excluded (`0` dancer entries in `dist/` and APK).
- `StretchWave/Cavia-Music-Releases` confirmed embedded in both `cavia-music.exe` and `libcavia_lib.so`.
- Android APK passed `zipalign -c -P 16 4`, `PT_LOAD p_align: 0x4000` (16 KB alignment), and `apksigner verify` (v2/v3, matching the `v2.0.0` certificate digest).
- Published `v2.1.0` rows in Supabase `public.cavia_app_releases` for `windows` and `android`.
- Prior `v2.0.0` verification remains recorded for Android ARM64 streaming, background/screen-off playback, gapless transition (emulator), and non-destructive upgrade/relaunch (Android 17 hardware).

Things still being exercised in real-world daily use:
- Interactive end-to-end walkthrough of the newly rebuilt `v2.1.0` packaged Windows installer and signed Android APK.
- Live Discord Rich Presence handshake with a real Discord Developer Portal Application ID.
- Audible speaker listening checks for crossfade and gapless transitions.
- Wired/Bluetooth output unplug & reconnect, live Windows SMTC seek/next/previous keys, Android calls/audio focus/battery restrictions, physical headset buttons, and real-world slow mobile networks.
- Multi-device hosted cloud sync, messaging, Connect, and Together verification with real accounts.
- Windows Authenticode and Tauri auto-updater signing keys are not yet attached to this build.

Found a bug or rough edge? Please open an issue with your OS/device, app version, and steps to reproduce in **[Issues](https://github.com/StretchWave/Cavia-Music-Releases/issues)**.

---

<div align="center">
  <sub>© 2026 StretchWave · Releases repository only (source code is maintained separately).</sub>
</div>
