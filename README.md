# ScreenShare P2P — Official Releases 📱⚡

[![Android](https://img.shields.io/badge/Android-11%20to%2016%20(API%2030--36)-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com)
[![Version](https://img.shields.io/badge/Latest%20Release-v1.1.26.6-00D2FF?style=for-the-badge)](https://github.com/groupofdada/ScreenShare-Releases/releases/latest)
[![16 KB Aligned](https://img.shields.io/badge/Memory-16%20KB%20Page%20Aligned-success?style=for-the-badge)](https://developer.android.com/guide/practices/page-sizes)
[![Cost](https://img.shields.io/badge/%E2%82%B90%20Server-Hybrid%20P2P-critical?style=for-the-badge)](https://groupofdada.com)

> **Official Public APK Distribution Repository** for **ScreenShare P2P** by [Group of Dada](https://groupofdada.com) (Sudip Pal).  
> Source code is maintained privately; this repository distributes only signed release APKs and release notes.

---

## ⬇️ Download Latest APK

👉 **[Download ScreenShare P2P v1.1.26.6 APK](https://github.com/groupofdada/ScreenShare-Releases/releases/latest)**

- **File:** `ScreenShare-P2P-v1.1.26.6.apk` (`48.57 MB`)
- **Version:** `1.1.26.6` (`versionCode: 1`)
- **SHA-256:** `EBBFBE8C0E072340ED5695CF566C103A433474D5A20D9F76CDEB19D21F421D0D`

### Installation Steps
1. Download **`ScreenShare-P2P-v1.1.26.6.apk`** from the [Releases](https://github.com/groupofdada/ScreenShare-Releases/releases) page.
2. Open the APK on your Android phone (Android 11 to Android 16) and allow **Install unknown apps** if prompted.
3. To allow remote touch/swipe control on the phone being controlled, enable **ScreenShare P2P** in **Settings → Accessibility**.

---

## ✨ What's New in v1.1.26.6

* **1-Month Trusted Devices & Last Connected History**:
  * After your first manual **Allow Control** confirmation, both phones establish a 30-day Keystore-encrypted trust bond (`AES-256-GCM` + `HMAC-SHA256`).
  * Both phones display a **Last Connected Devices** list (`Trusted • Xd left` badge, relative time, instant **Connect** and **Revoke** buttons).
  * Next time the host simply taps **Broadcast My Screen**, the trusted peer connects directly from history—zero pairing code and zero repeated confirmation popups.
* **Live 45s Trust Confirmation Countdown & Seamless Accessibility**:
  * In-app **Confirm Remote Control** dialog displays a live `Expires in Xs` progress bar and button countdown alongside the native notification countdown chronometer (`45s` window).
  * Reactive Accessibility status check hides setup once enabled, and cold-cache Firebase transaction race fix ensures reliable first-tap connections.
* **Hybrid Connection Modes (₹0 Cost) & Live Control Notification**:
  * Works over both **Local Wi-Fi / Hotspot** (`port 8282`) and **Cross-Network Internet** (6-digit Pairing Code / Trusted Rendezvous WebRTC).
  * Ongoing notification always displays **"Controlled by: <Device Name>"** (`• Trusted` badge when auto-approved) with one-tap **Disconnect** and **Stop Broadcast**.

---

## 🔒 Privacy & Permissions Disclosure

* **Accessibility Service (`RemoteInputAccessibilityService`)**: Used exclusively to inject remote taps and swipe gestures during a session that you explicitly approved. ScreenShare P2P never reads, logs, or uploads keystrokes, passwords, or screen content.
* **Screen Capture (`MediaProjection`)**: Video is streamed directly device-to-device (or encrypted P2P WebRTC) with zero server video recording.

---

## 💬 Support & Legal

* **Website:** [https://groupofdada.com](https://groupofdada.com)
* **Support Email:** [support@groupofdada.com](mailto:support@groupofdada.com)
* **WhatsApp Helpline:** [+91 90642 55653](https://wa.me/919064255653)
* **Privacy Policy:** [https://groupofdada.com/privacy/screenshare](https://groupofdada.com/privacy/screenshare)
* **Govt. of India MSME URN:** `UDYAM-WB-12-0180529`
