# Wireframe / Figma

Use this to answer: **“Do you have wireframes or Figma designs?”** and **“How did you approach UX/UI?”**

---

## Current status

- **Figma / design file**: There is **no Figma (or other design tool) link** in the repo. If you have one (e.g. on Figma, Miro, or PDF), add the link below and mention it in the interview.
- **Wireframes**: No wireframe documents are committed. The **app structure and screens** act as the “living wireframe” (see next section).

**What to say in the interview**

- If you have a Figma/wireframe elsewhere:  
  *“We have [Figma / wireframes] that I can share; the app structure and navigation mirror that. I can walk you through the flow on the device.”*
- If you don’t:  
  *“We didn’t use a separate Figma for this project; we defined the flows from the product plan and implemented the screens directly in React Native, using a consistent theme and component set. I can show the actual app and the file structure that reflects the UX.”*

---

## App structure as “wireframe” (what exists in code)

The **Expo Router file structure** is the closest thing to a wireframe in the repo. You can describe it as “the implemented information architecture.”

### Student flow

```
app/
├── index.tsx                    → Entry (redirects to auth or role-specific home)
├── auth/
│   ├── welcome.tsx              → Welcome / onboarding
│   ├── signin.tsx               → Sign in (email/phone)
│   ├── signup.tsx               → Sign up
│   ├── otp-verification.tsx     → OTP verification
│   └── role-selection.tsx       → Choose Student / Business
└── (student-tabs)/
    ├── _layout.tsx              → Tab bar (Home, Bookings, Study Plan, Settings)
    ├── index.tsx                → Home (discovery / search)
    ├── bookings.tsx             → My bookings
    ├── study-plan.tsx           → Study plan
    └── settings.tsx            → Settings
```

### Business (library owner) flow

```
app/
└── (business-tabs)/
    ├── _layout.tsx              → Tab bar (Dashboard, Bookings, Library, Settings)
    ├── index.tsx                → Dashboard
    ├── bookings.tsx             → Booking management
    ├── library.tsx              → Library profile / management
    └── settings.tsx             → Settings
```

### Library-specific (librarian) flow

```
app/
└── (library)/
    └── [libraryUserName]/
        ├── _layout.tsx          → Sidebar layout
        ├── index.tsx            → Library home
        ├── LibrarianManagement.tsx
        ├── SidebarContent.tsx
        └── settings.tsx
```

### Student → library detail

```
app/
└── (library)/
    └── [libraryUserName]/
        └── index.tsx            → Public library profile (student view)
```

---

## Design system (instead of a visual design file)

We don’t have a separate visual design file, but we do have a **design system in code** that you can present as “our design spec”:

| Element | Location | Purpose |
|--------|----------|--------|
| Colors (light/dark) | `components/theme/COLORS.ts` | Brand + semantic colors |
| Spacing | `components/theme/spacing.ts` | Padding, margins, gaps |
| Typography | `components/theme/typography.ts` | Fonts, sizes, weights |
| Theme hook | `components/theme/useTheme.ts` | Access colors/mode in components |
| Styled components | `components/theme/` | Buttons, inputs, cards, etc. |

**Interview line**: *“We don’t have a separate Figma; our design system lives in the theme folder—colors, spacing, typography—and we use it consistently across student and business screens. I can show the theme tokens and how we use them in a screen.”*

---

## Where to add your Figma / wireframe link

If you create or have a Figma (or other) link later, add it here so you don’t forget in the interview:

```markdown
## Design / wireframe links (add when available)

- Figma: [ paste link ]
- Wireframes: [ paste link or path ]
```

---

## Related docs

- **Navigation and layout**: [LYBI_MOBILE_APP_PLAN.md](../../LYBI_MOBILE_APP_PLAN.md) – Phase 1.3 Core Navigation & Layout
- **Theme and tokens**: [THEME_SETUP_GUIDE.md](../../THEME_SETUP_GUIDE.md)
