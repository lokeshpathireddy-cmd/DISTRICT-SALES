[README.md](https://github.com/user-attachments/files/29140720/README.md)
# SV & Sales — Android App

A phone app for your site-visit / lead / booking pipeline: view the dashboard and
charts, add entries on the go, import your Excel files, and export/share the data.
Built with [Capacitor](https://capacitorjs.com), so it compiles to a real Android
`.apk` you install on your phone.

---

## Try it instantly (before building)
Open `www/index.html` in a phone browser (or your PC browser, narrow window) to use
the full app right away. Building the APK below just wraps this into an installable app.

---

## Build the APK

### One-time setup on your computer
1. Install **[Node.js](https://nodejs.org)** (LTS).
2. Install **[Android Studio](https://developer.android.com/studio)** (it brings the
   Android SDK and a build toolchain).

### Build steps
Open a terminal **in this folder** and run:

```bash
npm install            # gets Capacitor
npx cap add android    # creates the native android/ project
npx cap sync           # copies the app + plugins into it
npx cap open android   # opens the project in Android Studio
```

In Android Studio:
- Let it finish "Gradle sync" (first time takes a few minutes).
- Menu **Build → Build Bundle(s)/APK(s) → Build APK(s)**.
- When done, click **locate** — that's your `app-debug.apk`.
- Copy it to your phone and tap to install (allow "install from unknown sources").

> For a Play-Store-ready signed release, use **Build → Generate Signed Bundle/APK**
> and create a keystore (Android Studio walks you through it).

### App icon
To apply the included icon everywhere, run:
```bash
npm i -D @capacitor/assets
npx capacitor-assets generate --android   # uses resources/icon.png
npx cap sync
```

---

## What the app does
- **Dashboard** — KPI cards, conversion funnel, and 5 charts (site visits by month,
  leads by source, lead status, visits by referrer, bookings by status).
- **Add** — touch-friendly forms to log a site visit, lead, or booking instantly.
- **Visits / Leads / Bookings** — searchable, filterable card lists.
- **Import (⬆)** — pick `.xlsx` files from the phone; it auto-detects and cleans them
  (same engine verified against your real files: 633 leads, 284 visits, 24 bookings).
- **Export (⬇)** — writes a clean `.xlsx` and opens Android's share sheet
  (WhatsApp, Drive, email, etc.).

## Offline note
The charting/Excel libraries load from the internet on first launch, then cache.
For 100% offline use, drop `xlsx.full.min.js` and `chart.umd.min.js` into
`www/vendor/` before `npx cap sync` — the app prefers local copies automatically.

Data is stored on the phone (app storage). Use **Export** to back up or share.
