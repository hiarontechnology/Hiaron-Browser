<div align="center">

<img src="docs/icon.png" width="128" height="128" alt="Hiaron Browser icon">

# Hiaron Browser

**by [Hiaron Technology](https://hiaron.com)**

**A fast, private and customizable web browser for Android, powered by Mozilla GeckoView.**

![Platform](https://img.shields.io/badge/platform-Android%209%2B-3DDC84)
![Engine](https://img.shields.io/badge/engine-GeckoView%20161-FF5408)
![Language](https://img.shields.io/badge/language-Java%20%7C%20Rust-blue)
![Version](https://img.shields.io/badge/version-3.161.5.11-FF5408)

[🌐 Website](https://hiaron.com/hiaron-browser) • [⬇️ Download](https://hiaron.com/hiaron-browser)

[Information](#-app-information) • [Features](#-features) • [Privacy](#-privacy-and-security) • [Build](#-building-from-source) • [Limitations](#-known-limitations) • [Licenses](#-licenses)

</div>

---

## 📖 About

Hiaron Browser is an Android browser built on **GeckoView**, the engine behind Firefox for Android. It is not a WebView wrapper. It combines a clean, iOS-inspired interface with tracking protection, extension support and layouts for both phones and tablets.

<!-- Add screenshots to docs/screenshots/ and uncomment:
<p align="center">
  <img src="docs/screenshots/home.png" width="24%" alt="Home">
  <img src="docs/screenshots/tabs.png" width="24%" alt="Tab manager">
  <img src="docs/screenshots/settings.png" width="24%" alt="Settings">
  <img src="docs/screenshots/vpn.png" width="24%" alt="VPN">
</p>
-->

## 📋 App information

| | |
|---|---|
| **App name** | Hiaron Browser |
| **Developer** | Hiaron Technology |
| **Version** | 3.161.5.11 |
| **Updated** | 23 December 2026 |
| **Size** | 95 MB |
| **Requires** | Android 9.0 or newer |
| **Platform** | Android |
| **Category** | Tools |
| **Price** | Free |
| **Package name** | `com.hiaron.browser` |
| **Website** | [hiaron.com/hiaron-browser](https://hiaron.com/hiaron-browser) |

## ⬇️ Download

- **Official website:** [hiaron.com/hiaron-browser](https://hiaron.com/hiaron-browser)
- **GitHub:** [latest release](../../releases/latest)

Android may ask you to allow installation from your browser or file manager.

---

## ✨ Features

### Browsing
- Tabs, tab groups and private tabs
- Tablet tab strip with live website icons and loading spinners
- Bookmarks, history and offline pages
- Custom search engines with suggestions
- Per-site zoom and site settings
- Built-in page translation, QR code scanner and PDF saving
- "Open with" support for web files, text, PDF and images
- Custom Tabs for other apps

### Downloads
- Built-in download manager with pause and resume
- Turbo mode: parallel segments when the server supports it
- File type icons, progress notifications and download details

### Personalization
- Light and dark modes with theme options
- Customizable home screen with wallpapers, news and weather
- Home screen widgets
- Phone, tablet and landscape layouts
- 10 languages: English, Indonesian, German, Spanish, French, Japanese, Korean, Portuguese, Russian and Simplified Chinese

### Extensions and tools
- Firefox-compatible WebExtensions (support depends on what GeckoView provides)
- Built-in ad blocker
- Eruda developer console
- Experimental switches for WebUSB, WebGPU and WebCodecs in Hiaron Flags

## 🔒 Privacy and security

- Tracking, social tracker, cryptominer and fingerprinter blocking
- Tracking parameter removal and Global Privacy Control
- Cookie controls, HTTPS-only mode and Secure DNS (DoH)
- WebRTC IP protection option
- App lock with biometrics or device credentials
- Password manager with autofill settings
- Passkeys through Android Credential Manager, and FIDO2 / U2F security keys over USB and NFC
- Optional **browser-only VPN** using the official [1VPN](https://addons.mozilla.org/firefox/addon/1vpn/) add-on (off by default, no Android `VpnService`)

## 🛠 Building from source

### Prerequisites
- JDK 25 (Gradle toolchain)
- Android SDK with API level 37
- Gradle 9.8 (included through the wrapper), Android Gradle Plugin 9.4.1
- Optional: Android NDK and Rust, for the native library

### Steps

```bash
git clone https://github.com/<your-username>/<your-repository>.git
cd <your-repository>

# Optional: Rust targets for the native core
rustup target add aarch64-linux-android armv7-linux-androideabi

./gradlew :app:assembleDebug
```

The APK is written to `app/build/outputs/apk/debug/`. If Rust or the NDK is not found, the native build step is skipped.

Release builds use `./gradlew :app:assembleRelease` and need your own signing configuration.

Account sign-in uses Firebase. To build your own copy, put your Firebase project's values in `app/src/main/res/values/secrets.xml`.

### Tests

```bash
sh tools/unit-tests/run.sh
sh tools/ui-tests/run.sh
sh tools/fido-tests/run.sh
node tools/js-tests/webusb_test.js app/src/main/assets/hiaron/webusb.js
```

These run on your computer. They do not replace testing on a device.

## 🗂 Project structure

```text
app/src/main/
├── java/com/hiaron/browser/   Application code
├── assets/hiaron/             Built-in WebExtension
├── rust/hiaron_core/          Native core (Rust)
└── res/                       Layouts, drawables and translations
docs/                          Feature notes and reports
tools/                         Tests and audit scripts
```

## ⚠ Known limitations

- **VPN:** servers are chosen in the 1VPN panel. There is no kill switch, and DNS, IPv6 and WebRTC leaks have not been tested. Some app features pause while it is on.
- **Passkeys:** some providers, including Google Password Manager, accept only approved browsers, so phone passkeys may not work on some sites.
- **WebUSB:** partial implementation. WebHID, Web Bluetooth and WebXR are not supported.
- **DRM:** playback depends on the device's Widevine level and on the streaming service.
- VPN, passkeys, security keys and experimental features need wider device testing.

## 🤝 Contributing

Bug reports and suggestions are welcome. When opening an issue, please include:

1. Device model and Android version
2. Hiaron Browser version
3. Steps to reproduce
4. Screenshots or logs, with personal information removed

For security issues, contact the maintainer privately instead of opening a public issue.

## 📄 Licenses

Third-party components keep their own licenses. See [`license.txt`](license.txt) for the notices and full license texts.

The license for Hiaron Browser's own source code has not been specified yet.

## 🙏 Acknowledgements

[Mozilla GeckoView](https://mozilla.github.io/geckoview/) • [OkHttp](https://square.github.io/okhttp/) • [ZXing](https://github.com/zxing/zxing) • [Inter](https://github.com/rsms/inter) • [1VPN](https://1vpn.org) • [Open-Meteo](https://open-meteo.com) • [Unsplash](https://unsplash.com)

---

<div align="center">
Hiaron Browser is an independent project and is not affiliated with Mozilla.
</div>
