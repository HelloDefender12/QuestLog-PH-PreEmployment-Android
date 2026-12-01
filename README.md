# Quest Log: Philippine Pre-Employment Trials (Android Project)

This archive contains the complete, ready-to-compile Android project for the **Quest Log: Philippine Pre-Employment Trials** mobile app.

---

## Option A: Build the `.apk` in the Cloud via GitHub Actions (No PC or Android Studio Required)
1. Create a free repository on [GitHub](https://github.com/new).
2. Upload all extracted files and folders from this archive (including the `.github` folder) into that repository.
3. Open the **Actions** tab in your GitHub repository and select **Build Android APK** (or push a commit to trigger it).
4. Once the build finishes (~90 seconds), download **QuestLog-PH-PreEmployment-APK** from the **Artifacts** section and install `app-debug.apk` on your Android device.

---

## Option B: Build Locally with Android Studio
1. Extract this `.zip` archive to a folder on your computer.
2. Open **Android Studio** and select **Open** -> choose the extracted `QuestLog-PH-Android` folder.
3. Wait for Gradle sync to complete.
4. In the top menu, click **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Locate the generated `app-debug.apk` inside `app/build/outputs/apk/debug/`.

---

## Option C: Instant Mobile Preview
Open `app/src/main/assets/index.html` directly in Chrome or any mobile browser to use the interactive Quest Log immediately.
