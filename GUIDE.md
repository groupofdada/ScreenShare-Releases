# ScreenShare P2P — Complete Setup & User Guide

## How Cross-Platform Distribution Works

1. **Started on Android Phone?**
   - Tap **"Also Works on Windows PC"** on the Home screen (or go to **Settings → Windows PC Companion**).
   - Direct APK users land directly on [Latest Releases](https://github.com/groupofdada/ScreenShare-Releases/releases/latest) to grab `ScreenShareP2P-Setup-v1.1.26.1.exe`.
   - Play Store users open [groupofdada.com](https://groupofdada.com) to get the official Windows companion download.

2. **Started on Windows PC?**
   - Run `ScreenShareP2P-Setup-v1.1.26.1.exe` (`~50 MB`, lightweight installer — no bloated APK inside).
   - Need the app on a phone? Click **"Send App to Phone"** inside the Windows app:
     - **If phone is plugged via USB:** Click **Install via USB (ADB)** after it finishes downloading.
     - **No USB cable:** Click **Scan QR on Phone Wi-Fi** and scan with your phone camera (keep phone & PC on the same Wi-Fi/Hotspot).

---

## Connection Modes Priority (Auto Fastest Path)

ScreenShare P2P automatically picks the fastest available transport for any device:

1. **ADB USB / Wireless (`<10ms` latency):** Uses bundled `scrcpy` + `adb` — works even before Accessibility is enabled.
2. **Same Wi-Fi / Hotspot (`port 8282`):** Hardware H.264 stream with zero internet consumption. Includes Phone ↔ PC and Phone ↔ Phone support.
3. **Cross-Network Internet (6-Digit Code):** Connects over WebRTC + Firebase RTDB across separate Wi-Fi networks or 4G/5G mobile data.

---

## Troubleshooting

- **Clicks/Scrolls don't respond over ADB on Redmi / POCO / Xiaomi:**
  Go to `Settings → Additional settings → Developer options` and turn **ON** `USB debugging (Security settings)` (requires Mi Account & SIM active on MIUI/HyperOS).
- **Phone not showing on Same Wi-Fi:**
  Ensure Host clicked **Broadcast My Screen** and Windows Firewall allowed private network access when prompted (or enable the Firewall task during installation).
- **Trusted Reconnect Without Code:**
  Check **"Remember & trust this device for 30 days"** when approving a connection. Future sessions connect in one click from **Devices**. You can revoke trust anytime using the trash icon on the device card or from the active notification.

