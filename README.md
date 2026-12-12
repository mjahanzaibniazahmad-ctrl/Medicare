# MediCare — Medicine Reminder

MediCare is a Java and XML Android app for organizing medicine schedules that each user enters for themselves. It provides local accounts, user-scoped schedules, and device notifications. It does not recommend medicines or doses and does not replace a clinician's instructions.

## Features

- Splash, login, registration, local password reset, dashboard, add/edit medicine, medicine list, details, profile, settings, About, and reminder history.
- Salted PBKDF2 password hashes for local demonstration accounts; legacy plain-text password preferences are migrated and removed when the app is opened.
- Separate account profile preferences and SQLite medicine/history rows by signed-in email.
- Photo Picker profile images with per-account URI persistence.
- SQLite add, read, update, delete, duplicate checks, and non-destructive schema upgrades.
- Account-scoped Doctors, Appointments, and Medical Reports modules with add, view, edit, and delete actions. Appointment records require a date and time; reports currently store titles and notes, not files.
- Daily and weekly local reminders; one-time schedules; Android notification channels; Android 13+ notification permission; optional exact-alarm access on Android 12+; reboot and exact-alarm-access rescheduling.
- Account-specific notification alarms. A reminder is ignored if its owner is no longer signed in or its medicine record was removed.
- Reminder History records notifications posted by the app.
- Bottom navigation, dashboard navigation drawer, toolbar options, medicine context and popup menus, ListView, custom BaseAdapter, ArrayAdapter, and frequency Spinner.
- Light and dark themes, phone/landscape/tablet splash layouts, and responsive scrollable forms.
- Local privacy information and a health disclaimer.

## Technologies

- Java 11, Android SDK, AndroidX AppCompat and Activity Result APIs, Material Components, ConstraintLayout, and DrawerLayout.
- SQLiteOpenHelper for medicine schedules and reminder history.
- SharedPreferences for per-device accounts, sessions, profile images, and per-account settings.
- AlarmManager, BroadcastReceiver, and NotificationManager for local reminders.

## Project structure

- `app/src/main/java/com/example/medicare`: Activities and receivers.
- `database/DatabaseHelper.java`: SQLite schema, migrations, and account-scoped queries.
- `adapters/MedicineAdapter.java` and `adapters/PersonalRecordAdapter.java`: ListView BaseAdapters for medicines and personal records.
- `models/PersonalRecord.java`: account-scoped doctor, appointment, and report metadata.
- `utils/SessionManager.java`: Local account hashes, sessions, and account-scoped preferences.
- `utils/ReminderHelper.java`: Alarm and notification scheduling.
- `app/src/main/res/layout`: XML screens and list rows.
- `app/src/main/res/menu`: Bottom navigation, toolbar, and drawer menus.

## Run

1. Open the existing project in Android Studio and sync Gradle.
2. Select an API 23+ emulator or device and run the `:app` configuration.
3. Register a local account, sign in, then enter a medicine name, date, time, frequency, and optional notes.
4. Allow notification permission when prompted. On Android 12+, use Settings → Precise reminder access if you want to request exact alarm access. Android can still delay reminders because of battery and system restrictions.

## Local database

The app stores records in its private `medicare.db` SQLite database:

- `medicines` contains the medicine fields plus `owner_email`.
- `reminder_history` stores the medicine name and time when an app notification was posted.
- `personal_records` stores doctor contacts, appointment details, and report notes with `owner_email` and a module type.

Queries and writes include the signed-in email so one local account cannot read or edit another account's medicine rows. Account password hashes, profile names, photo URIs, and preferences are kept in app-private SharedPreferences. Data is not encrypted at rest by this app. Android app sandboxing and disabled app backup reduce exposure, but this local demo is not a substitute for a reviewed production identity and storage design.

## Firebase cloud database status

Firebase is **not connected in this checkout**. There is no Firebase Android app configuration, Firebase Gradle plugin, Authentication, Firestore SDK, or Firestore security rules. The requested project ID `medicare-reminder-2026` and region `asia-south1` were selected for setup, but this environment has no Node.js/npm/npx or Firebase CLI, so a Firebase project and `google-services.json` could not be created. No credentials or project configuration were invented.

Before cloud sync can be enabled, provision a Firebase project and Standard Firestore database, add Firebase Authentication, use per-user documents (for example `users/{uid}/medicines/{medicineId}`), and deploy rules that require `request.auth.uid == uid`. Keep local-only operation until the real project configuration and rules are in place. Free-tier quotas and availability can change; review the current Firebase plan before launch.

## Checks run

- `:app:assembleDebug` — passed.
- `:app:lintDebug` — passed with warnings from hardcoded strings, legacy layouts/dependencies, and design suggestions.
- `:app:testDebugUnitTest` — 1 passed, 0 failed. The existing unit-test suite is only a small smoke test and does not cover account flows, SQLite migrations, or alarm delivery.
- The app was deployed to the selected Android device. The Dashboard grid and Doctors module empty state opened; no record was saved during this UI check. Full add/edit/delete flows and reminder delivery were not tested end-to-end.

## Screenshots

Add emulator screenshots here after testing on an attached Android emulator.

## Limitations and health disclaimer

- Accounts and medicine schedules are stored on this device only. There is no cloud sync or email-verified account recovery yet.
- Passwords are hashed, but local medicine/profile data is not encrypted at rest.
- Daily and weekly medicine schedules recur until the user edits or deletes them. “Once” and “As entered” schedule one notification.
- Doctor, appointment, and report records are local text records. Appointment entries are not currently connected to notification alarms, and Medical Reports does not attach or preview files.
- Reminder delivery depends on Android notification permission, exact-alarm access, battery policy, and device state. Exact delivery is not guaranteed; after a reboot the app reschedules alarms once Android sends the boot event.
- The app has not been run through end-to-end tests on an emulator in this environment and is not yet ready to claim production or store-launch readiness.

MediCare only stores schedules users enter. It does not recommend medicines, dosages, or treatment and does not diagnose health conditions. Follow your doctor’s or pharmacist’s instructions.
