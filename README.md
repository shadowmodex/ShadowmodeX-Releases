# ShadowmodeX releases

Signed release builds of the ShadowmodeX Android app. No source code is published here.

Each release carries exactly two assets:

| Asset | What it is |
| --- | --- |
| `app-release.apk` | the signed APK |
| `update.json` | `versionCode`, `versionName`, the APK asset's name, its SHA-256, `mandatory`, and release notes |

The app reads `releases/latest` and the `update.json` asset over the public GitHub
API with no credentials of any kind, then verifies the download before offering it
to Android's installer: the bytes must match the published SHA-256, the package must
be `com.shadowmodex.app`, the version code must be greater than the installed one and
must equal what the release advertised, and the signing certificates must be identical
to those of the copy already installed. Anything else is refused and not installed.

Updates are installed in place. Nothing is uninstalled and no application data is
cleared, so accounts, conversations and on-device encryption keys are preserved.
