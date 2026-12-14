FOCUS 15 - Android app

EASIEST: GET THE APK WITHOUT INSTALLING ANYTHING (GitHub builds it for you)
1. Make a free account at github.com and create a new repository (any name).
2. Click "uploading an existing file" and drag in EVERYTHING inside this folder
   (including the hidden .github folder - if it will not upload, use Add file > Create new file,
   name it .github/workflows/build-apk.yml and paste the file contents).
3. Open the Actions tab > "Build Android APK" > Run workflow. Wait 3-6 minutes.
4. Open the finished run > Artifacts > download Focus15-APK (a zip with app-debug.apk).
5. Copy app-debug.apk to your phone, tap it, allow "Install unknown apps", install.
6. Open Focus 15 > Data tab > Turn on reminders > allow notifications and alarms.

OR BUILD ON YOUR PC: install Node 20, JDK 17, Android Studio; run
   npm install && npx cap sync android && cd android && gradlew assembleDebug
APK: android/app/build/outputs/apk/debug/app-debug.apk
