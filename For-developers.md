# For developers

## Where things are

| Folder | What is in it |
| --- | --- |
| `android/` | The Android app (Kotlin, Jetpack Compose), including nearby messaging |
| `core/` | Shared Rust core |
| `endpoint/` | The Rust encrypted messaging endpoint |
| `native/` | The bridge between the Android app and the Rust code |
| `relay-server/` | The internet relay (set aside for now) |
| `groups/` | Group rules and engine |
| `experiments/` | Isolated, tested experiments. Not in the app |
| `docs/` | Architecture, security, proposals and audit notes |

## Build and test

Steps are in [android/README.md](https://github.com/MidnightWoulfe000-lab/-yap-messenger/blob/main/android/README.md). The main commands, from `android/`:

```
./gradlew.bat :app:assembleDebug :app:testDebugUnitTest :app:lintDebug :app:assembleDebugAndroidTest
./gradlew.bat :app:connectedDebugAndroidTest
```

The second needs an emulator or phone. Rust tests run with `cargo test` inside each Rust folder. For hands-on checks with real phones, see [testing on Android](https://github.com/MidnightWoulfe000-lab/-yap-messenger/blob/main/docs/testing-android.md).

Every push to `main` builds a signed debug APK and publishes it as the `debug-latest` release, which the app's **Check for update** reads.

## Ground rules

- Read [AGENTS.md](https://github.com/MidnightWoulfe000-lab/-yap-messenger/blob/main/AGENTS.md) first. Nearby messaging, encryption, storage and the Rust code are **protected**: interface work must not change them, and changes to them need their own review.
- Don't invent cryptography or group rules. Write a proposal and get it reviewed. See [ARCHITECTURE.md](https://github.com/MidnightWoulfe000-lab/-yap-messenger/blob/main/docs/ARCHITECTURE.md), [SECURITY.md](https://github.com/MidnightWoulfe000-lab/-yap-messenger/blob/main/docs/SECURITY.md) and [GROUP_MECHANICS.md](https://github.com/MidnightWoulfe000-lab/-yap-messenger/blob/main/docs/GROUP_MECHANICS.md).
- Interface changes follow the [design system](https://github.com/MidnightWoulfe000-lab/-yap-messenger/blob/main/docs/design-system.md). Never show made-up devices, routes or deliveries.
- Emulator tests don't prove real-phone behaviour, multi-hop delivery or production readiness.
- Use plain British English in documentation and commit messages.

## Licence

GPL-3.0 (core) and AGPL-3.0 (endpoint and Android native code). See [LICENSE](https://github.com/MidnightWoulfe000-lab/-yap-messenger/blob/main/LICENSE).
