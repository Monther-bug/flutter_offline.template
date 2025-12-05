# Strictly Offline Flutter Template

This project is configured to work in a strictly offline environment after an initial one-time online setup.

## ⚠️ Critical: One-Time Online Setup

**You must perform these steps while you still have internet access.**

These commands will download all necessary Flutter engine artifacts, Dart packages, and Android Gradle dependencies to your local cache.

1.  **Download Dart Packages:**
    ```bash
    flutter pub get
    ```

2.  **Cache Android Gradle Artifacts:**
    Run a build to force Gradle to download all dependencies.
    ```bash
    flutter build apk --debug
    ```
    *Note: This may take a while as it downloads the Gradle distribution and all plugins.*

3.  **Cache iOS Artifacts (macOS only):**
    If you are on macOS and developing for iOS:
    ```bash
    flutter build ios --no-codesign
    ```

4.  **Verify Setup:**
    Disconnect your internet and try running the app to ensure everything is cached.

## 🚫 Offline Development Rules

1.  **Do NOT add online-only packages:** Avoid packages like `firebase_core` or `google_fonts` (unless you download the fonts assets locally).
2.  **Use Local Assets:** Always use `Image.asset()` instead of `Image.network()`.
3.  **Do NOT run `flutter pub get`:** This command tries to contact pub.dev. If you accidentally run it, it will fail offline.
4.  **Do NOT run `flutter upgrade`:** This requires internet.

## 🛠 Building & Running Offline

When you are offline, use the following commands to prevent build tools from trying to "phone home".

### Android
To run on an Android device/emulator without checking for Gradle updates:

```bash
cd android
./gradlew assembleDebug --offline
```

Or simply run via Flutter (if everything is perfectly cached, this usually works, but the gradle flag is safer if you encounter issues):

```bash
flutter run
```

If `flutter run` hangs or tries to connect, use the native Gradle wrapper directly as shown above to build the APK, then install it manually or let Flutter discover the built artifact.

### iOS
```bash
flutter run --offline
```
*(Note: `--offline` flag support varies by Flutter version, but standard `flutter run` should work if CocoaPods are cached).*

### Web
To run offline on the web, you must use the HTML renderer to avoid downloading CanvasKit, and ensure you are not using online fonts.

```bash
flutter run -d chrome
```
*(Note: The project is configured in `web/index.html` to force the HTML renderer, so no extra flags are needed).*

## 📁 Project Structure

-   `pubspec.yaml`: Minimal configuration. `assets` section is ready for local images.
-   `android/gradle.properties`: Configured for Gradle daemon and caching.
-   `lib/main.dart`: Minimal "Hello World" with no external resource requirements.
