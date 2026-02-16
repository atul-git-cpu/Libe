# UAT Credentials (Most Important for Demo)

Use this for: **“How do we test the app?”** and **“UAT / demo credentials?”**  
Keep this file updated and **do not commit real passwords** to the repo; use placeholders and keep real credentials in a local copy or password manager.

---

## ⚠️ Important

- **Never commit real passwords or OTP secrets** to git.
- Store real UAT credentials in a **local file** (e.g. `docs/interview-prep/uat-credentials.local.md` in `.gitignore`) or in a **password manager**.
- This doc uses **placeholders**; replace with actual values when you run UAT or give a demo.

---

## 1. API / backend

| Item | Value | Notes |
|------|--------|--------|
| **Base URL (production)** | `https://api.lybi.in/` | Used when `EXPO_PUBLIC_API_URL` is not set |
| **Base URL (local / UAT)** | Set in `.env`: `EXPO_PUBLIC_API_URL=http://<YOUR_IP>:8000/api/` | Example in `.env.example`: `http://192.168.1.66:8000/api/` |
| **API version** | `v1` | All requests: `{baseURL}v1{endpoint}` |

**How to point app at UAT**

- Create a `.env` file (from `.env.example`) and set:
  - `EXPO_PUBLIC_API_URL=<UAT_BASE_URL>`
- Rebuild or restart the app so env is picked up.

---

## 2. Test users (placeholders – replace with real UAT accounts)

Get real test accounts from your backend team or create them via the app’s signup flow, then fill this table in your **local** copy.

| Role | Email / Phone | Password | Purpose |
|------|----------------|----------|--------|
| **Student** | `student.uat@example.com` or phone | `********` | Book seats, view bookings, study plan |
| **Business / Library owner** | `business.uat@example.com` or phone | `********` | Dashboard, bookings, library management |
| **Admin** (if applicable) | `admin.uat@example.com` | `********` | Verification, analytics (if implemented) |

**From repo (reference only, not for production)**

- `.env.example` mentions:
  - `EXPO_PUBLIC_PHONE_NUMBER=9102999251`
  - `EXPO_PUBLIC_EMAIL=lybi.india@gmail.com`  
  These are **example/reference** values; use proper UAT accounts for testing.

---

## 3. Running the app for UAT / demo

1. **Install and start**
   ```bash
   yarn install
   npx expo start
   ```
2. **Run on device/emulator**
   - Use a **development build** (Expo Go has limitations with Firebase/native modules).  
   - Or: `npx expo run:android` / `npx expo run:ios` for a dev build.
3. **Environment**
   - For UAT, ensure `.env` has `EXPO_PUBLIC_API_URL` pointing to the UAT backend.
   - Restart the app after changing `.env`.

---

## 4. Builds for testers (no dev environment)

| Platform | Command / channel | Notes |
|----------|-------------------|--------|
| **Android APK** | `eas build --platform android --profile apk` | Share APK for UAT |
| **Android (local)** | `eas build --platform android --profile apk --local` | Build on your machine |
| **iOS (TestFlight)** | `eas submit --platform ios` (after build) | Submit last build to TestFlight |
| **OTA update** | `eas update --branch production` | Push JS/assets without new store build |

Build profiles (e.g. `production`, `preview`) are in `eas.json`.

---

## 5. Firebase (for UAT)

| Item | Value / action |
|------|----------------|
| **Project** | `lybi-a7f3a` (from FIREBASE_SETUP_VERIFICATION.md) |
| **Android config** | `google-services.json` in project root |
| **iOS config** | `GoogleService-Info.plist` in project root (download from Firebase Console if missing) |
| **Remote Config (mandatory update)** | Set `minimumAppVersion`, `appStoreUrl`, `playStoreUrl`, `enableMandatoryUpdate` in Firebase Console |

Firebase is used for Auth (and optionally Remote Config); UAT test users can be created via the app or Firebase Console.

---

## 6. Quick UAT checklist (for interviewer demo)

- [ ] App builds and launches (dev build or APK).
- [ ] Backend is reachable (correct `EXPO_PUBLIC_API_URL` for UAT).
- [ ] **Student**: Sign in → Browse/search libraries → View library → (If booking is ready) Book seat → See in “Bookings”.
- [ ] **Business**: Sign in → Dashboard → Bookings list → Library profile/settings.
- [ ] Theme toggle (light/dark) works and persists.
- [ ] Logout works; login again with same or other role.

---

## 7. Where to keep real credentials

1. **Option A**: Add `docs/interview-prep/uat-credentials.local.md` with real emails/passwords and add it to `.gitignore`.
2. **Option B**: Use a password manager and keep only “See password manager: LYBI UAT” in this file.
3. **Option C**: Get a short-lived UAT link and credentials from your backend team right before the interview.

**Summary**: This file is the **single place** to look for “how to run UAT and what to tell the interviewer.” Keep real credentials out of the repo and in a local or secure store.
