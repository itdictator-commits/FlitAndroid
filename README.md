# Flit – Curved Arrow Escape (Android)

A native Android app for the Flit puzzle game. The whole game runs inside the app and works
fully offline: levels, bird, sounds, music, vibration and saved progress.

- Package: `com.flit.arrowescape`
- Android 7.0 (API 24) or newer, portrait only
- Game source: `app/src/main/assets/index.html`

---

## Option A: Build the APK on GitHub (free, no software to install)

1. Make a free account at github.com and create a **new repository** (it can be private).
2. On the repository page, choose **Add file → Upload files**. Drag in **everything inside this
   folder**, including the hidden `.github` folder. On Windows/Mac, turn on "show hidden files"
   first if you can't see it. Then click **Commit changes**.
3. Open the **Actions** tab. The **Build APK** job starts by itself and takes about 3–5 minutes.
   You can also start it from **Build APK → Run workflow**.
4. When it shows a green tick, open the run. Under **Artifacts**, download **Flit-APK**. Unzip it
   to get **`Flit-debug.apk`**.
5. Copy the APK to your phone and tap it. Allow **Install unknown apps** when Android asks.

> If the hidden `.github` folder didn't upload, create the file
> `.github/workflows/build-apk.yml` with **Add file → Create new file** and paste in its contents.

## Option B: Android Studio

1. Install Android Studio (Koala or newer).
2. **File → Open** and choose this folder. Wait for Gradle sync to finish.
3. **Build → Build App Bundle(s) / APK(s) → Build APK(s)**.
4. Click **locate** in the notification. The APK is at `app/build/outputs/apk/debug/app-debug.apk`.
   To run it straight on a phone, plug it in with USB debugging on and press ▶ Run.

## Option C: Command line (JDK 17 + Android SDK installed)

```
./gradlew assembleDebug        # Windows: gradlew.bat assembleDebug
```

---

## Updates and the Play Store

A debug APK is signed with a temporary key. If you build a new version on a different machine or
a new GitHub run, Android may refuse to install it over the old one. If that happens, uninstall the
old one first. Your saved progress is lost when you uninstall.

To get a permanent signing key (needed for the Play Store and for smooth updates):

1. Create a keystore once and **keep it safe**. If you lose it, you can't update the app.
   ```
   keytool -genkeypair -v -keystore flit.jks -alias flit -keyalg RSA -keysize 2048 -validity 10000
   ```
2. In GitHub, go to **Settings → Secrets and variables → Actions** and add these secrets:
   - `FLIT_KEYSTORE_BASE64`: the keystore as base64 (`base64 -w0 flit.jks`; on Mac use `base64 -i flit.jks`)
   - `FLIT_KEYSTORE_PASSWORD`, `FLIT_KEY_ALIAS` (`flit`), `FLIT_KEY_PASSWORD`
3. Run the workflow again. The artifact will also contain `Flit-release.apk` and
   `Flit-release.aab`. Upload the `.aab` file to Google Play Console.

Before each new release, raise `versionCode` (and `versionName`) in `app/build.gradle`.

## What's in the app

| File | Purpose |
|---|---|
| `MainActivity.java` | Full-screen WebView shell. Handles the back button, pausing when the app goes to the background, and saving state |
| `assets/index.html` | The game, with fonts (Boogaloo, Capriola, Source Code Pro — SIL Open Font License) and Material Symbols icons (Apache 2.0) built in so it works offline: curved-arrow engine, level generator with solvability check, bird animations, UI, audio, saved progress |
| `res/mipmap-*` | App icons, including adaptive icons for Android 8+ |

Back button: closes a dialog, pauses during a game, returns to the home screen, and exits the app
from the home screen.
