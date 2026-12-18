# Sawti AI Android project

This starter app converts speech through Android's built-in speech recognition service using the Egyptian Arabic locale (`ar-EG`).

## Important
- It is a personal-use starter, not an offline Whisper app.
- Recognition may use the device's installed speech service and may require internet; behavior depends on the Android device/service.
- No paid API key is embedded.
- The app currently listens to live microphone speech; it does not transcribe imported audio files.

## Build APK
Use Android Studio with Android SDK 35 and JDK 17, then build `app` > `assembleDebug`.
A GitHub Actions workflow is also included: push the project to a GitHub repository and run the workflow manually; download the `SawtiAI-debug-apk` artifact.
