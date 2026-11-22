# Money Diary ✿

Monthly budget, pay estimate, business tracker and savings — pink & blue,
light and dark mode, works offline.

## Files
- `www/index.html` — the whole app
- `assets/` — app icon and splash screen
- `keystore/debug.keystore` — the app's signing key. Keep it in the repo:
  every APK is signed with it, so new versions install over the old one.
- `.github/workflows/build.yml` — the GitHub build (create it separately)

## Build the APK on GitHub
1. Upload `package.json`, `capacitor.config.json`, `www/`, `assets/`,
   `keystore/` and `README.md` to the root of the repository.
2. Create `.github/workflows/build.yml` and paste the build.yml content.
3. Open **Actions**, wait for the green check, download **MoneyDiary-apk**.

To update the app later, replace only `www/index.html`.

## Your data
Your data is stored on the phone. Before uninstalling, tap the shield
button at the top → **Copy my backup** and keep the text. After
installing, tap the shield → paste → **Restore this backup**.
