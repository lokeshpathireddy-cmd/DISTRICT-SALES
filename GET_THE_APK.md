# How to get your APK (no Android Studio needed)

You have two ways to end up with an installable `app-debug.apk`. **Option A is the
easiest — it builds the APK for you in the cloud, free, and you just download it.**

---

## Option A — Free cloud build with GitHub (recommended)

You don't install anything. GitHub builds the APK for you.

1. Make a free account at **https://github.com** (if you don't have one).
2. Click **New repository** → name it `sv-sales` → **Create**.
3. On the new repo page click **“uploading an existing file.”**
4. Drag in **all the files from this folder** (including the hidden `.github` folder —
   easiest is to drag the whole unzipped folder's contents). Click **Commit changes**.
5. Go to the **Actions** tab. A job called **“Build Android APK”** starts on its own
   (takes ~5 minutes). Wait for the green check.
6. Click that finished run → scroll to **Artifacts** → download **SV-Sales-app-apk**.
7. Unzip it → you get **`app-debug.apk`**. Copy it to your phone and tap to install
   (allow “install from unknown sources” when prompted).

That's it — a real APK, built in the cloud.

> Tip: any time you change the app, upload the new files and GitHub rebuilds the APK
> automatically.

---

## Option B — Build on your own PC

Install **Node.js** and **Android Studio**, then in this folder run:

```bash
npm install
npx cap add android
npx cap sync
cd android
./gradlew assembleDebug        # Windows: gradlew.bat assembleDebug
```

The APK appears at `android/app/build/outputs/apk/debug/app-debug.apk`.

---

## Don't want to build at all?
Open `www/index.html` in your phone's Chrome, then menu **⋮ → Add to Home screen**.
You get an app icon that opens full-screen — same app, zero build. (It just isn't a
distributable `.apk` file.)

---

### Notes
- The cloud build produces a **debug-signed** APK — perfect for installing on your own
  phones. For the Google Play Store you'd generate a **release** signed build
  (Android Studio: Build → Generate Signed Bundle/APK).
- First launch needs internet (to cache the chart/Excel libraries). For fully offline,
  put `xlsx.full.min.js` and `chart.umd.min.js` in `www/vendor/` before building.
