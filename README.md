# Archer Hunter: app project

## Android APK, no Android Studio (easiest)
1. Make a free GitHub account and create a new repository.
2. Upload everything in this folder (keep the .github folder).
3. Open the repository's Actions tab, run "Build Android APK", wait a few minutes.
4. Open the finished run, download "archer-hunter-apk", unzip, copy app-debug.apk to your phone and install it (allow "install unknown apps").

## Android APK on your computer
Install Node.js 20 and Android Studio, then:
    npm install
    npx cap add android
    npx cap sync android
    npx cap open android
In Android Studio: Build > Build Bundle(s) / APK(s) > Build APK(s).
For landscape, add android:screenOrientation="landscape" to the <activity> tag in AndroidManifest.xml.

## iOS (needs a Mac with Xcode)
    npm install
    npx cap add ios
    npx cap sync ios
    npx cap open ios
In Xcode choose your Apple ID team, set landscape in Deviceorientation, plug in your iPhone and press Run.
A free Apple ID installs for 7 days; the App Store needs a paid Apple Developer account.

## No store needed: install from the browser (PWA)
Host the www folder on any HTTPS site (GitHub Pages, Netlify). On Android open it in Chrome > menu > Install app. On iPhone open in Safari > Share > Add to Home Screen.

## Before publishing
Change appId in capacitor.config.json to your own, for example com.yourname.archerhunter.
Optional icons: npm i -D @capacitor/assets, then npx capacitor-assets generate (uses assets/icon-only.png).
