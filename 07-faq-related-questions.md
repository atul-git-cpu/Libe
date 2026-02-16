# FAQ and Related Questions (Project-Based)

Answers to common interview questions **specific to the LYBI project**. Use these to prepare stories and concise answers.

---

## Product and problem

**Q: Why did you build this?**  
→ See [01-why-this-problem.md](./01-why-this-problem.md). Short: real gap (students finding seats, owners managing bookings), two-sided value, good scope to show full-stack/mobile skills.

**Q: Who are the users?**  
→ **Students**: find and book library seats, manage bookings, study plan. **Library owners**: dashboard, booking management, library profile, settings. **Admin** (planned): verification, analytics.

**Q: How do you measure success?**  
→ From LYBI_MOBILE_APP_PLAN: user engagement (DAU/MAU), conversion (booking completion rate), retention, performance (load time, crash rate), business (revenue per user, library adoption), quality (ratings, feedback).

---

## Technical challenges

**Q: What was the hardest technical challenge?**  
→ **Token refresh and unexpected logouts.** Multiple API calls failing with 401 at once each tried to refresh the token, causing race conditions and duplicate refresh requests; one would succeed and others would fail and trigger logout. **Fix**: Single refresh queue (one promise), skip refresh for `/auth/refresh-token` and `/auth/logout`, only logout on 401/403 from refresh (not network errors). Details: [LOGOUT_ISSUE_FIX.md](../../LOGOUT_ISSUE_FIX.md), [02-insights-decisions.md](./02-insights-decisions.md).

**Q: Why Redux Saga instead of thunks or React Query?**  
→ We needed predictable global state (auth, theme, dashboard, library, bookings), persistence with Redux Persist, and clear async flows (login → profile, theme load). Saga gave us a single place for side effects and kept components simple. We could use React Query for server cache in a future iteration.

**Q: Why MMKV instead of AsyncStorage?**  
→ Faster read/write and better for frequent access (theme, tokens). Redux Persist uses MMKV as storage so rehydration is quicker and theme doesn’t flicker on startup.

**Q: How do you handle offline?**  
→ Currently we persist auth and theme; full offline booking/cache is planned (LYBI_MOBILE_APP_PLAN Phase 3.1). We’d cache recent libraries/bookings and sync when back online.

---

## Architecture and design

**Q: How is the app structured?**  
→ Expo Router file-based routing: `app/(student-tabs)/`, `app/(business-tabs)/`, `app/(library)/[libraryUserName]/`, `app/auth/`. Redux for global state; API and Firebase in `helpers/`; theme in `components/theme/`. See [05-tech-stack-platform.md](./05-tech-stack-platform.md).

**Q: How do you keep student and business flows separate?**  
→ Separate tab groups: `(student-tabs)` and `(business-tabs)`. Role comes from auth; layout and tabs are chosen by role. Same app, different entry points and screens.

**Q: How do you handle API errors and loading states?**  
→ Request helper throws on non-2xx; 401 triggers refresh and retry. Components use loading flags from Redux (e.g. auth slice) and show loaders or error messages. We could add a global error boundary and toast for network errors.

---

## Scale and performance

**Q: How would you scale this?**  
→ **Backend**: Scale API (horizontal scaling, caching for search/availability). **App**: Pagination and virtualization for long lists (bookings, libraries), image optimization, lazy-load screens. **Real-time**: WebSockets or polling for booking/availability if needed. **Analytics**: Firebase + optional backend events for funnels and retention.

**Q: How do you handle many libraries or bookings in a list?**  
→ APIs support `page` and `limit`. We’d use flat list virtualization and pagination (load more on scroll); we could add pull-to-refresh and cache with TTL.

**Q: Why Expo and not bare React Native?**  
→ Faster iteration, OTA (EAS Update), managed config. We use dev builds for native modules (Firebase); if we outgrew Expo we’d consider prebuild/eject only if we hit a hard limit.

---

## Security and auth

**Q: How is auth secured?**  
→ JWT access + refresh tokens; Bearer in header. Refresh stored securely (MMKV); we only retry once on 401 and don’t refresh on auth endpoints. Passwords and OTP are handled by backend/Firebase; we don’t log tokens.

**Q: How do you protect routes?**  
→ Protected routes check auth state (e.g. Redux); unauthenticated users are redirected to auth. Role is stored in auth state and used to show the correct tabs/screens.

---

## Process and collaboration

**Q: How did you go from idea to implementation?**  
→ Problem validation → product plan (LYBI_MOBILE_APP_PLAN, LYBI_FRONTEND_PROJECT_PLAN) → phased implementation (foundation, auth, core features). Design system in code (theme); no separate Figma in repo. See [02-insights-decisions.md](./02-insights-decisions.md).

**Q: Do you have wireframes or designs?**  
→ See [03-wireframe-figma.md](./03-wireframe-figma.md). No Figma in repo; app structure and theme system are the “living” spec. If you have external Figma, add the link there.

**Q: How do you test the app?**  
→ Manual UAT with test accounts; EAS Build for APK/TestFlight. Plan includes Jest, React Native Testing Library, Detox (LYBI_MOBILE_APP_PLAN). UAT setup: [04-uat-credentials.md](./04-uat-credentials.md).

---

## Deployment and DevOps

**Q: How do you deploy?**  
→ **Binaries**: EAS Build (Android/iOS); submit via EAS Submit to Play Store / TestFlight. **OTA**: EAS Update to `production` (or `preview`) branch. **Mandatory store update**: Firebase Remote Config (`minimumAppVersion`, store URLs). See [EXPO_UPDATES_GUIDE.md](../../EXPO_UPDATES_GUIDE.md).

**Q: What’s your environment setup?**  
→ `.env` for `EXPO_PUBLIC_API_URL` (and optional Google/Firebase vars). Default prod API: `https://api.lybi.in/`. UAT uses a different base URL in `.env`.

---

## “Tell me about a bug you fixed”

→ Use the **logout/token refresh** story: users were logged out unexpectedly when multiple requests got 401. Root cause: no refresh queue, so multiple refresh calls and race conditions. Fix: singleton refresh promise, skip refresh on auth endpoints, logout only on 401/403 from refresh. File: `helpers/Request.ts`; doc: LOGOUT_ISSUE_FIX.md.

---

## “What would you improve next?”

- **Testing**: Add unit tests for critical flows (auth, booking), and E2E for login → book seat.
- **Offline**: Cache libraries and bookings, sync when online.
- **Observability**: More structured logging and error reporting (e.g. Crashlytics), and backend events for key actions.
- **Design**: Add Figma and align all screens to a small set of components from the theme.
- **Performance**: List virtualization and image optimization where needed; measure with Firebase Performance or similar.

---

## Quick reference

| Topic | Doc / file |
|--------|------------|
| Why this problem | 01-why-this-problem.md |
| Insights → decisions | 02-insights-decisions.md |
| Wireframe / Figma | 03-wireframe-figma.md |
| UAT credentials | 04-uat-credentials.md |
| Tech stack | 05-tech-stack-platform.md |
| API contract | 06-api-contract.md |
| Token refresh fix | LOGOUT_ISSUE_FIX.md, helpers/Request.ts |
| Updates / versioning | EXPO_UPDATES_GUIDE.md |
| Firebase | FIREBASE_SETUP_VERIFICATION.md |
| Theme | THEME_SETUP_GUIDE.md |

Use this doc to rehearse answers and point to specific files when asked for details.
