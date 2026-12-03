# TermLauncher — Powerful terminal home launcher with unique features!

A terminal-first Android launcher with a Kali-inspired blue interface, customizable home screen, and built-in utility features.

[**Download the latest APK**](https://github.com/jeremy4-arch/Termlauncher/releases/latest)

## Release details

| Item | Value |
| --- | --- |
| Version | 4.6.61-clean-tools (version code 103) |
| Package ID | `com.termlauncher.app` |
| Minimum Android | Android 7.0 (API 24) |
| Supported ABI | ARM64 (`arm64-v8a`) |
| Release | [v4.6.61-clean-tools](https://github.com/jeremy4-arch/Termlauncher/releases/tag/v4.6.61-clean-tools) |

## Features

### Terminal and productivity

- Kali-inspired blue terminal interface with customizable prompts, colors, fonts, and wallpaper
- Multiple terminal sessions, tabs, and split-screen terminal panes
- Built-in command catalog with searchable help, command details, history, and aliases
- Workspace navigation and file tools, plus integrated Notes and code editor views
- Browse installed Android apps and launch them by name
- Optional Termux command bridge for running shell commands in Termux

### YouTube downloads and media

- Built-in **YTDL / YouTube Downloader** for supported public YouTube links
- Download video as MP4, or audio as MP3 or M4A, with progress and cancellation controls
- Save completed downloads to `Downloads/TermLauncher`
- Update the bundled yt-dlp engine from the downloader screen
- Built-in music and video players for local media

### Android tools and privacy

- Wi-Fi network scanning and Android Wi-Fi settings shortcuts
- Bluetooth device controls through Android settings
- Optional notification access integration
- Shizuku/ADB tools when the required companion service and permissions are available
- Private Vault and app lock

**About the animated terminal feed:** Its activity messages are a visual interface effect. They do not encrypt commands or perform the cryptographic operations depicted in the animation. The YTDL downloader is a separate functional feature.

## Install

1. Download `TermLauncher-Kali-Blue.apk` from the [Releases page](https://github.com/jeremy4-arch/Termlauncher/releases/latest).
2. Open the APK on your Android device and follow the install or update prompt.
3. If Android blocks installation, allow installs from the app used to open the APK and try again.

To update an existing installation, the APK must be signed with the same certificate as the installed version.

## Verify the download

The published APK passed Android APK signature verification (v2 and v3). A SHA-256 checksum is included with the release so you can check that your downloaded file matches the published artifact.

Place `TermLauncher-Kali-Blue.apk` and `SHA256SUMS.txt` in the same directory, then run:

```sh
sha256sum -c SHA256SUMS.txt
```

Expected result:

```text
TermLauncher-Kali-Blue.apk: OK
```

You can also independently verify the Android signature with `apksigner` from the Android SDK Build Tools:

```sh
apksigner verify --verbose --print-certs TermLauncher-Kali-Blue.apk
```

A valid signature confirms the APK is signed. To confirm update compatibility, compare the signer certificate with the certificate used by the version already installed on your device.

## Repository contents

This repository publishes the signed APK and release documentation. The Android project source is maintained separately. No open-source license is included here.
