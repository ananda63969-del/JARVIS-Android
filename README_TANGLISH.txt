JARVIS Android starter project - Samsung Galaxy A22 / Android 12

IMPORTANT:
- This is Android source code, NOT an installable APK.
- It must be compiled by an Android build environment before installation.
- This starter uses Android SpeechRecognizer. Recognition availability and offline support depend on the phone's installed speech service and language packs.
- Continuous listening is experimental. Android/OEM battery and microphone restrictions can stop it. This is NOT a guaranteed always-on wake-word engine.
- The current wake phrase detector checks the English phrase "Starting JARVIS". Tamil/Tanglish free-form recognition and reliable wake-word detection need a dedicated offline speech/wake-word engine and further integration.
- It does not yet perform general AI tasks or control other apps.

Build:
1. Open this folder in Android Studio (or a compatible Android IDE).
2. Let Gradle sync; use JDK 17.
3. Build > Build APK(s).
4. Install the generated debug APK on the phone and grant microphone permission.
5. Tap START JARVIS and keep its foreground notification visible.

Phone-only route:
A cloud Android build workflow can compile this source, but it requires uploading the project to a build service/repository and signing/installing the resulting APK. Do not upload private keys or passwords.
