# Flit – Curved Arrow Puzzle (Android)

A native Android app for the Flit puzzle game, ready for Google Play. The whole game runs inside the
app and works fully offline: levels, Pip the bird, sounds, music, vibration and saved progress.

- Package: `com.karky.flitbird` · version 1.0.0 (versionCode 1)
- Targets Android 16 (API 36), as Google Play requires; runs on Android 7.0 (API 24) and newer
- Only permission: vibration. No internet, no ads, no tracking.

**To publish on Google Play, follow [PLAY-STORE-GUIDE.md](PLAY-STORE-GUIDE.md).**

## Build

**On GitHub (no software needed):** upload this folder to a private repository. The **Build Flit**
workflow runs on every push (or from Actions → Run workflow) and produces `Flit-test.apk`. After you add
the four signing secrets from your private key package, it also produces `Flit-release.aab` for Google
Play and a signed `Flit-release.apk`.

**In Android Studio (Narwhal 3 or newer):** File → Open this folder → Build → Generate App Bundles or APKs.

**Command line (JDK 17 + Android SDK 36):** `./gradlew assembleDebug` (test APK) or, with the
`FLIT_KEYSTORE_FILE`, `FLIT_KEYSTORE_PASSWORD`, `FLIT_KEY_ALIAS`, `FLIT_KEY_PASSWORD` environment
variables set, `./gradlew bundleRelease`.

## What's inside

| Path | Purpose |
|---|---|
| `app/src/main/java/com/karky/flitbird/MainActivity.java` | Full-screen WebView shell: edge-to-edge insets, Android 16 predictive back, pause when backgrounded, font scaling up to 130% |
| `app/src/main/assets/index.html` | The game, with fonts (SIL Open Font License) and Material Symbols icons (Apache 2.0) built in |
| `app/src/main/res/` | App icons (adaptive + legacy), theme, backup rules (only saved progress is backed up) |
| `store-listing/` | Play Store icon, feature graphic and 6 phone screenshots |
| `docs/` | Public Privacy Policy and Terms pages for GitHub Pages |
| `.github/workflows/build.yml` | Builds the test APK, and the signed `.aab` once secrets are set |

Back button: closes a dialog, pauses during a game, returns to the home screen, and leaves the app
from the home screen.
