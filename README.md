# ZynChat for Android, Windows and Linux

[Downloads by platform](#installation) · [All releases](https://github.com/Un-9oon/ZynChat-Releases/releases)

ZynChat brings direct messages, group conversations, voice and video calls, posts and stories to your phone and desktop. This repository distributes installation files and verification information.

## Installation

**Android 3.8.1** ships as two signed APKs. Most recent phones use ARM64. Choose ARMv7 for a 32-bit ARM device. Update in place, open ZynChat once with your account signed in, and allow notifications.

A previously verified device can keep messages pending while it reconnects. The app still checks the device before sending encrypted messages. If your session expires, sign back in on the same installation. Keep your recovery key and app data. A lost key or revoked device may require an encrypted backup or approval from another trusted device.

- **Before uninstalling** open Settings → Storage & Backup → E2E Cloud Backup. Enable backups, save the recovery key outside the app and verify the last upload. Use Back up now before changing phones. While chats are open, ZynChat checks for changes every five minutes.
- **After reinstalling** sign in to the same account and enter your saved recovery key before resetting the primary device. Alternatively, use another trusted device to approve the QR and transfer available history. Google sign-in alone cannot recover encrypted messages.
- Backups contain identity keys and locally cached chat text. Media files are excluded. Keep the original installation if an upload fails.

- **Forgot password?** Enter your registered email and request a reset link. Copy the link without opening it, paste it in Account recovery and choose a new password.
- **Delete or deactivate**. Sign in directly with your verified email or Google account. In Settings → Account Management request an email. Firebase calls this a “Sign in” link. Copy the newest link without opening it. Paste it in the same session within ten minutes and type the requested confirmation. Never share a verification link.
- **Deactivate** ends sessions and hides the account from the user directory, feed and stories. Sign in again to reactivate.
- **Delete** permanently removes the account, sent messages and stored account keys. Reserved usernames, safety records, backups and copies saved by other people may remain.
- **Panic Wipe** clears local data for all accounts on this device and tries to revoke the current session. It does not delete your server account. If cleanup is incomplete, clear local app data and revoke the device from another session.

| Platform | Download | Integrity |
| --- | --- | --- |
| Android ARM64 | [Signed APK](https://github.com/Un-9oon/ZynChat-Releases/releases/download/v3.8.1/ZynChat-arm64-v8a.apk) | [SHA-256](https://github.com/Un-9oon/ZynChat-Releases/releases/download/v3.8.1/ZynChat-arm64-v8a.apk.sha256) |
| Android ARMv7 | [Signed APK](https://github.com/Un-9oon/ZynChat-Releases/releases/download/v3.8.1/ZynChat-armeabi-v7a.apk) | [SHA-256](https://github.com/Un-9oon/ZynChat-Releases/releases/download/v3.8.1/ZynChat-armeabi-v7a.apk.sha256) |
| Windows x64 | [Standalone installer](https://github.com/Un-9oon/ZynChat-Releases/releases/download/v2.8.3/ZynChat_Setup.exe) | [SHA-256](https://github.com/Un-9oon/ZynChat-Releases/releases/download/v2.8.3/ZynChat_Setup.exe.sha256) |
| Linux x64 | [AppImage](https://github.com/Un-9oon/ZynChat-Releases/releases/download/v2.8.2/ZynChat.AppImage) | [SHA-256](https://github.com/Un-9oon/ZynChat-Releases/releases/download/v2.8.2/ZynChat.AppImage.sha256) · [Signature](https://github.com/Un-9oon/ZynChat-Releases/releases/download/v2.8.2/ZynChat.AppImage.asc) |

Choose the file for your platform under **Assets**. GitHub's automatic source archives contain repository files only. For an update, keep your existing app data and account. If installation fails, preserve the old installation while you check the version and signing identity.

### Android

[Version 3.8.1](https://github.com/Un-9oon/ZynChat-Releases/releases/tag/v3.8.1) refreshes notification registration after device approval and reconnects. Incoming and missed voice and video alerts are kept separate. If alerts are missing, check Android notification permission and the individual message and call channels.

Open the verified APK on your device and choose **Update** if ZynChat is already installed. If Android reports a signature conflict, stop. Uninstalling may remove history and local keys.

### Windows

Keep ZynChat running and connected for native alerts, including when minimized. Windows notification settings and Do not disturb can affect what you see. Turn on notification privacy in ZynChat to hide previews and sender names. Select a missed call to open call history. Closing the app ends live alerts.

The standalone installer for this release is **unsigned**. The Microsoft Store package is a separate distribution. In PowerShell, from the download folder, compare the first command's hash with the downloaded checksum. A checksum can detect corruption but cannot authenticate the publisher. Stop on a mismatch or if you cannot establish trust in the download.

```powershell
Get-FileHash .\ZynChat_Setup.exe -Algorithm SHA256
Get-Content .\ZynChat_Setup.exe.sha256
```

### Linux

Download the AppImage, checksum, detached signature and [public signing key](zynchat-linux-signing.asc) to one directory. Confirm the key fingerprint through a trusted independent channel before importing it.

```sh
gpg --show-keys --fingerprint zynchat-linux-signing.asc
gpg --import zynchat-linux-signing.asc
sha256sum ZynChat.AppImage
cat ZynChat.AppImage.sha256
gpg --verify ZynChat.AppImage.asc ZynChat.AppImage
```

Expected fingerprint for this release is `6B2071DF7E281852BAD65397B215259BD105916A`. After the checksum and signature both pass, run `chmod +x ZynChat.AppImage` and then `./ZynChat.AppImage`.

## Link a desktop

Choose **Link as Companion** on the new device. On your signed-in device, open **Settings → Security → Linked Devices** and approve only the QR code on your own desktop. Keep both devices online during transfer. Check an older conversation before retiring the original device. History restoration depends on what the source device still has.

## What's changed

- Windows shows notifications for messages, reactions, requests and incoming or missed voice and video calls. Muted chats stay quiet.
- Call history loads again. Responding to a call dismisses the alert on linked devices.

- Keep each account's device identity separate and protect saved keys during sign-in.
- Retry interrupted message delivery and ignore stale responses after switching accounts.
- Resume call timeouts after server restarts and dismiss late alerts for calls that already ended.

For earlier versions, see the [Windows 2.8.3 release notes](https://github.com/Un-9oon/ZynChat-Releases/releases/tag/v2.8.3) and [Android and Linux 2.8.2 release notes](https://github.com/Un-9oon/ZynChat-Releases/releases/tag/v2.8.2). For abuse reports, use the in-app reporting controls. Keep chat excerpts, login codes and linking QR codes out of public issues.
