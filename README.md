# LYBI – Interview Preparation Guide

This folder contains structured answers and documentation to help you showcase the **LYBI** (Library Management & Study Planning) project in interviews. Use these READMEs as your single source of truth for project narrative, decisions, credentials, and technical details.

---

## Quick navigation

| # | Topic | File | Use when they ask… |
|---|--------|------|--------------------|
| 1 | **Why this problem?** | [01-why-this-problem.md](./01-why-this-problem.md) | “Why did you pick this problem?” / “What problem does this solve?” |
| 2 | **Insights → decisions** | [02-insights-decisions.md](./02-insights-decisions.md) | “How did you go from research to decisions?” / “What trade-offs did you make?” |
| 3 | **Wireframe / Figma** | [03-wireframe-figma.md](./03-wireframe-figma.md) | “Do you have wireframes or designs?” / “How did you approach UX?” |
| 4 | **UAT credentials** ⭐ | [04-uat-credentials.md](./04-uat-credentials.md) | “How do we test the app?” / “UAT / demo credentials?” |
| 5 | **Tech stack & platform** | [05-tech-stack-platform.md](./05-tech-stack-platform.md) | “What’s your tech stack?” / “Why React Native / Expo?” |
| 6 | **API contract & docs** | [06-api-contract.md](./06-api-contract.md) | “How does the app talk to the backend?” / “API documentation?” |
| 7 | **FAQ & related questions** | [07-faq-related-questions.md](./07-faq-related-questions.md) | “Tell me about challenges” / “How would you scale this?” |

---

## Project one-liner (for intros)

> **LYBI** is a React Native (Expo) mobile app that connects students with library study seats and gives library owners tools to manage bookings, seats, and analytics. It supports OTP/auth, dark mode, OTA updates, and role-based flows for students and business owners.

---

## Source docs in the repo

These project docs were used to build the interview prep:

- [README.md](../../README.md) – Project overview, features, tech stack, structure
- [LYBI_MOBILE_APP_PLAN.md](../../LYBI_MOBILE_APP_PLAN.md) – Mobile app phases, architecture, roadmap
- [LYBI_FRONTEND_PROJECT_PLAN.md](../../LYBI_FRONTEND_PROJECT_PLAN.md) – Frontend phases, access control, growth
- [THEME_SETUP_GUIDE.md](../../THEME_SETUP_GUIDE.md) – Theme system, Redux, dark mode
- [FIREBASE_SETUP_VERIFICATION.md](../../FIREBASE_SETUP_VERIFICATION.md) – Firebase (Auth, Remote Config) setup
- [EXPO_UPDATES_GUIDE.md](../../EXPO_UPDATES_GUIDE.md) – OTA updates, versioning, mandatory updates
- [LOGOUT_ISSUE_FIX.md](../../LOGOUT_ISSUE_FIX.md) – Token refresh and logout fix (good “challenge” story)

---

## Before the interview

1. **Skim all 7 docs** so you know where each answer lives.
2. **Memorize UAT credentials** from [04-uat-credentials.md](./04-uat-credentials.md) and have the app/build ready to demo.
3. **Prepare 2–3 stories**: why this problem, one technical challenge (e.g. token refresh), one product/UX decision.
4. **Have the repo open** so you can point to real files (e.g. `helpers/Request.ts`, `helpers/api/`, `app/` structure) when they ask “where is X?”

Good luck.
