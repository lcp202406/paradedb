WebView Android app for PostgREST notes

Build and run

- Preferred: Open the `android` folder in Android Studio (Flamingo+), then click Run to install on a device/emulator.
- CLI (requires system Gradle):
  - cd /workspace/android
  - gradle assembleDebug
  - The APK will be at app/build/outputs/apk/debug/app-debug.apk

Notes

- The app loads `app/src/main/assets/index.html` in a WebView and makes HTTP requests to the configured PostgREST endpoint.
- Cleartext HTTP is allowed for `47.109.144.175` via `res/xml/network_security_config.xml`.
- If your API host changes, edit `API_BASE_URL` in the HTML.
- If you prefer using the Gradle wrapper, add `gradle/wrapper/gradle-wrapper.jar` (not included here) or regenerate the wrapper in Android Studio.
