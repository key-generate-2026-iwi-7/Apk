AID PRO - full project (English only)

STEP 1 - Firebase
 1. Create a Firebase project. Add "Realtime Database".
 2. Choose a long random SECRET PATH (letters and numbers only), for example k7Xq2mP9aZ4vB8nT.
 3. Realtime Database > Rules: paste database.rules.json and replace
    CHANGE_THIS_SECRET_PATH with your secret path. Publish.
    (No login is used. Only the secret path is open.)

STEP 2 - Admin panel (admin/index.html)
 1. Put your Firebase web config (apiKey, databaseURL ...) at the top of the script.
 2. Set ROOT = your secret path.
 3. Host it as your own website. It opens directly, no login.

STEP 3 - Android app
 1. Open app/src/main/cpp/config.h and set FB_URL = database URL + "/" + secret path.
 2. Open the project in Android Studio / Build Studio (needs NDK + CMake) and build.

ADMIN PANEL: bottom icon bar - EXPIRY / LOGIN (login dialog, welcome toast, keys) / NOTICE (+ neon color) / MAINT (maintenance, update)

KEY MODES (Admin panel > LOGIN > KEYS / USERS)
 - One user, one key : Max devices = 1
 - One key, many users: Max devices = number of users/phones
 - Block / unblock, expiry date, reset devices, delete: all online.

WARNING: the secret path is inside the APK and inside the admin page.
Anyone who gets it can read and change everything. Keep it secret.
DATE NOTE: expiry dates use the server clock (UTC day), not the phone clock.

NEW FEATURES
 - Images: ADMIN > NOTICE > DIALOG IMAGE (https link) shows a logo/banner on login, notice and blocked dialogs.
 - Home screen after login: ADMIN > LOGIN > HOME SCREEN / HOME LINK BUTTON (title, message, image, link, days-left card).
 - Days left: key expiry shown on the home screen (red at 3 days or less, yellow at 7 or less).
 - Admin users view: ALL KEYS / USERS shows days left, last login time and totals (active, blocked, expired, logged in last 24h).
 - Use https image links only (Android blocks plain http). Keep images under 1 MB.
