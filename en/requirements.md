---
layout: default
lang: en
title: System Requirements
description: Supported platforms for AmetrineVault and what you need to use the sync features.
alt_lang: /requirements/
permalink: /en/requirements/
---

# System Requirements

<p class="meta">Last updated: {{ site.requirements_updated_en }}</p>

## Supported Platforms

| Platform | Requirement | Available on |
|---|---|---|
| Windows | Windows 10 / 11 (64-bit) | Microsoft Store |
| macOS | macOS 12 Monterey or later (Apple silicon and Intel) | Mac App Store |
| iPad | iPadOS 15 or later | App Store |
| Android tablets | Android 8.0 or later | Google Play |
| Chromebook | ChromeOS with Google Play Store support | Google Play |

- On iPad and Android tablets, the app is designed for **landscape** orientation. Because it shows three panes side by side (tree, editor and outline), it may not display properly on smartphone screens.
- On Chromebook, keyboard and mouse (touchpad) are supported. A touchscreen is not required.
- **On iPad, Android tablets and Chromebooks, notes are stored in the app's own folder.** Files in other folders on the device (such as Documents) cannot be opened (on iPad, you can put notes into the app's folder with the Files app). To exchange notes with your other devices, use Dropbox or SFTP sync. **Uninstalling the app also deletes the notes in the app's folder** (notes you have synced remain in Dropbox or on your server).

## Display and Language

- Recommended screen width: 1,280 pixels or more
- App language: English and Japanese (follows your OS language and can be changed in the app settings; other OS languages show English)

## Storage

- In addition to the app itself, you need free space for the Markdown files you edit (your Vault) and for the search index. The index grows with the amount of your notes.
- When syncing with Dropbox or SFTP, the contents of the synced folder are also stored on your device (cache). Make sure you have about as much free space as the synced folder.

## Internet Connection

An internet connection is required only for the following. All other features (viewing, editing and searching notes) work offline.

- Signing in, creating an account and resetting your password
- Purchasing and verifying your license (once verified, the license keeps working offline for up to 30 days)
- Syncing with Dropbox or SFTP
- Sending crash reports (can be turned off in Settings)

## Using Sync

### Dropbox Sync (free)

- A Dropbox account (the free plan is fine). No {{ site.app_name }} account or license is required.
- Available on: Windows, macOS, iPad, Android tablets and Chromebooks
- On iPad, Android tablets, Chromebooks and Mac (version 1.2.0 or later), you sign in to Dropbox in your browser, allow access, and then paste the access code shown into the app.

### SFTP Sync (licensed version)

SFTP sync becomes available after you purchase a license (one-time purchase). An {{ site.app_name }} account (email address and password) is required to purchase and verify the license.

**Pricing**

- The license is a one-time purchase, and paid features added after you buy are included (except subscription-only ones).
- We plan to raise the price each time we add a major feature, so the earlier you buy, the better the value.

**Using a license across Stores**

- Your license is tied to your {{ site.app_name }} account. Whichever of the App Store, Google Play or Microsoft Store you bought it from, you can use it on the other platforms by signing in with the same account.
- "Restore purchase" only checks the Store of the device you are using. A purchase made in another Store **can only be restored on a device of that Store's platform** (for example, a purchase made on Google Play cannot be restored on a Mac).
- If you can sign in to the account you purchased with, you do not need to restore. If you switched or deleted your account, restore on a device of the Store you purchased from, using the same Store account you purchased with.
- Purchases from different Stores are handled separately. Refunds follow the rules of the Store where you purchased.

- A server you can connect to over SSH (SFTP), and an account on it
- Sign-in methods: password, or private key (OpenSSH or PEM format; passphrase-protected keys are supported)
- When you connect to a server for the first time, the app shows the server's host key fingerprint. Compare it with the fingerprint provided by your server administrator.

## Contact

<a href="mailto:{{ site.contact_email }}">{{ site.contact_email }}</a>
