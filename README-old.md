# কৃষিবন্ধু (KrishiBondhu) — Android Farmer–Buyer Marketplace

A Kotlin + Jetpack Compose Android source project for a farmer-to-buyer marketplace, with Firebase authentication/data, multilingual UI, crop-photo listings and an optional AI Crop Doctor.

## Role-specific dashboards (v1.2.0)

After sign-in, the app loads the role saved in the user's Firestore profile and shows a role-specific home screen and bottom navigation:

- **Farmer:** Farmer dashboard, add crop, my listings, buyer requests, and AI Crop Doctor.
- **Buyer:** Buyer dashboard, browse farmer crop listings, post a buying requirement, my requests, and AI Crop Doctor.
- Both roles retain profile, language, password, and sign-out controls.
- Buyer requirements and farmer offers use the same listing data model with a `role` field; matching checks crop, quantity, unit, and price.

The dashboard counters and preview cards are live summaries of the Firestore listings currently loaded by the app. They are not production analytics or order/payment records.

## What is included in this update

### App language

- First launch asks the user to choose English or one of the **22 Scheduled Indian Languages**.
- The language choice is saved on the device and can be changed later from Settings without signing out.
- English mode shows English only. Other language modes display the translated phrase followed by the English reference in brackets, for example `ফসলের বাজার (Marketplace)`.
- Bengali and Hindi have bundled core translations. The included Sarvam translation proxy can translate the full app label/crop-name dictionary into the selected supported language and the app caches the result locally.
- Farmer-entered crop descriptions and other free-text details stay exactly as entered. The app does not silently overwrite user content with machine translation.

### Sign-in and profile

- New account / existing account switch, with Farmer or Buyer role.
- Email + app-password sign-up/login for generic email addresses, including Gmail, Outlook and Zoho addresses.
- Google sign-in via Firebase Google provider.
- Mobile OTP using Firebase Phone Authentication.
- New-user profile fields: full name, phone, email (for email/phone registration), village, district and state. Google sign-up gets the email/name from Google and asks for the other profile fields.
- For Google sign-up, a KrishiBondhu app password can also be set and linked to the same Google account for later email/password login.
- For mobile sign-up, the user verifies the phone number and links an email + app password for future sign-in.

**Authentication clarification:** Firebase Phone Authentication sends a mobile OTP. Firebase's built-in email verification sends a verification link, not an email OTP. Outlook/Zoho email addresses can use the generic Firebase email/password flow, but the password is the KrishiBondhu app password, not the user's mailbox password. Dedicated Microsoft/Outlook OAuth, Zoho OAuth, and email OTP through SMTP are not implemented in this source update.

### Farmer–buyer marketplace

- Farmers can create crop/product listings with multiple camera/gallery photos, crop/product, variety, quantity, unit, price, quality/grade, harvest date, village, district, state, contact and description.
- Farmers can add more pictures, remove previously uploaded pictures, edit listing details, delete a listing, and switch status between Available and Sold.
- Buyers can browse all available listings, search by crop/variety/location, scroll through all listing photos, read the full listing details, and contact the poster through the phone dialler or WhatsApp.
- Buyer accounts can also post buying requirements with crop, quantity and price details.
- Basic compatibility fallback reads older listing documents that used `vegetable`, `name`, `location`, `phone` and `photoUrl` fields.

### AI Crop Doctor

- A signed-in user can take or choose a photo of a crop, plant, fruit, leaf or soil and request a preliminary visual assessment.
- The AI server is configured to explain visible signs, list possible issues with confidence levels, suggest safe first observations/actions, and recommend a local KVK/agronomist when appropriate.
- A photo cannot reliably establish soil pH or nutrient levels; the assistant is instructed to recommend a soil test.
- The assistant is explicitly instructed not to provide pesticide brands, chemical mixtures, concentrations, doses or fixed spray schedules. An image result is not a confirmed diagnosis.
- The Gemini key and Firebase Admin service-account file remain on the server; neither belongs in the Android app or source ZIP.

## Project layout

```text
KrishiBondhu/
├── app/                         # Kotlin / Jetpack Compose Android app
├── firestore.rules              # Firestore rules
├── storage.rules                # Firebase Storage rules
├── translation-server/          # Sarvam UI translation proxy
└── ai-server/                   # Firebase-authenticated Gemini image API
```

## Required setup

You need Android Studio, JDK 17, Android SDK 35, Gradle 8.7, Node.js 20+ for the backend services, and your own Firebase/Sarvam/Gemini credentials. A deployed HTTPS base URL is required for each backend service.

### 1. Firebase project

1. Create a Firebase project at <https://console.firebase.google.com/>.
2. Add an Android app with package name `in.krishibondhu.app`.
3. Download `google-services.json` and place it at `app/google-services.json`.
4. In Firebase Authentication, enable **Email/Password**, **Phone**, and **Google** providers.
5. Add the app's SHA-1 and SHA-256 fingerprints in Firebase. Download the updated `google-services.json` after enabling Google sign-in.
6. Create a Cloud Firestore database.
7. Enable Firebase Storage.
8. Publish the included `firestore.rules` and `storage.rules` in the Firebase consoles.

`google-services.json` is intentionally not included: it is unique to your Firebase project.

### 2. Build the Android app

Open the project folder in Android Studio, install the requested SDK 35 platform if prompted, and sync Gradle. Then select **Build → Build Bundle(s) / APK(s) → Build APK(s)**.

Or use a local Gradle 8.7 installation and Android SDK from PowerShell:

