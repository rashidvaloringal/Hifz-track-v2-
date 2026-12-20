# Al-Halaqah — Offline-first Android preparation

This folder contains the original website source from the supplied ZIP, plus an Android/Capacitor wrapper configuration and changes to prepare the 604 page-specific QPC fonts automatically.

## Important status

This is an **Android-ready source package**, not a compiled or device-tested APK. The current environment does not contain the Android SDK/Gradle Android build toolchain and cannot access the external Quran font host to retrieve all 604 font binaries. Do not treat this package as a finished APK.

## What has been changed

- The website files are placed in `www/` so Capacitor can package them into the APK.
- Capacitor is configured with a local `webDir`; no remote `server.url` is configured. This is essential: the app starts from packaged local assets rather than depending on the Vercel website.
- Android native builds skip PWA service-worker registration; the HTML, CSV datasets, SVG icon and bundled Indo-Pak font ship inside the APK.
- The manual **Download All Fonts** button has been removed.
- The app now automatically prepares the 604 QPC page fonts on first online launch, reports progress, stores each font in IndexedDB, and retries missing fonts on a later online launch.
- Once the font counter reaches **604 / 604**, all 604 page-specific fonts have been stored on that device and the page fonts can be used offline.

## A required first-run step

Install and open the app while connected to the internet. Keep the app open until the page-font counter reaches **604 / 604**. The 604 page fonts are hosted externally and were not present in the supplied ZIP, so they cannot honestly be described as pre-bundled into this APK source package. The current implementation downloads them automatically on first run and stores them locally. If the connection drops or a font request fails, reopen the app online to retry. Do not switch to offline mode until the counter is 604 / 604.

The supplied ZIP contains `DigitalKhattIndoPak.otf`, but it does **not** contain `DigitalKhattQuranic.otf`, although the HTML references that filename. The app's QPC per-page font fallback may therefore use the system/Amiri fallback until all QPC page fonts have been prepared. A licensed/correct copy of that missing font should be added if the original app owner has it.

## Build the Android APK

Requirements:
- Node.js 22+
- JDK 21
- Android Studio with Android SDK Platform 35 and Build Tools installed
- An Android 9/10 tablet for final testing

From this folder:

```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```

In Android Studio:
1. Let Gradle sync.
2. Ensure the app's `minSdk` is at least 24 (Android 7+; Android 9/10 are supported).
3. Build > Build Bundle(s) / APK(s) > Build APK(s).
4. Install the generated debug APK on the tablet for testing.

For a command-line debug build after Android Studio/SDK setup:

```bash
cd android
./gradlew assembleDebug
```

Expected output:

`android/app/build/outputs/apk/debug/app-debug.apk`

## Testing checklist before relying on it offline

1. Install while online and wait for 604 / 604 page fonts.
2. Open all 604 Madani pages and verify the exact page glyphs/line layout.
3. Open Indo-Pak pages and verify the bundled Indo-Pak font.
4. Add/edit students, marks, lessons, assignments and drawings; force-close and reopen; verify IndexedDB persistence.
5. Generate and save a PDF report.
6. Export a JSON backup, clear app data on a test device, then import/restore.
7. Test every audio recitation path offline. Audio is not currently bundled in the supplied source; remote audio may remain unavailable offline unless played files are cached or audio is separately downloaded.
8. Test every user-facing download/save action on Android 9 and 10. Browser blob downloads and native Android Downloads-folder integration require device testing and may need a dedicated native bridge; they are not certified by this source-only preparation.
9. Enable airplane mode, force-stop the app, relaunch, and repeat the tests.

## Offline limitations that must be addressed/verified

- The 604 QPC page fonts are **automatically downloaded**, not embedded in the APK. This avoids a manual button but requires one complete online preparation run per installation.
- Google Fonts CSS in the original HTML remains an online dependency for preferred UI typefaces; system fallbacks will render the UI offline, but exact typography may differ until these fonts are bundled locally.
- Recitation audio is not included in the provided ZIP. Full offline audio requires an explicit audio package/cache strategy and sufficient storage.
- PDF/export/download functionality must be tested in the native Android WebView; the original source was designed as a PWA and does not include a verified native Android Downloads bridge.
- Local browser storage (IndexedDB) is device-local. Uninstalling the app or clearing its storage can erase records; export backups regularly.

## References

- Capacitor Android support and setup: https://capacitorjs.com/docs/android
- Android WebView local asset loading: https://developer.android.com/develop/ui/views/layout/webapps/load-local-content
- Android DownloadManager: https://developer.android.com/reference/android/app/DownloadManager
