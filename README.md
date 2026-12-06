# ScreenShare P2P â€” Official Releases ðŸ“±âš¡

[![Android](https://img.shields.io/badge/Android-11%20to%2016%20(API%2030--36)-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com)
[![Version](https://img.shields.io/badge/Latest%20Release-v1\.1\.26\.5-00D2FF?style=for-the-badge)](https://github.com/groupofdada/ScreenShare-Releases/releases/latest)
[![16 KB Aligned](https://img.shields.io/badge/Memory-16%20KB%20Page%20Aligned-success?style=for-the-badge)](https://developer.android.com/guide/practices/page-sizes)
[![Cost](https://img.shields.io/badge/%E2%82%B90%20Server-Hybrid%20P2P-critical?style=for-the-badge)](https://groupofdada.com)

> **Official Public APK Distribution Repository** for **ScreenShare P2P** by [Group of Dada](https://groupofdada.com) (Sudip Pal).  
> Source code is maintained privately; this repository distributes only signed release APKs and release notes.

---

## â¬‡ï¸ Download Latest APK

ðŸ‘‰ **[Download ScreenShare P2P v1\.1\.26\.5 APK](https://github.com/groupofdada/ScreenShare-Releases/releases/latest)**

- **File:** `ScreenShare-P2P-v1\.1\.26\.5.apk` (`48.57 MB`)
- **Version:** `1\.1\.26\.5` (`versionCode: 1`)
- **SHA-256:** `CF192E9A783B293DCA45074C67023816F8EFB34F29484436F099497D3517C3E7`

### Installation Steps
1. Download **`ScreenShare-P2P-v1\.1\.26\.5.apk`** from the [Releases](https://github.com/groupofdada/ScreenShare-Releases/releases) page.
2. Open the APK on your Android phone (Android 11 to Android 16) and allow **Install unknown apps** if prompted.
3. To allow remote touch/swipe control on the phone being controlled, enable **ScreenShare P2P** in **Settings â†’ Accessibility**.

---

## âœ¨ What's New in v1\.1\.26\.5

* **1-Month Trusted Devices & Last Connected History**:
  * After your first manual **Allow Control** confirmation, both phones establish a 30-day Keystore-encrypted trust bond (`AES-256-GCM` + `HMAC-SHA256`).
  * Both phones display a **Last Connected Devices** list (`Trusted â€¢ Xd left` badge, relative time, instant **Connect** and **Revoke** buttons).
  * Next time the host simply taps **Broadcast My Screen**, the trusted peer connects directly from historyâ€”zero pairing code and zero repeated confirmation popups.
* **Live 45s Trust Confirmation Countdown & First-Tap Reliability**:
  * In-app **Confirm Remote Control** dialog displays a live `Expires in Xs` progress bar and button countdown alongside the native notification countdown chronometer (`45s` window).
  * Fixed cold-cache Firebase transaction race on first Connect tap.
* **Hybrid Connection Modes (â‚¹0 Cost) & Live Control Notification**:
  * Works over both **Local Wi-Fi / Hotspot** (`port 8282`) and **Cross-Network Internet** (6-digit Pairing Code / Trusted Rendezvous WebRTC).
  * Ongoing notification always displays **"Controlled by: \<Device Name\>"** (`â€¢ Trusted` badge when auto-approved) with one-tap **Disconnect** and **Stop Broadcast**.

---

## ðŸ”’ Privacy & Permissions Disclosure

* **Accessibility Service (`RemoteInputAccessibilityService`)**: Used exclusively to inject remote taps and swipe gestures during a session that you explicitly approved. ScreenShare P2P never reads, logs, or uploads keystrokes, passwords, or screen content.
* **Screen Capture (`MediaProjection`)**: Video is streamed directly device-to-device (or encrypted P2P WebRTC) with zero server video recording.

---

## ðŸ’¬ Support & Legal

* **Website:** [https://groupofdada.com](https://groupofdada.com)
* **Support Email:** [support@groupofdada.com](mailto:support@groupofdada.com)
* **WhatsApp Helpline:** [+91 90642 55653](https://wa.me/919064255653)
* **Privacy Policy:** [https://groupofdada.com/privacy/screenshare](https://groupofdada.com/privacy/screenshare)
* **Govt. of India MSME URN:** `UDYAM-WB-12-0180529`