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

## Highlights

- Kali-inspired blue terminal interface and customizable prompt
- Multi-session and split terminal layouts
- Animated terminal activity feed
- Home screen appearance and wallpaper customization
- Local music and video playback
- Optional Termux bridge and Shizuku/ADB tools
- Private vault and app lock

**About the animated feed:** The activity messages are a visual interface effect. They do not encrypt commands or perform the cryptographic operations depicted in the animation.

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
