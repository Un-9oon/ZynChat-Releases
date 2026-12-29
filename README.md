# ZynChat for Android, Windows and Linux

[Downloads by platform](#installation) · [All releases](https://github.com/Un-9oon/ZynChat-Releases/releases)

ZynChat brings end-to-end encrypted direct messages, group conversations, voice and video calls, posts and stories to your phone and desktop. This repository distributes verified installation packages and verification metadata.

## Installation

**Android 3.8.4** ships as two signed APKs (same signing identity as earlier releases). Most modern phones use ARM64 (`versionCode 12135`). Choose ARMv7 (`versionCode 11135`) for 32-bit ARM devices. Update in place over your existing installation, open ZynChat once with your account signed in, and allow notifications.

A previously verified device can sign back in without needing another device to approve it. New devices must be approved from an existing trusted device using a 6-digit matching code (or QR companion linking). If your session expires, sign back in on the same installation. Keep your recovery key and app data. A lost key or revoked device requires an encrypted backup, another trusted device, or lost-phone recovery.

- **Before uninstalling** open Settings → Storage & Backup → E2E Cloud Backup. Enable backups, save the recovery key outside the app and verify the last upload. Use Back up now before changing phones. While chats are open, ZynChat checks for changes every five minutes.
- **After reinstalling** sign in to the same account and enter your saved recovery key before resetting the primary device. Alternatively, use another trusted device to approve the QR or 6-digit code and transfer available history. Google sign-in alone cannot recover encrypted messages.
- **Lost phone recovery:** Email/password accounts verify your ZynChat password plus a fresh one-time email link. Recent Google sign-ins verify a fresh one-time link sent to that verified Google address (never enter a Google password in ZynChat). Resetting the primary device immediately disconnects all previous sessions.
- Backups contain identity keys and locally cached chat text. Media files are excluded. Keep the original installation if an upload fails.

- **Forgot password?** Enter your registered email and request a reset link. Copy the link without opening it, paste it in Account recovery and choose a new password.
- **Delete or deactivate**. Sign in directly with your verified email or Google account. In Settings → Account Management request an email. Firebase calls this a “Sign in” link. Copy the newest link without opening it. Paste it in the same session within ten minutes and type the requested confirmation. Never share a verification link.
- **Deactivate** ends sessions and hides the account from the user directory, feed and stories. Sign in again to reactivate.
- **Delete** permanently removes the account, sent messages and stored account keys. Reserved usernames, safety records, backups and copies saved by other people may remain.
- **Panic Wipe** clears local data for all accounts on this device and tries to revoke the current session. It does not delete your server account. If cleanup is incomplete, clear local app data and revoke the device from another session.

| Platform | Download | Verification |
| --- | --- | --- |
| Android ARM64 | [APK](https://github.com/Un-9oon/ZynChat-Releases/releases/download/v3.8.4/ZynChat-arm64-v8a.apk) | [SHA-256](https://github.com/Un-9oon/ZynChat-Releases/releases/download/v3.8.4/ZynChat-arm64-v8a.apk.sha256) |
| Android ARMv7 | [APK](https://github.com/Un-9oon/ZynChat-Releases/releases/download/v3.8.4/ZynChat-armeabi-v7a.apk) | [SHA-256](https://github.com/Un-9oon/ZynChat-Releases/releases/download/v3.8.4/ZynChat-armeabi-v7a.apk.sha256) |
| Windows | [Microsoft Store](https://apps.microsoft.com/detail/9N88D1W8M3SM) | The Store manages Windows installations and updates. |
| Linux x64 | [AppImage](https://github.com/Un-9oon/ZynChat-Releases/releases/download/v3.8.4/ZynChat.AppImage) | [SHA-256](https://github.com/Un-9oon/ZynChat-Releases/releases/download/v3.8.4/ZynChat.AppImage.sha256) · [Signature](https://github.com/Un-9oon/ZynChat-Releases/releases/download/v3.8.4/ZynChat.AppImage.asc) |

Choose the file for your platform under **Assets**. GitHub's automatic source archives contain repository files only. For an update, keep your existing app data and account. If installation fails, preserve the old installation while you check the version and signing identity.

### Android

Open **Privacy → Hide notification previews** to hide senders, messages and quick actions. With previews enabled, expand a supported message notification for Reply, React and Mark as read. App lock, PIN lock, protected chats or unavailable message text keep sensitive caller/sender details and quick controls hidden. Open the app if an alert is generic. If alerts are missing, check Android notification permission and individual message and call channels.

Open the verified APK on your device and choose **Update** if ZynChat is already installed. Expected Android signing certificate SHA-256: `7806827ddf9687f7d81e245bb616d8c0b9ee6ac2d366ce8788c69dd368ca7a73`. If Android reports a signature conflict, stop — uninstalling may remove history and local keys.

### Windows

Install or update ZynChat from the [Microsoft Store](https://apps.microsoft.com/detail/9N88D1W8M3SM). The Windows release schedule is independent of the Android and Linux versions. Before switching from an older installer, secure an encrypted backup and keep your recovery key. Keep the existing installation until you verify your chats on the new one.

### Linux

Download the AppImage, checksum, detached signature and [public signing key](zynchat-linux-signing.asc) to one directory. Confirm the key fingerprint through a trusted independent channel before importing it.

```sh
gpg --show-keys --fingerprint zynchat-linux-signing.asc
gpg --import zynchat-linux-signing.asc
sha256sum --check ZynChat.AppImage.sha256
gpg --verify ZynChat.AppImage.asc ZynChat.AppImage
```

Expected fingerprint for this release is `6B2071DF7E281852BAD65397B215259BD105916A`. After the checksum and signature both pass, run `chmod +x ZynChat.AppImage` and then `./ZynChat.AppImage`.

## Approve or link a new device

On a new device signing in with your password or Google account, view the 6-digit matching code on the waiting screen. On your trusted device, open **Settings → Security → Linked Devices**, verify the platform, approximate country, and login time, and enter only the 6-digit code shown on your own device — or choose **Reject** to terminate an unfamiliar session immediately.

To link a desktop via QR instead, choose **Link as Companion** on the new device and approve the QR code under **Settings → Security → Linked Devices**. Keep both devices online during history transfer and check older conversations before retiring the original device.

## What's changed in 3.8.4

- Review new device sign-ins from trusted devices with platform, approximate country (DB-IP, no GPS), login time, 6-digit approval, and instant session revocation on Reject.
- Enforce strict HTTP and WebSocket approval gating while waiting, keep pending sign-ins queued while the trusted device is offline, and block companion devices from overwriting the primary device key slot.
- Hardened lost-phone recovery using a fresh one-time email link plus ZynChat password (or verified Google email link for recent Google sign-ins, never collecting Google passwords), revoking previous sessions on reset.
- Removed the unread summary bar above Chats across all standard and custom layouts while keeping per-chat unread counts and the notifications bell.
- OS-protected local storage for drafts and starred messages, strict PIN storage confirmation, App Lock / PIN masking on calls and device alerts, and accurate chronological reaction previews across HTTP and WebSocket transports.

For earlier versions, see the [3.8.3 release](https://github.com/Un-9oon/ZynChat-Releases/releases/tag/v3.8.3), [Windows 2.8.3 release notes](https://github.com/Un-9oon/ZynChat-Releases/releases/tag/v2.8.3) and [Android and Linux 2.8.2 release notes](https://github.com/Un-9oon/ZynChat-Releases/releases/tag/v2.8.2). For abuse reports, use the in-app reporting controls. Keep chat excerpts, login codes and linking QR codes out of public issues.
