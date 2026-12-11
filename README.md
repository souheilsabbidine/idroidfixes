# iDroid Fixes

**Experimental improvements for running iOS applications and system components on Android.**

[![APK build](https://github.com/souheilsabbidine/idroidfixes/actions/workflows/wifi-apk.yml/badge.svg)](https://github.com/souheilsabbidine/idroidfixes/actions/workflows/wifi-apk.yml)

[Builds & downloads](https://github.com/souheilsabbidine/idroidfixes/actions) · [Report an issue](https://github.com/souheilsabbidine/idroidfixes/issues) · [Original iDroid project](https://github.com/tiann/iDroid)

## About

iDroid Fixes is an unofficial experimental modification of iDroid, focused on improving compatibility and connectivity. The first milestone is Wi-Fi integration between the Android host and the iOS guest.

## Features and development status

| Feature | Status |
| --- | --- |
| Wi-Fi state bridge and guest integration | Experimental, untested |
| Local IPSW import | Included in test source, unverified |
| Separate Android package (dev.idroid.wifitest) | Configured in test source |
| Automated APK compilation | In development |
| Apple services and account compatibility | Future research, not supported or promised |

The Wi-Fi changes are based on [upstream PR #235](https://github.com/tiann/iDroid/pull/235). A Wi-Fi indicator or connection state does not by itself guarantee working internet access.

## Download and installation

1. Open the [Actions page](https://github.com/souheilsabbidine/idroidfixes/actions/workflows/wifi-apk.yml).
2. Select a successful build, if available.
3. Download the APK artifact and extract it.
4. Install the APK on a compatible Android device.

The test package is intended to coexist with the original iDroid installation. Keep the original app and its firmware data; do not uninstall it to test this version. The experimental app may require its own firmware setup. Root is not intended to be required.

**Warning:** This is development software. Successful compilation, installation, and Wi-Fi functionality have not yet been verified. Do not use it for important data or Apple account credentials.

## Building from source

The repository contains an experimental source archive and a GitHub Actions workflow. The build uses a macOS runner with Xcode, Android SDK 36, NDK 29, and additional native build tools.

See the [upstream build documentation](https://github.com/tiann/iDroid/blob/main/docs/building.md) for architecture and toolchain details.

## Roadmap

- Produce a working, separately installable test APK.
- Verify boot and local firmware import.
- Test Wi-Fi state, networking and stability on real Android hardware.
- Investigate additional iOS compatibility and Apple services where technically feasible.
- Document reproducible issues and fixes.

## Feedback

When reporting a problem, include your Android device, Android version, build number, reproduction steps and relevant logs. Remove personal information and credentials before sharing logs.

## Credits

Original iDroid project: [tiann/iDroid](https://github.com/tiann/iDroid). Credit to upstream contributors and the Wi-Fi patch authors. This repository is an independent experimental modification, not an official Apple or iDroid release. Upstream source remains subject to its applicable licenses.
