# ZynChat for Android, Windows and Linux

[Latest downloads](https://github.com/Un-9oon/ZynChat-Releases/releases/latest) · [All releases](https://github.com/Un-9oon/ZynChat-Releases/releases)

ZynChat brings direct messages, group conversations, voice and video calls, posts and stories to your phone and desktop. This repository distributes installation files and verification information.

## Installation

**Android 2.7.76** uses Firebase over HTTPS after you select a Google account. You can also check for updates from the login screen.

Windows and Linux downloads remain on 2.7.74.

- **Forgot password?** Enter your registered email and request a reset link. Copy the link without opening it, paste it in Account recovery and choose a new password.
- **Delete or deactivate**. Sign in directly with your verified email or Google account. In Settings → Account Management request an email. Firebase calls this a “Sign in” link. Copy the newest link without opening it. Paste it in the same session within ten minutes and type the requested confirmation. Never share a verification link.
- **Deactivate** ends sessions and hides the account from the user directory, feed and stories. Sign in again to reactivate.
- **Delete** permanently removes the account, sent messages and stored account keys. Reserved usernames, safety records, backups and copies saved by other people may remain.
- **Panic Wipe** clears local data for all accounts on this device and tries to revoke the current session. It does not delete your server account. If cleanup is incomplete, clear local app data and revoke the device from another session.

| Platform | Download | Integrity |
| --- | --- | --- |
| Android | [Signed APK](https://github.com/Un-9oon/ZynChat-Releases/releases/download/v2.7.76/ZynChat.apk) | [SHA-256](https://github.com/Un-9oon/ZynChat-Releases/releases/download/v2.7.76/ZynChat.apk.sha256) |
| Windows x64 | [Standalone installer](https://github.com/Un-9oon/ZynChat-Releases/releases/download/v2.7.74/ZynChat_Setup.exe) | [SHA-256](https://github.com/Un-9oon/ZynChat-Releases/releases/download/v2.7.74/ZynChat_Setup.exe.sha256) |
| Linux x64 | [AppImage](https://github.com/Un-9oon/ZynChat-Releases/releases/download/v2.7.74/ZynChat.AppImage) | [SHA-256](https://github.com/Un-9oon/ZynChat-Releases/releases/download/v2.7.74/ZynChat.AppImage.sha256) · [Signature](https://github.com/Un-9oon/ZynChat-Releases/releases/download/v2.7.74/ZynChat.AppImage.asc) |

Choose the file for your platform under **Assets**. GitHub's automatic source archives contain repository files only. For an update, keep your existing app data and account. If installation fails, preserve the old installation while you check the version and signing identity.

### Android

Open the verified APK on your device and choose **Update** if ZynChat is already installed. If Android reports a signature conflict, stop. Uninstalling may remove history and local keys.

### Windows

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

- **Privacy** now groups contact limits, blocked users, reports and appeals. Friends-only mode limits interactions to accepted contacts.
- **Security** contains device linking, encryption and app locks.
- Profile and feed loading can overlap, and desktop transitions are shorter.

See [Android 2.7.76 notes](https://github.com/Un-9oon/ZynChat-Releases/releases/tag/v2.7.76) and [2.7.74 release notes](https://github.com/Un-9oon/ZynChat-Releases/releases/tag/v2.7.74). For abuse reports, use the in-app reporting controls. Keep chat excerpts, login codes and linking QR codes out of public issues.
