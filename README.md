# ZynChat for Android, Windows and Linux

[Latest downloads](https://github.com/Un-9oon/ZynChat-Releases/releases/latest) · [All releases](https://github.com/Un-9oon/ZynChat-Releases/releases)

ZynChat brings direct messages, group conversations, voice and video calls, posts and stories to your phone and desktop. This repository distributes installation files and verification information.

## Installation

**Android 2.7.73** updates Google sign-in, email recovery and settings search. Choose **Continue with Email → Forgot password?**, enter your registered email and request a link. Copy the link without opening it, paste it into Account recovery, then choose a new password. Never share a sign-in or reset link.

For Firebase accounts, use Android 2.7.73 on your primary device to deactivate or delete your account. Sign in again if prompted. In **Settings → Account Management**, request an email, paste its link into the confirmation dialog within ten minutes and type the requested action. Older clients cannot complete these two actions. The Windows and Linux downloads remain on **2.7.72**.

| Platform | Download | Integrity |
| --- | --- | --- |
| Android | [Signed APK](https://github.com/Un-9oon/ZynChat-Releases/releases/download/v2.7.73/ZynChat.apk) | [SHA-256](https://github.com/Un-9oon/ZynChat-Releases/releases/download/v2.7.73/ZynChat.apk.sha256) |
| Windows x64 | [Standalone installer](https://github.com/Un-9oon/ZynChat-Releases/releases/download/v2.7.72/ZynChat_Setup.exe) | [SHA-256](https://github.com/Un-9oon/ZynChat-Releases/releases/download/v2.7.72/ZynChat_Setup.exe.sha256) |
| Linux x64 | [AppImage](https://github.com/Un-9oon/ZynChat-Releases/releases/download/v2.7.72/ZynChat.AppImage) | [SHA-256](https://github.com/Un-9oon/ZynChat-Releases/releases/download/v2.7.72/ZynChat.AppImage.sha256) · [Signature](https://github.com/Un-9oon/ZynChat-Releases/releases/download/v2.7.72/ZynChat.AppImage.asc) |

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

See [Android 2.7.73](https://github.com/Un-9oon/ZynChat-Releases/releases/tag/v2.7.73) and the [desktop release notes](https://github.com/Un-9oon/ZynChat-Releases/releases/tag/v2.7.72). For abuse reports, use the in-app reporting controls. Keep chat excerpts, login codes and linking QR codes out of public issues.
