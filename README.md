# EchoMind AI — Android APK Build Package

This archive contains the mobile-optimized **EchoMind AI** web app and **Capacitor 7 Android native project configuration** with background foreground service permissions for **WhatsApp, MS Teams, Zoom, and Google Meet** call capture (even with wired/Bluetooth headphones connected).

## Option 1: Build APK in the Cloud (No Android Studio Required — Free via GitHub Actions)
1. Create a new GitHub repository and upload all files from this ZIP.
2. Open the **Actions** tab in your GitHub repository and click **Build Installable Android APK** -> **Run workflow**.
3. Once finished (takes ~2 minutes), download **`EchoMind-AI-Android-APK`** (`app-debug.apk`) from the workflow Artifacts.
4. Transfer `app-debug.apk` to your Android phone and tap it to install (enable *"Install from unknown sources"* if prompted).

## Option 2: Build Locally with Android Studio / CLI
```bash
npm install
npx cap add android
cp android-native/AndroidManifest.xml android/app/src/main/AndroidManifest.xml
mkdir -p android/app/src/main/java/com/echomind/secondbrain/
cp android-native/*.java android/app/src/main/java/com/echomind/secondbrain/
npx cap sync android
cd android && ./gradlew assembleDebug
```
Your installable APK will be generated at:
`android/app/build/outputs/apk/debug/app-debug.apk`

## Important Android Setup After Installing APK
- Grant **Microphone**, **Nearby Devices (Bluetooth)**, and **Notifications** permissions when prompted on first launch.
- Go to **Android Settings -> Apps -> EchoMind AI -> Battery -> Unrestricted** so Android OS never kills background call recording while WhatsApp, Teams, Zoom, or Google Meet is on screen.
