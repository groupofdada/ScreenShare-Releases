# ScreenShare P2P — Official Releases (Android + Windows PC)

**Zero-server, privacy-first screen mirroring & remote control** across **Android ↔ Android** and **Android ↔ Windows PC**.

> **Latest Release:** [`v1.1.26.11`](https://github.com/groupofdada/ScreenShare-Releases/releases/latest) · **Website:** [groupofdada.com](https://groupofdada.com)

---

## Downloads (Latest Release)

| Platform | File | Who Needs It |
|---|---|---|
| **Windows 10 / 11 (x64)** | `ScreenShareP2P-Setup-v1.1.26.1.exe` | Standard Windows installer (creates Desktop shortcut & Firewall rule option) |
| **Windows 10 / 11 Portable** | `ScreenShareP2P-Portable-v1.1.26.1.zip` | Unzip and run `ScreenShareP2P.exe` without installing |
| **Android (11 – 16)** | `app-direct-release.apk` | Direct Android installer (Universal ARM/ARM64 APK) |

> **Slim On-Demand Distribution:** You do **not** have to hunt separately for the phone APK if you already installed the Windows app. Open **ScreenShare P2P** on Windows and click **"Send App to Phone"** — it automatically downloads the latest Android APK on demand and installs it via **USB** or **Wi-Fi QR Code**.

---

## Quick Start Guide

### 1. Control Android From Windows PC

#### Option A — USB or Wireless ADB (Fastest Path, Zero Lag)
1. Enable **Developer Options → USB Debugging** on your Android phone.
   - **Xiaomi / Redmi / POCO (MIUI / HyperOS):** Also turn ON **USB debugging (Security settings)** in Developer Options so mouse clicks and keyboard typing work.
2. Plug the phone into your PC (or click **Wireless ADB** once USB-connected).
3. Click **Mirror Now** on that phone card — or click **Mirror All ADB** to mirror multiple phones tiled side by side.

#### Option B — Same Wi-Fi or Mobile Hotspot (No Cable, Zero Internet)
1. Open **ScreenShare P2P** on your phone and tap **Broadcast My Screen**.
2. On Windows, the phone automatically appears under **Devices** with **`Same Wi-Fi • Fast LAN Ready`**.
3. Click **Connect** and tap **Allow Control** on the phone (only needed the first time; remembered securely for 30 days).

#### Option C — Different Networks / 4G / 5G Mobile Data
1. On your phone, tap **Broadcast My Screen** to generate a **6-digit Pairing Code**.
2. On Windows, enter the 6-digit code in **Connect Any Network** and click **Connect**.
3. Confirm **Allow Control** on your phone.

### 2. Phone-to-Phone Mirroring (Android ↔ Android)
1. Install ScreenShare P2P on both phones (or beam it from Windows via **Send App to Phone → Show QR Code**).
2. On the Host phone, enable Accessibility Remote Touch when prompted (`Settings → Accessibility → Downloaded apps → ScreenShare P2P`) if you want remote taps/swipes.
3. Tap **Broadcast My Screen** on the Host phone, then connect from the other phone via **Devices** (auto-picks Same Wi-Fi) or **Connect by Code**.

---

## Documentation & Support
- Full Step-by-Step Guide: [`GUIDE.md`](GUIDE.md)
- Website & Privacy Policy: [https://groupofdada.com/privacy/screenshare](https://groupofdada.com/privacy/screenshare)
- Terms of Use: [https://groupofdada.com/terms/screenshare](https://groupofdada.com/terms/screenshare)
- Support: `support@groupofdada.com` · WhatsApp: `+91 90642 55653`

