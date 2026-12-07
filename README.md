# حرف دوست (Harf Dost) — Noorani Qaida Android App

© 2026 Arif. All rights reserved.

An Android app that teaches children the Noorani Qaida letters, with games and rewards. It works **without internet** after installation. The Arabic fonts are built in, and pronunciation uses the phone's own Arabic voice.

---

## Way 1: Get the APK free online (GitHub). No software to install

1. Make a free account at **github.com**.
2. Tap **+** then **New repository**. Name it `noorani-qaida`, choose **Public**, then **Create repository**.
3. Click **"uploading an existing file"**. Unzip this zip file, then drag in **all** the files and folders from inside it.
   *On Windows or Mac, the `.github` folder may be hidden. If it doesn't upload, do step 5.*
4. Press **Commit changes**.
5. *(Only if `.github` didn't upload.)* Open the **Actions** tab, then **set up a workflow yourself**. Paste in all the text from the file `.github/workflows/build-apk.yml`, then press **Commit**.
6. Open the **Actions** tab and wait 5–8 minutes until a green ✔ appears.
7. Open **Releases** on the right side of the repository page and download **Noorani-Qaida.apk**. You can do this straight from your phone.

## Way 2: Build it on your computer (Android Studio)

1. Install **Node.js** (nodejs.org) and **Android Studio** (developer.android.com/studio).
2. Open a terminal in this folder and run:
   ```
   npm install
   npx cap sync android
   npx cap open android
   ```
3. In Android Studio, choose **Build → Build App Bundle(s) / APK(s) → Build APK(s)**.
4. The APK will be at: `android/app/build/outputs/apk/debug/app-debug.apk`

## Install it on the phone

1. Copy the APK to the phone (WhatsApp, USB or Google Drive), then tap it.
2. If the phone says "Install unknown apps", tap **Settings → Allow from this source**, then **Install**.
3. If there's no sound: open the phone's **Settings → Text-to-speech** (or **Google Speech Services**) and download **Arabic**. The red button inside the app also opens this.

## Changing the app

The whole app is in the single file `www/index.html` (letters, words, games). After changing it, run `npx cap sync android` and build again, or just upload the new file to GitHub and a new APK will be made.

---
App ID: `com.family.noraniqaida`. This is a debug build, suitable for installing on your family's phones. Publishing on the Play Store needs a signed release build.
