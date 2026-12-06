# ScreenShare P2P — Official Releases 📱⚡

[![Android](https://img.shields.io/badge/Android-11%20to%2016%20(API%2030--36)-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com)
[![Version](https://img.shields.io/badge/Latest%20Release-v1.1.26.3-00D2FF?style=for-the-badge)](https://github.com/groupofdada/ScreenShare-Releases/releases/latest)
[![16 KB Aligned](https://img.shields.io/badge/Memory-16%20KB%20Page%20Aligned-success?style=for-the-badge)](https://developer.android.com/guide/practices/page-sizes)
[![Cost](https://img.shields.io/badge/%E2%82%B90%20Server-Hybrid%20P2P-critical?style=for-the-badge)](https://groupofdada.com)

> **Official Public APK Distribution Repository** for **ScreenShare P2P** by [Group of Dada](https://groupofdada.com) (Sudip Pal).  
> Source code is maintained privately; this repository distributes only signed release APKs and release notes.

---

## ⬇️ Download Latest APK

👉 **[Download ScreenShare P2P v1.1.26.3 APK](https://github.com/groupofdada/ScreenShare-Releases/releases/latest)**

### Installation Steps
1. Download **`ScreenShare-P2P-v1.1.26.3.apk`** from the [Releases](https://github.com/groupofdada/ScreenShare-Releases/releases) page.
2. Open the APK on your Android phone (Android 11 to Android 16) and allow **Install unknown apps** if prompted.
3. To allow remote touch/swipe control on the phone being controlled, enable **ScreenShare P2P** in **Settings → Accessibility**.

---

## ✨ What's Inside ScreenShare P2P

* **Hybrid Connection Modes (₹0 Cost)**:
  * **Local Wi-Fi / Hotspot Mode (Zero Internet):** Auto-discovers nearby phones on the same Wi-Fi or Hotspot and streams hardware H.264 video directly over local TCP (`port 8282`).
  * **Cross-Network Mode (Any Network Anywhere):** Connect phones across different Wi-Fi routers or 4G/5G mobile data using a **6-Digit Pairing Code**.
* **Mandatory Host Trust Confirmation**:
  * No phone can silently view or control your screen.
  * Every incoming request (via Pairing Code or Local Wi-Fi) triggers a **Confirm Remote Control** dialog and heads-up notification (`Allow` / `Deny`, 30s timeout) showing the requesting device's name.
* **Live Control Notification**:
  * While sharing is active, an ongoing notification clearly displays **"Controlled by: \<Device Name\>"** with a one-tap **Disconnect** button.
* **0ms Remote Touch & Swipes**:
  * Tap, scroll, and navigate smoothly across the mirrored screen without duplicate overlay navigation bars.

---

## 🔐 Privacy & Permissions Disclosure

* **Accessibility Service (`RemoteInputAccessibilityService`)**: Used exclusively to inject remote taps and swipe gestures during a session that you explicitly approved. ScreenShare P2P never reads, logs, or uploads keystrokes, passwords, or screen content.
* **Screen Capture (`MediaProjection`)**: Video is streamed directly device-to-device (or encrypted P2P WebRTC) with zero server video recording.

---

## 💬 Support & Legal

* **Website:** [https://groupofdada.com](https://groupofdada.com)
* **Support Email:** [support@groupofdada.com](mailto:support@groupofdada.com)
* **WhatsApp Helpline:** [+91 90642 55653](https://wa.me/919064255653)
* **Privacy Policy:** [https://groupofdada.com/privacy/screenshare](https://groupofdada.com/privacy/screenshare)
* **Govt. of India MSME URN:** `UDYAM-WB-12-0180529`