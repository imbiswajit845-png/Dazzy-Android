# Dazzy Android Assistant — V1 Starter

This is an actual native Android Studio project (not a mockup and contains no images). V1 currently includes:
- Red/black Compose UI
- Network online/offline status (refresh button)
- Text commands and Android speech-recognition launch
- Android Text-to-Speech responses
- Shortcuts to dialer, SMS composer, clock/alarm, settings, camera, YouTube
- A basic local command counter stored on device

## Important current limitations
- This is a starter build; no APK was compiled in this environment (Android SDK/Gradle not installed here).
- The speech recognizer uses Android's installed recognition service; offline speech availability varies by device and installed language pack.
- Calls and texts open the native dialer/composer. The app does not place calls or send SMS automatically.
- Online AI integration, true habit-learning/recommendations, background wake phrase, and deeper automation are not implemented yet. They are next milestones.

## Build/install
1. Install Android Studio on a PC.
2. Open this folder (`DazzyAndroid`) in Android Studio.
3. Allow Gradle sync and install the SDK if prompted.
4. Connect Vivo X200T with USB debugging enabled (Developer Options), or build APK via **Build > Build APK(s)**.
5. Install on your phone and grant microphone permission when prompted.

Package: `com.dazzy.assistant`

## Build APK using GitHub Actions (without installing Android Studio)
1. Create a GitHub repository and upload/push the contents of this project to its `main` branch.
2. Open the repository's **Actions** tab. If prompted, enable workflows.
3. Choose **Build Dazzy Android APK** and press **Run workflow** (or wait for the push workflow).
4. Open the completed workflow run, scroll to **Artifacts**, and download `Dazzy-debug-apk`.
5. Extract the artifact; it contains `app-debug.apk`. Transfer it to your Vivo and install it. Android may ask you to allow installs from the file manager/browser you use.

This workflow builds an unsigned-for-store debug APK suitable for personal testing. It has not been built or tested on a physical device yet.
