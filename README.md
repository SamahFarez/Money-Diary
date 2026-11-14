# Money Diary ✿

A cute pink & blue monthly budget organizer. Put your salary at the top,
add what goes out (food, shopping, wishlist, projects, savings, sadaqa,
bills, debts) and see what remains. The "My savings" tab adds up
everything you've saved across the months.

## Get the APK with GitHub (no computer setup needed)

1. Create a new repository on GitHub (it can be private).
2. Upload **everything in this folder** — including the hidden
   `.github` folder. (Easiest: on the repo page click
   *Add file → Upload files* and drag in the contents of the unzipped
   folder. If `.github` doesn't upload by drag-and-drop, create the file
   `.github/workflows/build-apk.yml` by hand with *Add file → Create new
   file* and paste its content.)
3. Go to the **Actions** tab. The "Build APK" job starts by itself
   (or click *Build APK → Run workflow*). It takes about 5 minutes.
4. When it's green ✓, open the run and download **MoneyDiary-apk**
   at the bottom. Unzip it → `MoneyDiary.apk`.
5. Send the APK to your phone and open it. Android will ask you to
   allow installing apps from this source — say yes.

Every time you change something in `www/index.html` and push, a new APK
is built.

## Notes

- Your data is saved on the phone, inside the app. Uninstalling the app
  deletes it.
- The APK is a "debug" build: perfect for your own phone, not for the
  Play Store.
- The app works offline (fonts are included).

## Project layout

- `www/index.html` — the whole app
- `www/fonts/` — Fredoka & Nunito fonts
- `assets/` — app icon and splash screen
- `capacitor.config.json` — app name and id
- `.github/workflows/build-apk.yml` — the GitHub build
