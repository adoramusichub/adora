<div align="center">

<img src="./logo.png" alt="Adora Logo" width="130" />

# Adora
### *Acoustic Sanctuary, Reimagined.*

Official home for **Adora** releases & downloads across Android, Windows, and Linux.

[![Latest Release](https://img.shields.io/github/v/release/adoramusichub/adora?color=4F694C&label=Latest%20Release)](https://github.com/adoramusichub/adora/releases/latest)
[![Android](https://img.shields.io/badge/Android-APK-7C9372.svg?logo=android)](https://github.com/adoramusichub/adora/releases/latest)
[![Windows](https://img.shields.io/badge/Windows-EXE%20%7C%20MSI-4F694C.svg?logo=windows)](https://github.com/adoramusichub/adora/releases/latest)
[![Linux](https://img.shields.io/badge/Linux-RPM%20%7C%20DEB%20%7C%20AppImage-7C9372.svg?logo=linux)](https://github.com/adoramusichub/adora/releases/latest)

---

### [📥 Click Here to Download Latest Release](https://github.com/adoramusichub/adora/releases/latest)

</div>

---

## ✦ Platform Downloads & Packages

| Platform | Format | Size | Description | Download |
| :--- | :--- | :--- | :--- | :--- |
| **Android** | `.apk` | `~9.4 MB` | Background playback, lock-screen `MediaStyle` controls, punch-hole camera capsule alerts, and deep-link share support. | [**Download APK**](https://github.com/adoramusichub/adora/releases/latest) |
| **Windows** | `.exe` / `.msi` | `~5–6 MB` | Windows 10/11 standalone NSIS installer & MSI package. | [**Download Windows**](https://github.com/adoramusichub/adora/releases/latest) |
| **Linux (Fedora / RHEL / Nobara)** | `.rpm` | `~6 MB` | Native system runtime for the fastest performance and frosted-glass UI. | [**Download RPM**](https://github.com/adoramusichub/adora/releases/latest) |
| **Linux (Ubuntu / Debian / Mint)** | `.deb` | `~6 MB` | Native system package for Debian-based distributions. | [**Download DEB**](https://github.com/adoramusichub/adora/releases/latest) |
| **Linux (Portable Fallback)** | `.AppImage` | `~147 MB` | Self-contained portable package for any Linux distro (no install required). | [**Download AppImage**](https://github.com/adoramusichub/adora/releases/latest) |

---

## ✦ Everything Adora Can Do

* **Studio-Grade Audio & Instant Tap-to-Play:** High-quality streaming with smart pre-fetching for instant playback response.
* **True Offline Vault (Airplane Mode Ready):** Save songs, entire playlists, cover art, and synced lyrics directly to your device with live download progress.
* **Adora Sync Rooms:** Listen together in real time with friends, complete with host approval queues and live reactions.
* **Adora Connect (Multi-Device Control):** Seamlessly hand off playback or remotely control your laptop, phone, or web player with smart queue mirroring.
* **Smart Queue Priority & Drag Auto-Scroll:** Manually queued tracks stay in exact FIFO order ahead of Play All / Shuffle, with smooth drag-and-drop reordering and edge auto-scrolling.
* **Playlist & Local Audio Imports:** Import your favorite playlists or play local audio files straight from your device (**MP3, WAV, FLAC, M4A, AAC, OGG, Opus, WebM**).
* **Adora Cloud & Share Links:** Upload supported local tracks to the cloud (Private, Link Only, or Public) and share songs or playlists via permanent links with **Regenerate / Revoke** controls and **"Open in Adora App"** support.
* **Synchronized Dual-Script Lyrics:** Real-time scrolling lyrics with automatic transliteration support for **Tanglish, Hinglish, and Teluglish**.
* **Cross-Device Sync & History:** Keep your playlists, favorites, recently played songs, playlists history, and preferences automatically synced across every device.
* **Sleep Timer:** Automatically stop playback after a countdown or at the end of the current track with a gentle fade-out.
* **Native Android Background Controls:** True Foreground Service with notification shade controls, lock-screen artwork, and punch-hole capsule alerts.
* **Cool Mobile Mode & Smooth Desktop UI:** Battery- and heat-conscious mobile playback plus crisp frosted-glass desktop rendering.
* **Verified In-App Auto-Updates:** Built-in update notifications with HTTPS allowlisting and `SHA256SUMS.txt` integrity verification — plus zero-password in-place updates on Linux portable native setups.

---

## 📲 Installation Guides

### Android
1. Download **`Adora.apk`** from the [Latest Release](https://github.com/adoramusichub/adora/releases/latest).
2. Tap the downloaded file on your phone.
3. If prompted with *"Install unknown apps"*, tap **Settings** and enable **Allow from this source**.
4. Tap **Install** and enjoy!

> **Permissions Tip:** On Android 13+, allow Notifications when prompted so background playback and lock-screen controls work smoothly.

### Windows
1. Download the `.exe` (`x64-setup.exe`) or `.msi` installer from the [Latest Release](https://github.com/adoramusichub/adora/releases/latest).
2. Run the installer and launch **Adora**.

### Linux
* **Fedora / RHEL / Nobara:**
  ```bash
  sudo dnf install ./Adora-*-1.x86_64.rpm
  ```
* **Ubuntu / Debian / Mint / Pop!_OS:**
  ```bash
  sudo apt install ./Adora_*_amd64.deb
  ```
* **Optional — Passwordless In-App Updates on Fedora:**
  ```bash
  sudo dnf install webkit2gtk4.1
  mkdir -p ~/Applications /tmp/adora-rpm
  cd /tmp/adora-rpm && rpm2cpio ~/Downloads/Adora-*-1.x86_64.rpm | cpio -idmu
  install -m 755 usr/bin/adora ~/Applications/adora
  rm -rf /tmp/adora-rpm
  ```
  Run `~/Applications/adora` — future in-app updates download, verify, swap, and restart with zero `sudo` password.
* **Portable Fallback (`.AppImage`):**
  ```bash
  chmod +x Adora_*_amd64.AppImage
  ./Adora_*_amd64.AppImage
  ```

---

## 💬 Bug Reports & Feedback

Found a bug, crash, or audio issue? Let us know here:
👉 **[Open an Issue](https://github.com/adoramusichub/adora/issues)**

---

<div align="center">

<sub>**Adora — Acoustic Sanctuary.** Built for seamless, high-fidelity listening across every device.</sub>

</div>
