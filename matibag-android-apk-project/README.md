# MATIBAG — Android APK Project

Package ID: `com.matibag.drill`  
Version: `1.0.0` (Code 1)

## Option A: Build APK in the Cloud (No Android Studio Needed)
1. Create a new repository on GitHub and upload all files from this ZIP.
2. Open the **Actions** tab in your repository and click **Build Android APK** → **Run workflow**.
3. Wait ~2 minutes, then download `matibag-android-apk` from the Artifacts section and install the `.apk` on your Android phone.

## Option B: Build Locally with Android Studio
1. Extract this ZIP and open the folder in **Android Studio**.
2. Wait for Gradle sync to finish.
3. Click **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. Find your APK at `app/build/outputs/apk/debug/app-debug.apk`.

## Included Features
- Full MATIBAG Question Bank Drill bundled inside `app/src/main/assets/index.html`
- Native Android file chooser (`WebChromeClient.onShowFileChooser`) for importing PDF, CSV, JSON, and TXT reviewers
- Persistent `localStorage` across app restarts
- Custom launcher icons across all Android screen densities
