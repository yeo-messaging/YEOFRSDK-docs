# What's new

These docs always describe the current published versions. This page shows what changed in each release, and where to find the docs for that version.

If your app is on an earlier version, use the docs for your version. Some answers on this site may not apply to it. If you need answers for a specific version, [contact YEO](../support.md).

## Current versions

| Product | Version | What changed | Do users re-enrol? | Docs for this version |
|---|---|---|---|---|
| Capacitor | 0.5.1 | Moves to iOS 0.11.5, with Android 0.2.29 unchanged. Fixes a crash after about a minute of continuous camera frames on some iPhones, caused by per-frame image memory growth in the engine. The iOS face match bar is 0.45, and the iOS liveness models are updated. No API change. | No, from 0.5.0 | [Capacitor guide 0.5.1](https://yeo-messaging.github.io/YEOFRSDK-docs/capacitor/0.5.1/) |
| Cordova | 0.5.1 | Moves to iOS 0.11.5, with Android 0.2.29 unchanged. Fixes a crash after about a minute of continuous camera frames on some iPhones, caused by per-frame image memory growth in the engine. The iOS face match bar is 0.45, and the iOS liveness models are updated. No API change. | No, from 0.5.0 | [Cordova guide 0.5.1](https://yeo-messaging.github.io/YEOFRSDK-docs/cordova/0.5.1/) |
| Android | 0.2.29 | Runtime libraries now meet Google Play's 16 KB page size requirement. No API or behaviour change. | No, from 0.2.28 | [API reference 0.2.29](https://yeo-messaging.github.io/yeofrsdk-android-docs/0.2.29/) |
| React Native | 0.5.3 | Moves to iOS 0.11.5, with Android 0.2.29 unchanged. Fixes a crash after about a minute of continuous camera frames on some iPhones, caused by per-frame image memory growth in the engine. The iOS face match bar is 0.45, and the iOS liveness models are updated. No API change. The iOS camera view now runs with React Native's New Architecture on. | No, from 0.5.2 | [React Native guide 0.5.3](https://yeo-messaging.github.io/YEOFRSDK-docs/rn/0.5.3/) |
| Flutter | 0.5.2 | Moves to iOS 0.11.5, with Android 0.2.29 unchanged. Fixes a crash after about a minute of continuous camera frames on some iPhones, caused by per-frame image memory growth in the engine. The iOS face match bar is 0.45, and the iOS liveness models are updated. No API change. | No, from 0.5.1 | [Plugin README](https://github.com/YEOMessaging/yeofr-flutter/tree/v0.5.2#readme) (access from YEO) |
| iOS | 0.11.5 | Fixes a crash after about a minute of continuous camera use, seen on iPhone 17 Pro Max. Also includes 0.11.3: a newer liveness model and a stricter face match. No API change. | No, from 0.11.0 | [API reference 0.11.5](https://yeo-messaging.github.io/YEOFRSDK-docs/0.11.5/documentation/yeofr/) |

## Earlier versions

| Product | Version | What changed | Do users re-enrol? | Docs for this version |
|---|---|---|---|---|
| React Native | 0.5.2 | Moves to Android 0.2.29. The Android camera view delivers events in a way that works with newer React Native versions. | No, from 0.5.0 or 0.5.1 | [React Native guide 0.5.2](https://yeo-messaging.github.io/YEOFRSDK-docs/rn/0.5.2/) |
| Flutter | 0.5.1 | Moves to Android 0.2.29, with the same 16 KB change. No API or behaviour change. | No, from 0.5.0 | [Plugin README](https://github.com/YEOMessaging/yeofr-flutter/tree/v0.5.1#readme) (access from YEO) |
| Capacitor | 0.5.0 | First release, on Android 0.2.29 and iOS 0.11.2 | Does not apply | [Capacitor guide 0.5.0](https://yeo-messaging.github.io/YEOFRSDK-docs/capacitor/0.5.0/) |
| Cordova | 0.5.0 | First release, on Android 0.2.29 and iOS 0.11.2 | Does not apply | [Cordova guide 0.5.0](https://yeo-messaging.github.io/YEOFRSDK-docs/cordova/0.5.0/) |
| iOS | 0.11.2 | Updates the on-device liveness check. | No, from 0.11.0 | [API reference 0.11.2](https://yeo-messaging.github.io/YEOFRSDK-docs/0.11.2/documentation/yeofr/) |
| Android | 0.2.28 | New on-device recognition and liveness, framing hints, a new private Maven repository, and a required credential. | **Yes,** from any earlier version | [API reference 0.2.28](https://yeo-messaging.github.io/yeofrsdk-android-docs/0.2.28/) |
| iOS | 0.11.0 | New on-device recognition and liveness. | **Yes,** from any earlier version | [API reference 0.11.0](https://yeo-messaging.github.io/YEOFRSDK-docs/0.11.0/documentation/yeofr/) |
| React Native | 0.5.0, 0.5.1 | Move to Android 0.2.28 and iOS 0.11.0, with `isLive` and framing hints. 0.5.1 changes documentation only. | **Yes,** from 0.4.x or earlier | [React Native guide 0.5.0](https://yeo-messaging.github.io/YEOFRSDK-docs/rn/0.5.0/) |
| Flutter | 0.5.0 | Moves to Android 0.2.28 and iOS 0.11.0, with `isLive` and framing hints. | **Yes,** from 0.2.x or earlier | Ask YEO for access |

Moving from an older version? See [Upgrade and re-enrol](../guides/upgrade.md).
