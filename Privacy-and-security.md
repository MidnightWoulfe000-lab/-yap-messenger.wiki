# Privacy and security

> **No independent audit yet.** Nobody outside the project has reviewed Yap's security. Treat it as a development build, not a tool for sensitive or dangerous situations.

## What Yap does

- **End-to-end encryption.** Only the two phones in a conversation, or the members of a group, can read a message. Phones that carry it on the way can't.
- **Well-known cryptography.** Yap uses [libsignal](https://github.com/signalapp/libsignal), the open-source library family behind Signal, rather than home-made cryptography. It adds a post-quantum key, an extra layer meant to hold up against much more powerful future computers.
- **Meeting in person.** Friends are added face to face, by tapping phones or scanning QR codes, so nobody can quietly put themselves in the middle.
- **Changing labels.** Nearby, your phone uses a random label that keeps changing, and messages between friends carry an address that changes every hour (see [Nearby messaging](Nearby-messaging)).
- **Locked storage.** Keys and history are stored encrypted on the phone, and Android backup and transfer are switched off for Yap.
- **App lock** with your fingerprint, face or phone PIN.
- **Quiet notifications.** Message alerts hide the sender and text unless you turn them on.
- **Group privacy.** "Hide my real name in groups" gives you a different name in each group, and someone who leaves a group can't read its later messages.

## What Yap doesn't do yet

- **No backup.** If you lose your phone, your friends, groups and history are gone. A backup design is written and waiting for an outside review.
- **Not invisible.** Someone scanning nearby can tell a phone is running Yap.
- **A name is just a name.** The name someone shows in Yap is whatever they typed. Yap says so where it matters, for example in the "Let … in?" popup for groups.
- **Android only.** There is no iOS version.

## Known issues

The project's own (not independent) review lists open problems in the [security audit notes](https://github.com/MidnightWoulfe000-lab/-yap-messenger/blob/main/docs/audit/2026-11-25-security-audit.md). The agreed direction is in [SECURITY.md](https://github.com/MidnightWoulfe000-lab/-yap-messenger/blob/main/docs/SECURITY.md).

## Reporting a problem

If you find a security problem, please open an issue on the repository. Don't include anyone's private messages or keys.
