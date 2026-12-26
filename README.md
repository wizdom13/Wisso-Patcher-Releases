# Wisso Patcher

[Download the latest signed APK](https://github.com/wizdom13/Wisso-Patcher-Releases/releases/latest) · [All versions](https://github.com/wizdom13/Wisso-Patcher-Releases/releases)

Wisso Patcher is an independent Material 3 app for Android 8 and newer. It patches WhatsApp Messenger (`com.whatsapp`) locally using [Morphe Patcher](https://github.com/MorpheApp/morphe-patcher) and the [signed Wisso patch feed](https://github.com/wizdom13/WhatsApp-Patches-Releases). You supply an original WhatsApp APK or split archive.

## Install

1. Open the latest release and download the file named `Wisso-Patcher-<version>.apk`. The companion `.sha256` file lets you check the download.
2. Install **Wisso Patcher** and back up your WhatsApp chats before modifying WhatsApp.
3. Select an unmodified APK, APKM, APKS or XAPK, or select the installed original app. Open **Patches**. Select a patch or tap **Configure** to edit its options. Tap **Apply** to save your choices, then **Patch WhatsApp**.
4. Save your signed APK or choose the Android system installer, a third-party installer, root install, Shizuku or Sui. Temporary and persistent root mounts require a matching standalone installation with the original package ID and version. Unmount before updating WhatsApp.

Keep Wisso Patcher installed to retain the device key used to sign your patched WhatsApp updates. Clearing its data or uninstalling it deletes that key. Modified clients can stop working or put your account at risk.

## Updating Wisso Patcher

Open **App updates** in v1.1.0 or later to check for a new release. To update manually, install the signed APK over your existing installation. If you have the earlier signed v1.2.0 test build (build 3), install [v1.2.0 build 5](https://github.com/wizdom13/Wisso-Patcher-Releases/releases/tag/v1.2.0) manually because the version names match.

If Android reports a signing conflict with an old development build, back up your chats and save any APKs you need before deciding whether to remove that build. Uninstalling Wisso Patcher deletes the local WhatsApp signing key.

## Verify a release

Download the APK and its checksum into the same folder. For example, to verify v1.2.0 on Linux with Android SDK Build Tools installed, run

```sh
sha256sum -c Wisso-Patcher-1.2.0.apk.sha256
apksigner verify --print-certs Wisso-Patcher-1.2.0.apk
```

Compare the signer's SHA-256 certificate digest with [release-cert.sha256](release-cert.sha256). This certificate identifies Wisso Patcher. The on-device WhatsApp signing key and the patch feed key are separate.

## About this repository

GitHub's automatic ZIP and tar archives contain distribution files. Use the APK under **Assets** for installation. No WhatsApp APK is distributed here.

[GNU GPL v3](LICENSE) · [Morphe Patcher notice](NOTICE-patcher) · [Morphe Manager notice](NOTICE-manager)
