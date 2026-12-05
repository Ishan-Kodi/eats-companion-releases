# Eats Companion: downloads

See your Uber Eats delivery status on your Windows PC. The Android app reads Uber Eats delivery
notifications on your phone and sends them over your home Wi-Fi to a small widget on your desktop.
No account, no cloud: nothing leaves your local network.

> Eats Companion is an independent app. It isn't made by or affiliated with Uber.

## Download

Get both files from the [latest release](../../releases/latest):

| File | For |
| --- | --- |
| `EatsCompanion-Setup-<version>.exe` | Windows 10 or 11 (64-bit) |
| `EatsCompanion-<version>-preview.apk` | Android 8.0 or later |

## Install

### Windows

1. Run `EatsCompanion-Setup-<version>.exe`. It installs for your user only and doesn't need administrator rights.
2. Windows may show **Windows protected your PC** because the installer isn't code-signed yet.
   Choose **More info → Run anyway**.
3. The first time Eats Companion starts, Windows Firewall asks about network access. Allow it on
   **Private networks** only.

To uninstall, use **Settings → Apps → Installed apps → Eats Companion → Uninstall**.

### Android

1. Download the APK on your phone and open it. Allow your browser or file manager to install apps
   when Android asks.
2. Open Eats Companion and allow **notification access** (Uber Eats notifications only are read).
3. On the PC, right-click the tray icon → **Pair a phone…** and scan the QR code with the app.

The phone and the PC must be on the same Wi-Fi network.

> **Preview APK:** builds marked *preview* are test builds. Before installing a later non-preview
> release (or the Play Store version), uninstall the preview app; you'll need to pair the phone again.

## Privacy

- Only Uber Eats notifications are processed; other apps' notifications are ignored.
- Delivery updates go directly from your phone to your paired PC over an encrypted, pinned connection.
- Notification text is never stored. Order history stays on your PC and can be cleared in Settings.

## Requirements

- Windows 10 or 11, 64-bit.
- Android 8.0 (API 26) or later, with Uber Eats installed.
- Both devices on the same local network.
