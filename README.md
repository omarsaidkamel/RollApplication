# Roll Application

A small native Android dice roller built with Kotlin. Tap the roll button to generate a value from 1 to 6 and display the corresponding drawable.

## What it demonstrates

- An Android Activity with a button click listener.
- Random number generation with `kotlin.random.Random`.
- Mapping a random value to one of six dice drawables.
- Updating an `ImageView` and displaying a short Toast.

## Requirements

The checked-in build uses:

| Component | Version / setting |
| --- | --- |
| Android Gradle Plugin | 7.3.1 |
| Gradle wrapper | 7.4 |
| Kotlin plugin | 1.7.20 |
| Android compile / target SDK | 32 |
| Minimum Android SDK | 21 |
| JVM bytecode target | 1.8 |

Use JDK 11 for this legacy Android build and install Android SDK Platform 32. Open the project with an Android Studio installation compatible with these build files before considering toolchain upgrades.

## Run locally

```bash
git clone https://github.com/omarsaidkamel/RollApplication.git
cd RollApplication
```

1. Open the repository folder in Android Studio.
2. Configure the Android SDK location for your machine and sync Gradle.
3. Start an Android emulator (API 21 or later), or connect a device with USB debugging enabled.
4. Select the `app` run configuration and press **Run**.

For a command-line debug build on macOS/Linux:

```bash
bash gradlew assembleDebug
```

On Windows, use `gradlew.bat assembleDebug`. The debug APK is produced under `app/build/outputs/apk/debug/` after a successful build.

## Try it

Tap **Roll** repeatedly. Each tap selects one of the six dice faces; repeated values are valid random outcomes. A short Arabic Toast is also shown.

## Code map

| Path | Purpose |
| --- | --- |
| [MainActivity.kt](app/src/main/java/android/example/roll/MainActivity.kt) | Roll logic and event handler |
| [activity_main.xml](app/src/main/res/layout/activity_main.xml) | Screen layout |
| `app/src/main/res/drawable/dice_1.xml` … `dice_6.xml` | Dice artwork |
| [app/build.gradle](app/build.gradle) | Android build settings |

## Verification

Android unit/instrumentation test scaffolds are present. The Gradle build, device interaction, and tests have not been run during this documentation update. No app screenshots are checked in.

