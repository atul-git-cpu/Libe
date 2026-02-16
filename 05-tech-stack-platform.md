# Tech Stack and Platform Used

Use this to answer: **“What’s your tech stack?”**, **“Why React Native / Expo?”**, and **“What platforms does it run on?”**

---

## One-slide summary

| Layer | Technology | Purpose |
|--------|------------|---------|
| **Framework** | React Native + Expo (SDK 51+) | Cross-platform mobile (iOS & Android) |
| **Language** | TypeScript | Type safety, maintainability |
| **Navigation** | Expo Router | File-based routing, deep linking |
| **State** | Redux Toolkit + Redux Saga + Redux Persist | Global state, side effects, persistence |
| **Storage** | MMKV | Fast local key-value (replaces AsyncStorage for persist) |
| **Auth** | Firebase (JS SDK) + backend JWT | Email/OTP/Google; tokens from your API |
| **Backend API** | REST (v1), base URL from env | `https://api.lybi.in/` (prod) or UAT URL |
| **Styling / UI** | Custom theme (StyleSheet), React Native Reanimated, Lucide icons | Theming, animations, icons |
| **Updates** | EAS Update (OTA) + Firebase Remote Config | JS OTA; mandatory app version when needed |
| **Build & deploy** | EAS Build, EAS Submit | Binaries for Play Store / App Store / TestFlight |
| **Push** | Firebase Cloud Messaging (FCM) | Notifications (React Native Firebase) |

---

## Platform support

| Platform | Status | Notes |
|----------|--------|--------|
| **Android** | Supported | Package: `com.aviaryan.lybi`; `google-services.json` for Firebase |
| **iOS** | Supported | Bundle ID: `com.aviaryan.lybi`; needs `GoogleService-Info.plist` |
| **Web** | Configured (Expo web) | Metro, static output; not primary target |
| **Expo Go** | Limited | Firebase/native modules require a **development build** |

---

## Why these choices (for interview)

**React Native + Expo**

- Single codebase for iOS and Android; faster than maintaining two native apps.
- Expo: quick start, OTA updates (EAS Update), managed workflow; we use dev builds for native modules (Firebase, etc.).

**Expo Router**

- File-based routing (like Next.js); clear mapping from URLs/screens to files under `app/`.
- Built-in layouts and tabs; easy to show “student tabs vs business tabs” structure.

**Redux Toolkit + Redux Saga + Redux Persist**

- Predictable global state for auth, theme, dashboard, library, bookings.
- Saga for async flows (e.g. login → profile fetch, theme load from storage).
- Persist + MMKV so theme and auth survive restarts without slow AsyncStorage.

**MMKV**

- Much faster than AsyncStorage for read/write; better for frequent access (e.g. theme, tokens).

**Firebase**

- Auth (email/OTP/Google) and optional Remote Config for mandatory app version and feature flags.
- React Native Firebase for FCM and Remote Config in dev builds.

**TypeScript**

- Fewer runtime bugs, better refactors, and clearer contracts for API and store.

---

## Key config files

| File | Purpose |
|------|--------|
| `app.config.ts` | App name, slug, version, bundle IDs, plugins (Firebase, updates, splash, notifications) |
| `eas.json` | EAS Build/Update profiles (e.g. production, preview) |
| `package.json` | Dependencies and scripts |
| `.env` / `.env.example` | `EXPO_PUBLIC_API_URL`, optional Google/Firebase vars |
| `metro.config.js` | Metro bundler config |
| `tsconfig.json` | TypeScript and path aliases (e.g. `@/`) |

---

## Project structure (high level)

```
├── app/                    # Expo Router screens and layouts
│   ├── (student-tabs)/     # Student tab navigator and screens
│   ├── (business-tabs)/    # Business tab navigator and screens
│   ├── (library)/         # Library [libraryUserName] routes
│   ├── auth/               # Welcome, signin, signup, OTP, role selection
│   └── _layout.tsx         # Root layout (Redux, persistence, theme)
├── components/             # Reusable UI and theme
│   ├── theme/              # Colors, typography, spacing, useTheme
│   └── app/                # Modals, loaders, shared components
├── store/                  # Redux slices, sagas, persist config
├── helpers/                # API client (Request.ts), API modules, Firebase, utils
├── types/                  # TypeScript types
├── constants/              # e.g. app version
├── utils/                  # Updates, version check
└── assets/                 # Images, fonts
```

---

## Related docs

- [README.md](../../README.md) – Features, stack, structure, commands  
- [LYBI_MOBILE_APP_PLAN.md](../../LYBI_MOBILE_APP_PLAN.md) – Phases, architecture, roadmap  
- [THEME_SETUP_GUIDE.md](../../THEME_SETUP_GUIDE.md) – Theme and Redux  
- [FIREBASE_SETUP_VERIFICATION.md](../../FIREBASE_SETUP_VERIFICATION.md) – Firebase setup  
- [EXPO_UPDATES_GUIDE.md](../../EXPO_UPDATES_GUIDE.md) – OTA and versioning  

Use this doc as your go-to for “tech stack and platform” in interviews.
