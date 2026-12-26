# Wisso Patcher

[Download the latest signed APK](https://github.com/wizdom13/Wisso-Patcher-Releases/releases/latest) · [All versions](https://github.com/wizdom13/Wisso-Patcher-Releases/releases)

Wisso Patcher is an independent Material 3 app for Android 8 and newer. It patches WhatsApp Messenger (`com.whatsapp`) locally using [Morphe Patcher](https://github.com/MorpheApp/morphe-patcher) and the [signed Wisso patch feed](https://github.com/wizdom13/WhatsApp-Patches-Releases). You supply an original WhatsApp APK or split archive.

## Install

1. Open the latest release and download the file named `Wisso-Patcher-<version>.apk`. The companion `.sha256` file lets you check the download.
2. Install **Wisso Patcher** and back up your WhatsApp chats before modifying WhatsApp.
3. Select an unmodified APK, APKM, APKS or XAPK, or select the installed original app. Review the compatible patches and tap **Patch WhatsApp**.
4. Save your signed APK or choose the Android system installer, a third-party installer, root install, Shizuku or Sui. Temporary root mount requires a matching standalone installation. Unmount before updating WhatsApp.

Keep Wisso Patcher installed to retain the device key used to sign your patched WhatsApp updates. Clearing its data or uninstalling it deletes that key. Modified clients can stop working or put your account at risk.

**Moving from the development test build?** The release uses a different certificate. Android requires removal of the test build first. Back up chats and save any APKs you need before switching. Existing patched copies may require a fresh installation when the device key changes.

## Verify a release

Download the APK and its checksum into the same folder. For example, to verify v1.0.0 on Linux with Android SDK Build Tools installed, run

```sh
sha256sum -c Wisso-Patcher-1.0.0.apk.sha256
apksigner verify --print-certs Wisso-Patcher-1.0.0.apk
```

Compare the signer's SHA-256 certificate digest with [release-cert.sha256](release-cert.sha256). This certificate identifies Wisso Patcher. The on-device WhatsApp signing key and the patch feed key are separate.

## About this repository

GitHub's automatic ZIP and tar archives contain distribution files. Use the APK under **Assets** for installation. No WhatsApp APK is distributed here.

[GNU GPL v3](LICENSE) · [Morphe Patcher notice](NOTICE-patcher) · [Morphe Manager notice](NOTICE-manager)