```powershell
gradle assembleDebug
```

If Gradle is installed at `C:\Gradle\gradle-8.7\bin\gradle.bat`, run:

```powershell
& "C:\Gradle\gradle-8.7\bin\gradle.bat" assembleDebug
```

Expected APK path after a successful local build:

```text
app/build/outputs/apk/debug/app-debug.apk
```

If Android Studio reports a missing Firebase configuration file, complete section 1 first.

### 3. Enable full UI translation for all scheduled languages

The proxy in `translation-server/` keeps the Sarvam API key out of the APK.

1. Get a Sarvam API key from Sarvam AI.
2. In `translation-server/`, copy `.env.example` to `.env` and set `SARVAM_API_KEY`.
3. Run:

   ```bash
   npm install
   npm start
   ```

   Or deploy `translation-server/` to a Node.js 20+ HTTPS host.
4. Check `https://YOUR-HOST/health`.
5. Add the deployed base URL to the project's root `gradle.properties`:

   ```properties
   TRANSLATION_API_BASE_URL=https://your-translation-server.example.com
   ```

6. Sync Gradle and rebuild the Android app. The first time a language is selected, the app requests the UI translation dictionary and caches it on the device.

Without a deployed translation endpoint, the app still offers all 22 languages, but only bundled Bengali/Hindi and the smaller bundled language packs are translated; untranslated labels fall back to English. Have native speakers review agricultural vocabulary before public use. Translation-provider usage may incur charges.

### 4. Enable AI Crop Doctor

The API key and Firebase Admin credential belong only on the AI server.

1. In Google AI Studio, create a Gemini API key.
2. In Firebase Console → Project Settings → Service Accounts, generate a Firebase Admin SDK service-account JSON file for the same Firebase project. Store it securely outside the project folder/repository.
3. In `ai-server/`, copy `.env.example` to `.env` and set:

   ```dotenv
   GEMINI_API_KEY=your-gemini-api-key
   GEMINI_MODEL=gemini-3.8-flash
   GOOGLE_APPLICATION_CREDENTIALS=/absolute/server/path/firebase-admin-service-account.json
   PORT=8090
   ```

4. Run:

   ```bash
   npm install
   npm start
   ```

   Or deploy `ai-server/` to a Node.js 20+ HTTPS host with those environment variables configured. Do not upload the service-account JSON to the code repository or add the Gemini key to Android.
5. Check `https://YOUR-AI-HOST/health`.
6. Add the deployed AI server URL to the root `gradle.properties`:

   ```properties
   AI_API_BASE_URL=https://your-ai-server.example.com
   ```

7. Sync Gradle and rebuild the Android app. AI requests require a signed-in Firebase user; the app sends a Firebase ID token, which the AI server verifies before calling Gemini.

The server processes each image in memory and does not save it to disk. Configure server logs and hosting to avoid recording request bodies or secrets.

## Firebase data and privacy notes

- User profile documents under `users/{uid}` are readable/writable only by that user under the included Firestore rules.
- Signed-in users can read marketplace listing documents. Only the owner can create, update or delete a listing.
- Listing documents include the seller's phone number so buyers can contact the seller. Therefore the phone number is visible to signed-in marketplace users who can read that listing. Add explicit consent and privacy controls before production.
- Storage rules allow signed-in reads and owner-only photo uploads/deletes under `listing_photos/{uid}/...`.
- The included rules are a starting point, not a complete production security review. Test them in Firebase Rules Playground and add validation, listing moderation and anti-abuse controls before launch.

## Current limitations / remaining production work

- This ZIP contains Android source and backend source, not a prebuilt or device-tested APK. The Firebase configuration file is not included.
- The translation proxy is required for full interface coverage in every language; machine translation should be reviewed by native speakers.
- Mobile OTP and Google sign-in require correct Firebase provider setup, app fingerprints and real-device testing. Phone OTP delivery may be restricted by the Firebase project configuration.
- Firebase email verification is a link, not an email OTP. SMTP email OTP, Microsoft/Outlook OAuth and Zoho OAuth require separate trusted server-side integrations.
- There is no in-app chat, payment gateway, admin console, moderation/report flow, listing expiry, push notification, favourites or offer/accept workflow in this MVP.
- Test camera/gallery flows, network errors, phone formats, OTP delivery, Google sign-in, image uploads, Firestore/Storage rules and all supported language packs on real devices before production release.

### Password setup, change and recovery

- **Forgot password:** On the Existing User / Email login screen, enter the registered email and tap **Forgot password?**. Firebase sends a password-reset email. The user opens the link and chooses a new KrishiBondhu password, then logs in with that password. This is a reset link, not an email OTP. See the official [Firebase Android password authentication guide](https://firebase.google.com/docs/auth/android/password-auth) and [manage users guide](https://firebase.google.com/docs/auth/android/manage-users).
- **Change password:** In Settings → Password & sign-in, an email/password user enters their current password and a new password. Firebase requires recent authentication for password changes.
- **Phone OTP user:** After signing in through phone OTP, Settings lets the user add an email and create an app password. The email/password credential is linked to the same Firebase account, so the user can later log in by either phone OTP or email/password. If the session is no longer recent, sign in again with OTP and retry.
- **Google user:** Settings can link an email/password credential to the Google-authenticated account. The app password is separate from the Google account password.
- Passwords are managed by Firebase Authentication and are never written to Firestore. Users must never enter their mailbox password into KrishiBondhu.

For a detailed click-by-click Firebase Console setup, see `FIREBASE_SETUP.txt`.
