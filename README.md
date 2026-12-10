# ScreenShare P2P — Official Releases & Complete Setup Guide

**Zero-server, privacy-first screen mirroring & remote control** across **Android ↔ Android** and **Android ↔ Windows PC**.

> **Latest Release:** [`v1.1.26.11`](https://github.com/groupofdada/ScreenShare-Releases/releases/latest) · **Website:** [groupofdada.com](https://groupofdada.com)

---

## Downloads (Latest Release)

| Platform | File | Who Needs It |
|---|---|---|
| **Windows 10 / 11 (x64)** | `ScreenShareP2P-Setup-v1.1.26.1.exe` | Standard Windows installer (creates Desktop shortcut & optional Firewall rule) |
| **Windows 10 / 11 Portable** | `ScreenShareP2P-Portable-v1.1.26.1.zip` | Unzip and run `ScreenShareP2P.exe` without installing |
| **Android (11 – 16)** | `app-direct-release.apk` | Direct Android installer (Universal ARM/ARM64 APK) |

---

## How On-Demand Distribution Works

1. **Started on Windows PC?**
   - Install lightweight **`ScreenShareP2P-Setup-v1.1.26.1.exe`** (`~50 MB`, zero bundled APK bloat).
   - Need the app on a phone? Click **"Send App to Phone"** inside the Windows app — it automatically downloads the latest Android APK on demand:
     - **With USB cable:** Click **Install via USB (ADB)**.
     - **Without USB cable:** Click **Scan QR on Phone Wi-Fi** and scan the QR code with your phone camera (keep phone & PC on the same Wi-Fi/Hotspot).

2. **Started on Android Phone?**
   - Tap **"Also Works on Windows PC"** on the Home screen (or go to **Settings → Windows PC Companion**).
   - Direct APK users land directly on [Latest Releases](https://github.com/groupofdada/ScreenShare-Releases/releases/latest) to grab `ScreenShareP2P-Setup-v1.1.26.1.exe`.
   - Play Store users open [groupofdada.com](https://groupofdada.com) to get the official Windows companion download.

---

## Connection Modes Priority (Auto Fastest Path)

ScreenShare P2P automatically chooses the fastest available transport for every device under **Devices**:

### 1. USB or Wireless ADB (`<10ms` Latency — Fastest Path)
1. Turn on **Developer Options → USB Debugging** on your Android phone.
   - **Xiaomi / Redmi / POCO (MIUI / HyperOS):** Also enable **`USB debugging (Security settings)`** in Developer Options so Windows mouse clicks, drags, and keyboard typing work over ADB.
2. Plug the phone into your PC (or click **Wireless ADB** once USB-connected).
3. Click **Mirror Now** on that phone card — or click **Mirror All ADB** to mirror multiple phones side by side.

### 2. Same Wi-Fi or Mobile Hotspot (Zero Internet, Port `8282`)
1. Open **ScreenShare P2P** on the Host phone and tap **Broadcast My Screen**.
2. On Windows or the second phone, the Host appears under **Devices** with **`Same Wi-Fi • Fast LAN Ready`**.
3. Click **Connect** and tap **Allow Control** on the Host phone (only needed the first time; remembered securely for 30 days).

### 3. Different Networks / 4G / 5G Mobile Data (6-Digit Pairing Code)
1. On the Host phone, tap **Broadcast My Screen** to generate a **6-digit Pairing Code**.
2. On Windows or the second phone, enter the 6-digit code in **Connect Any Network** / **Connect by Code** and click **Connect**.
3. Confirm **Allow Control** on the Host phone.

### Phone-to-Phone Mirroring (Android ↔ Android)
1. Install ScreenShare P2P on both phones (or beam it from Windows via **Send App to Phone**).
2. On the Host phone, enable Accessibility Remote Touch when prompted (`Settings → Accessibility → Downloaded apps → ScreenShare P2P`) to allow remote taps, swipes, scroll, and hardware keys.
3. Connect cleanly via **Devices** (auto-picks Same Wi-Fi) or **Connect by Code**.

---

## Troubleshooting

- **Clicks/Scrolls don't respond over ADB on Redmi / POCO / Xiaomi:**
  Go to `Settings → Additional settings → Developer options` and turn **ON** `USB debugging (Security settings)`.
- **Phone not showing on Same Wi-Fi:**
  Ensure Host clicked **Broadcast My Screen** and Windows Firewall allowed Private Network access when prompted (or tick the Firewall rule option during installation).
- **One-Tap Trusted Reconnect Without Code:**
  Check **"Remember & trust this device for 30 days"** when approving a first-time connection. Revoke trust anytime using the trash icon on the device card or from the active notification.

---

## Legal & Support
- **Privacy Policy:** [https://groupofdada.com/privacy/screenshare](https://groupofdada.com/privacy/screenshare)
- **Terms of Use:** [https://groupofdada.com/terms/screenshare](https://groupofdada.com/terms/screenshare)
- **Support Email:** `support@groupofdada.com` · **WhatsApp:** [+91 90642 55653](https://wa.me/919064255653)
