# Expo Sample APK

This is a minimal Expo (React Native) app and configuration to build an Android APK with EAS Build.

## Prerequisites
- Node.js 18+
- A free Expo account: https://expo.dev/signup
- Android device or emulator (for testing)

## Install dependencies
```powershell
# From the project root
npm install
```

## Login to Expo (required for EAS Build)
```powershell
npx expo login
```

## Configure EAS (already included)
- `eas.json` defines:
  - `build.preview.android.buildType = "apk"` to build a directly-installable APK
  - `build.production.android.buildType = "app-bundle"` for Play Store AAB
- `app.json` includes an Android package (`com.example.exposample`) and `versionCode`.

If you want your own package name, edit `android.package` in `app.json`.

## Build an APK
```powershell
# Initialize EAS in this project (creates .eas folder)
npx eas init --non-interactive

# Trigger an Android APK build using the preview profile
npx eas build --platform android --profile preview
```

During the first Android build, choose:
- Let EAS manage your Android Keystore (recommended), or provide your own.

When the build finishes, EAS prints a URL to download the APK. You can also view it from your Expo dashboard: https://expo.dev/accounts

## Run locally
```powershell
npm start
# Then press "a" in the terminal to open Android, or scan the QR in Expo Go
```

## Release (AAB for Play Store)
```powershell
# Build a production AAB
npx eas build --platform android --profile production
```

## Notes
- React Native SDK/Expo version is defined in `package.json`.
- `runtimeVersion.policy` is set to `sdkVersion` for compatibility with EAS updates.
- To change app name/icon/splash, edit `app.json` and files in `assets/`.
