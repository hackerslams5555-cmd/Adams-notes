Adam's Notes - Android Studio project

WHAT THIS IS
A native Android WebView wrapper around the Adam's Notes app. The app's HTML is bundled locally in app/src/main/assets/index.html. Notes are stored in WebView local storage on the device.

BUILD APK
1. Install Android Studio (stable version) on a computer.
2. Open Android Studio and choose Open.
3. Select the AdamsNotes_AndroidStudio folder (the folder containing settings.gradle.kts).
4. Allow Android Studio to download the Gradle/Android Gradle Plugin dependencies and Android SDK platform 35 if prompted.
5. Wait for Gradle Sync to finish.
6. Choose Build > Build Bundle(s) / APK(s) > Build APK(s).
7. The debug APK is normally created at app/build/outputs/apk/debug/app-debug.apk.

NOTES
- This ZIP is an Android Studio source project, not a prebuilt APK.
- The app runs offline; no internet permission is required.
- Notes use local storage on this device. Clearing app data or uninstalling may erase them.
- Reminder alerts from the web app are intended for use while the app is open; this project does not yet implement reliable background Android alarms/notifications.
