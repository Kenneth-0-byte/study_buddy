Study Buddy - Starter Android Studio Project
===========================================

What's included:
- Minimal Android Studio project (Kotlin) with two activities:
  - MainActivity: simple button to open a bundled PDF.
  - PdfActivity: displays a PDF from the assets folder using android-pdf-viewer.
- Sample subject PDFs are in app/src/main/assets/ (created (via Pillow)).

How to open and build:
1. Open Android Studio.
2. Choose "Open" and select the project directory: /mnt/data/studybuddy_starter/StudyBuddy
3. Let Android Studio sync Gradle. It may download the Android Gradle Plugin and Gradle distribution.
4. To run on a connected device:
   - Build → Build Bundle(s) / APK(s) → Build APK(s)
   - Or use the Run ▶ button to install on a device/emulator.
5. To create a Play Store bundle (AAB):
   - Build → Generate Signed Bundle / APK → Android App Bundle
   - Create or use your existing signing key (.jks) when prompted.

Important notes:
- The project uses the library 'com.github.barteksc:android-pdf-viewer:3.2.0-beta.1'. Gradle will fetch it automatically.
- If Android Studio asks to update Gradle or the Android Gradle Plugin, accept the recommended stable versions.
- Replace the sample PDFs in app/src/main/assets/ with your full study notes PDFs. Files kept there are available offline inside the app.
