# Why Did You Pick This Problem?

Use this doc to answer: **“Why did you pick this problem?”** and **“What problem does LYBI solve?”**

---

## Short answer (30 seconds)

I picked the problem of **connecting students with library study seats** and **helping library owners manage operations** because:

1. **Real gap**: Students often struggle to find and book study seats; libraries run on phone calls, spreadsheets, or ad-hoc systems. There wasn’t a single app that did discovery + booking + business management well in this space.
2. **Two-sided value**: The product serves both sides—students get easy discovery and booking, library owners get a dashboard, analytics, and fewer no-shows—so it’s a clear marketplace.
3. **Scope for full-stack/mobile skills**: It needed auth, roles, payments, real-time availability, and a good mobile UX, so it was a strong project to demonstrate end-to-end and mobile development.

---

## Medium answer (1–2 minutes)

**Problem space**

- **Students**: Need a quiet place to study (exam prep, remote work). Options are limited to walking in, calling, or using generic booking tools. There’s no dedicated flow for “find a library near me → see seats and shifts → book and pay.”
- **Library owners**: Manage seats, shifts, and bookings with manual processes. They lack a single place to see today’s bookings, revenue, and capacity, and to accept/reject/cancel bookings in one flow.

**Why this problem**

- **Observable pain**: I’ve seen students hunting for seats and owners juggling WhatsApp/phone for bookings. The pain is easy to explain and validate.
- **Clear success criteria**: More bookings completed, less manual work for owners, and better visibility (e.g. dashboard, history).
- **Technical depth**: The project required:
  - Role-based access (student vs business vs admin)
  - Auth (OTP, email, optional Google)
  - Real-time or near–real-time seat availability and booking state
  - Payments (Razorpay/Stripe planned)
  - Mobile-first UX (React Native/Expo) and optional web later

So it was a problem that was **meaningful, scoped, and good for showcasing product thinking and engineering**.

---

## If they ask: “How did you validate the problem?”

- **Primary**: Conversations and observation—students complaining about finding seats; library owners about managing bookings manually.
- **Secondary**: Checking existing apps and tools in the “study space / library seat” niche; many are either generic booking tools or only one side (e.g. only listing, no business dashboard).
- **In-product**: Role-based flows (student vs business) and features (search, book, dashboard, bookings list) are designed to map directly to these validated pain points.

---

## If they ask: “What would you do differently?”

- **Earlier user interviews**: More structured interviews with 5–10 students and 3–5 library owners before locking scope.
- **Single flow first**: Nail one flow end-to-end (e.g. “student finds library → books one seat → pays”) before expanding to business dashboard and extras.
- **Metrics from day one**: Define and instrument core metrics (e.g. booking completion rate, time-to-book) from the first testable build.

Use these as talking points; you can shorten or expand based on time.
