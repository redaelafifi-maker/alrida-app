# AlReda Store (الرضا ستور)

Arabic (RTL) point-of-sale and e-payment shop app. It runs as a single web page (`www/index.html`) and is packaged as an Android app with Capacitor.

## What it does
- Cashier, products and stock, customers and debts, shifts and wallet operations
- Admin and employee accounts
- Optional AI assistant (Gemini) and optional Firebase sync, both configured from the app settings

## Project layout
- `www/index.html`: the whole app (HTML, CSS and JavaScript)
- `android/`: Capacitor Android project
- `.github/workflows/build.yml`: builds a debug APK on every push to `main`

## Build the APK
Push to `main`. The "Build Android APK" workflow uploads `app-debug.apk` as an artifact.

## Security notes
- API keys (Gemini, Firebase) are typed in by the user in the app and are never stored in this repository. Do not commit keys.
- The AI assistant can run admin actions (delete, clear, factory reset). Review before using it on real shop data.
- Passwords are stored in plain text inside the app data. Hash them before real use.
