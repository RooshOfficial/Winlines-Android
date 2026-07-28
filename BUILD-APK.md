# Building the Winlines APK

The APK could not be compiled where this project was generated — building one
requires the Android SDK (aapt2, d8, android.jar), which was not reachable from
that machine. Everything else is here and ready. Pick whichever route suits you.

## Route 1 — GitHub Actions (no software to install)

1. Create a new GitHub repository and push this `android` folder to it as the repo root.
2. Open the **Actions** tab. The `Build Winlines APK` workflow runs on push, or
   start it manually with **Run workflow**.
3. When it finishes, download the `winlines-apk` artifact. Inside is
   `app-debug.apk` — copy it to your phone and open it.

Debug APKs install fine by sideloading. Android will ask you to allow installs
from your file manager or browser the first time.

## Route 2 — Android Studio

1. **File → Open**, choose this `android` folder.
2. Let it sync. Android Studio downloads Gradle and the SDK pieces itself.
3. **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. The APK lands in `app/build/outputs/apk/debug/`.

To run it straight onto a connected phone, just press Run.

## Route 3 — command line

Needs the Android SDK and JDK 17 installed, with `ANDROID_HOME` set.

```bash
gradle wrapper --gradle-version 8.7   # only needed once
./gradlew assembleDebug               # debug APK
./gradlew assembleRelease             # release APK
```

## Signing a release build

`app/build.gradle` currently signs release builds with the debug key so the
build works out of the box. For anything you distribute, generate a real key:

```bash
keytool -genkey -v -keystore winlines.jks -keyalg RSA \
        -keysize 2048 -validity 10000 -alias winlines
```

Then replace `signingConfig signingConfigs.debug` in the release block with a
proper `signingConfigs { release { ... } }` entry pointing at that keystore.

## What is in here

| Path | What it is |
|---|---|
| `app/src/main/assets/` | The game itself — HTML, service worker, icons |
| `app/src/main/java/.../MainActivity.java` | WebView host: portrait, no zoom, keeps the screen on |
| `app/src/main/res/mipmap-*/` | Launcher icons, all densities |
| `app/build.gradle` | minSdk 21, targetSdk 34 |

The game runs entirely offline from assets. It needs no internet permission,
and the manifest requests none.
