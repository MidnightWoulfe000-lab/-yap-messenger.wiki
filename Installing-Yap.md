# Installing Yap

Yap is not on the Play Store yet. You install the debug build straight from GitHub.

## What you need

- An Android phone. Nearby messaging over Bluetooth and Wi-Fi needs **Android 10 or newer**.
- For adding friends by tapping phones, a phone with **NFC**. Without NFC you can still add friends with QR codes.

## Install

1. On your phone, open the [debug-latest release](https://github.com/MidnightWoulfe000-lab/-yap-messenger/releases/tag/debug-latest).
2. Download the file called `yap-debug-<number>.apk`.
3. Open it. Android asks you to allow installs from your browser or file manager: allow it for this install.
4. Open Yap and follow the welcome screens (see [Getting started](Getting-started)).

Only install Yap from this repository. Debug builds are test builds, not finished releases.

### "Google Play Protect" warning

Some phones warn about the debug build, most likely because tap to pair uses NFC card emulation and the app isn't on the Play Store. If you trust the source, choose to install anyway.

## Updating

Yap can update itself:

1. Go to **Settings → About Yap**.
2. Tap **Check for update**, then **Download and install**.
3. Android asks you to confirm. Yap can't update silently.

Yap only contacts GitHub when you tap that button. It checks the download's fingerprint and signing key before handing it to Android's installer, and your chats and friends are kept.

### If an update won't install

Android only installs an update signed with the same key as the app already on the phone. Very old builds used a different key. If an update refuses to install, uninstall Yap once, install the latest build by hand as above, and later updates will work normally. Uninstalling removes your friends, groups and chats, because Yap has no backup yet.

A build you make yourself on a computer also uses a different key and can't update a copy installed from GitHub.
