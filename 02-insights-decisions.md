# Insights → Decisions Mapping

Use this to answer: **“How did you go from insights to decisions?”** and **“What trade-offs did you make?”**

---

## Overview

This doc maps **insights** (from problem space, tech constraints, and product goals) to **concrete decisions** in the LYBI project. It shows structured thinking, not just feature lists.

---

## 1. User roles and access

| Insight | Decision | Where it shows up |
|--------|----------|--------------------|
| Students and library owners have different jobs-to-be-done. | Separate app experiences: **Student tabs** (discovery, book, study plan, settings) vs **Business tabs** (dashboard, bookings, library, settings). | `app/(student-tabs)/`, `app/(business-tabs)/`, role-based routing |
| One user might be both (e.g. student who owns a library). | Role chosen at login/signup; same app, different entry points and tabs based on role. | Auth flow, role selection, Redux auth state |
| Admins need oversight. | Admin capabilities planned (user/library verification, analytics); not yet implemented in app. | LYBI_MOBILE_APP_PLAN.md, LYBI_FRONTEND_PROJECT_PLAN.md |

**Interview line**: “We kept student and business flows separate in the UI and routing so each persona gets a focused experience, while reusing the same codebase and auth.”

---

## 2. Auth and security

| Insight | Decision | Where it shows up |
|--------|----------|--------------------|
| Users expect low-friction login (especially on mobile). | Support **email OTP** and **password** login; **Google Sign-in** for convenience. | `helpers/api/api-auth.ts`, `helpers/firebase-auth.ts`, auth screens |
| Token expiry causes bad UX (e.g. random logouts). | **Refresh token flow** with a **single refresh queue** so multiple 401s don’t trigger multiple refreshes or logout. | `helpers/Request.ts`, LOGOUT_ISSUE_FIX.md |
| Auth endpoints must not trigger refresh loops. | Skip token refresh for `/auth/refresh-token` and `/auth/logout`. | `helpers/Request.ts` |

**Interview line**: “We had a bug where concurrent 401s caused duplicate refresh calls and unexpected logouts. We fixed it with a shared refresh promise and only logging out on real auth failures (401/403 from refresh), not network errors.”

---

## 3. State and persistence

| Insight | Decision | Where it shows up |
|--------|----------|--------------------|
| Theme and auth state should survive app restarts. | **Redux Persist** with **MMKV** for fast, persistent storage. | `store/`, THEME_SETUP_GUIDE.md |
| Theme is a cross-cutting concern. | Theme in **Redux** (not just context) so it’s persisted and consistent. | `store/app/`, `components/theme/useTheme.ts` |
| AsyncStorage was slow for frequent reads. | Use **MMKV** as the persist backend for better performance. | README.md, LYBI_MOBILE_APP_PLAN.md |

**Interview line**: “We wanted theme and auth to persist and load quickly. We use Redux Persist with MMKV instead of AsyncStorage for better performance and kept theme in Redux so the whole app stays in sync.”

---

## 4. API and backend contract

| Insight | Decision | Where it shows up |
|--------|----------|--------------------|
| Backend is versioned (v1). | All requests go to **baseURL + v1 + endpoint**; single place for base URL and version. | `helpers/Request.ts` (`EXPO_PUBLIC_API_URL`, `VERSION = 'v1'`) |
| Different environments (local, UAT, prod). | Base URL from **env** (`EXPO_PUBLIC_API_URL`); default production: `https://api.lybi.in/`. | `.env.example`, `Request.ts` |
| Auth is token-based. | **Bearer token** in `Authorization` header; 401 triggers refresh then retry. | `helpers/Request.ts` |

**Interview line**: “We have a single request helper that handles base URL, version, and auth. On 401 we run a single refresh flow and retry; we don’t refresh on auth endpoints to avoid loops.”

---

## 5. Updates and versioning

| Insight | Decision | Where it shows up |
|--------|----------|--------------------|
| Users shouldn’t have to go to the store for every small fix. | **OTA updates** via **EAS Update** for JS/assets; **mandatory store update** only when necessary. | EXPO_UPDATES_GUIDE.md, `utils/updates.ts`, `utils/versionCheck.ts` |
| Forced upgrades need a single source of truth. | **Firebase Remote Config** for `minimumAppVersion`, store URLs, and `enableMandatoryUpdate`. | `helpers/firebase-remote-config.ts`, `components/app/MandatoryUpdateModal.tsx` |

**Interview line**: “We use EAS Update for OTA so we can ship fixes without a store release. For breaking changes we use Remote Config to enforce a minimum version and send users to the store.”

---

## 6. Design system and theme

| Insight | Decision | Where it shows up |
|--------|----------|--------------------|
| Consistency and dark mode matter for retention. | **Design tokens** (colors, spacing, typography) and **light/dark** themes in one system. | `components/theme/`, THEME_SETUP_GUIDE.md |
| Design should be maintainable. | Central **COLORS**, **SPACING**, **TYPOGRAPHY**; components use `useTheme()` for colors. | `components/theme/COLORS.ts`, `spacing.ts`, `typography.ts` |

**Interview line**: “We built a small design system with tokens and a Redux-backed theme so we could support dark mode and keep the UI consistent without hardcoding colors everywhere.”

---

## 7. Platform and delivery

| Insight | Decision | Where it shows up |
|--------|----------|--------------------|
| Need one codebase for iOS and Android and fast iteration. | **React Native** with **Expo** (SDK 51+); **Expo Router** for file-based routing. | README.md, app structure, app.config.ts |
| Native features (push, Firebase) required. | **Development builds** (not Expo Go); **EAS Build** for binaries; Firebase plugins in app.config. | FIREBASE_SETUP_VERIFICATION.md, eas.json |

**Interview line**: “We chose React Native and Expo for one codebase and quick iteration, and we use dev builds and EAS because we need native modules like Firebase and push notifications.”

---

## Summary table for quick recall

| Area | Main insight | Main decision |
|------|----------------|----------------|
| Roles | Different jobs for students vs owners | Separate tabs/flows; same app, role-based |
| Auth | Avoid random logouts and refresh storms | Single refresh queue; skip refresh on auth endpoints |
| State | Persist theme + auth; fast reads | Redux Persist + MMKV; theme in Redux |
| API | One contract, multiple envs | Single Request helper; env base URL; Bearer + refresh |
| Updates | Ship fixes without store approval | EAS Update OTA; Remote Config for mandatory version |
| Design | Consistency + dark mode | Design tokens + Redux theme |
| Platform | One codebase, native features | React Native + Expo; dev builds + EAS |

Use one or two of these as “insight → decision” examples when they ask for your thought process.
