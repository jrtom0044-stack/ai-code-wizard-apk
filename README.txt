AI Code Wizard — Cordova Android project bundle
==================================================

What's included
- www/index.html    (your web app)
- www/Logo2.jpeg    (your logo, copied if present)
- config.xml
- package.json

How to build an Android APK (basic steps)
-----------------------------------------
1) Install Node.js (>=14), npm
2) Install Cordova globally:
     npm install -g cordova
3) Install Android Studio and Android SDK. Set environment variables:
     ANDROID_HOME -> path to Android SDK
     Add platform-tools and tools to your PATH
4) Unzip this project and open a terminal inside the project folder.
5) Create a Cordova project (if you prefer) or use this folder as your project root:
     cordova create . com.yourcompany.aicodewizard AICodeWizard
   (If you used the command above, replace www/ with the included www/)
6) Add Android platform:
     cordova platform add android
7) Copy the included www/ into the project's www/ (if needed).
8) Build the Android APK:
     cordova build android --release
9) The unsigned APK will appear at:
     platforms/android/app/build/outputs/apk/release/app-release-unsigned.apk
10) Sign and zipalign the APK (using apksigner or jarsigner & zipalign):
     apksigner sign --ks yourkey.keystore --out app-release-signed.apk app-release-unsigned.apk

Notes
- This bundle does NOT include the Cordova platform or the Android SDK; those must be installed locally.
- If you want, I can provide a step-by-step script or help you through building on your machine.
- After build, to install on Android device, enable USB debugging and run:
     adb install -r app-release-signed.apk

