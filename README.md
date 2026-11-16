# Money Diary ✿

Monthly budget (salary, spending, what remains), pay estimate with daily
hours, and savings — pink & blue, light and dark mode, works offline.

## Build the APK on GitHub
1. Upload these files to the root of your repository:
   `package.json`, `capacitor.config.json`, `www/`, `assets/`, `README.md`.
2. Create `.github/workflows/build.yml` (Add file → Create new file) and
   paste the build.yml content.
3. Open the **Actions** tab and wait for the green check (3–6 min).
4. Open the run → **Artifacts** → download **MoneyDiary-apk**, unzip,
   install `app-debug.apk` on your phone.

To update the app later, replace only `www/index.html` — the build runs
again automatically.

Your data is stored on the phone inside the app. Uninstalling the app
deletes it.
