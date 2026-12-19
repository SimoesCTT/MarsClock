# Mars Clock


<!-- payhip-funnel -->
> **▶ Get Mars Clock ready to use:** [Buy on Payhip — instant download](https://payhip.com/b/Zog1c?utm_source=github&utm_medium=readme&utm_campaign=MarsClock) · Support: amexsimoes@gmail.com
> Prefer building from source? This repo has you covered — see the install/build docs below.
<!-- /payhip-funnel -->

A Martian timekeeper for Android. No ads, no trackers, no INTERNET permission.

## Features

- Live Mars Coordinated Time (MTC)
- Darian calendar with tasks and notes per sol
- Recurring tasks ("every N sols")
- Reminders at a given MTC time
- Live mission sols for Curiosity and Perseverance
- Jump to any Mars year
- All data stored locally (Room/SQLite)

## Screenshots

(to be added)

## Permissions

| Permission | Why |
|---|---|
| `POST_NOTIFICATIONS` | To show task reminders (Android 13+) |
| `SCHEDULE_EXACT_ALARM` | To fire reminders at the exact MTC time |
| `RECEIVE_BOOT_COMPLETED` | To reschedule reminders after reboot |

**This app does not request the `INTERNET` permission.** It cannot phone home.

## Building

Requires JDK 17+ and Android SDK 34.

    ./gradlew assembleDebug

APK lands at `app/build/outputs/apk/debug/app-debug.apk`.

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).

## Install

### Download an APK

Download the APK attached to a release on the
[Releases page](https://github.com/SimoesCTT/MarsClock/releases), transfer it to
your Android device if needed, and open it to install (you may need to allow
installing from your browser/file manager). The release workflow attaches a debug APK because the release build type needs the maintainer's local signing keystore, which is not stored in this repository or in CI; a signed release build must be produced locally by the maintainer.

### Build from source

Requirements: Android Studio, or JDK 17 plus the Android SDK.

```bash
git clone https://github.com/SimoesCTT/MarsClock.git
cd MarsClock
./gradlew assembleDebug
```

The debug APK is written under `app/build/outputs/apk/debug/`. You can also
open the project in Android Studio and run/build it from there.
