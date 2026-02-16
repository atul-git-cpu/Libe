# API Contract and Related Documentation

Use this to answer: **“How does the app talk to the backend?”**, **“Do you have API documentation?”**, and **“What’s the API contract?”**

---

## 1. Base URL and versioning

| Item | Value | Where defined |
|------|--------|----------------|
| **Base URL** | From env: `EXPO_PUBLIC_API_URL`; default **`https://api.lybi.in/`** | `helpers/Request.ts`, `.env.example` |
| **API version** | **`v1`** | Hardcoded in `Request.ts` as `VERSION = 'v1'` |
| **Full URL pattern** | `{baseURL}v1{endpoint}` | e.g. `https://api.lybi.in/v1/auth/login` |

No double slashes: the code normalizes with `url.replace(/([^:]\/)\/+/g, '$1')`.

---

## 2. Authentication

| Aspect | Contract |
|--------|----------|
| **Header** | `Authorization: Bearer <accessToken>` for protected endpoints |
| **Content-Type** | `application/json` (except file uploads: `multipart/form-data`) |
| **Refresh** | On **401**, client calls refresh endpoint; on success, retries original request with new token. Refresh and logout endpoints are **excluded** from retry to avoid loops. |
| **Logout on** | **403** or **401** from refresh endpoint → clear tokens and logout. |

---

## 3. Auth API (from `helpers/api/api-auth.ts`)

| Method | Endpoint | Purpose |
|--------|----------|--------|
| POST | `/auth/send-otp` | Send OTP (body: `phone` or `email`, optional `role`) |
| POST | `/auth/signup` | Register (body: `name`, `email`, `phoneNumber`, `password`, `roles`) |
| POST | `/auth/login` | Login (body: `email`, `password`, optional `phoneNumber`) |
| POST | `/auth/google/verify` | Verify Google sign-in |
| POST | `/auth/refresh-token` | Refresh access token (body: `refreshToken`) |
| GET | `/auth/profile` | Get current user profile |
| PATCH | `/auth/profile/` | Update profile |
| DELETE | `/auth/profile/:id` | Delete profile |
| POST | `/auth/logout` | Logout (body: optional `deviceToken`) |
| POST | `/auth/email/otp/send` | Send email OTP (body: `email`, `purpose`: login \| signup, optional `name`) |
| POST | `/auth/email/otp/verify` | Verify email OTP (body: `email`, `otp`, `purpose`, optional `roles`, `name`, `deviceToken`) |

Other auth-related (from same file):

| Method | Endpoint | Purpose |
|--------|----------|--------|
| POST | `/feedback` | Submit feedback |
| DELETE | `/feedbacks/:id` | Delete feedback |
| PUT | `/feedbacks/:id` | Update feedback |

---

## 4. Library – Student (`helpers/api/api-library-student.ts`)

| Method | Endpoint | Purpose |
|--------|----------|--------|
| POST | `/libraries/search` | Search libraries (body: `location`, `amenities`, `searchQuery`, `page`, `limit`) |
| POST | `/libraries/:libraryId/reviews` | Add review (body: `rating`, `title`, `feedback`) |
| GET | `/bookings/libraries/:libraryId/seats/availability` | Check seat availability (query: `startDate`, `endDate`, `shiftIds`, `gender`, `mode`) |
| POST | `/bookings` | Create booking (body: `libraryId`, `seatIds`, `shiftIds`, `bookingType`, `startDate`, `endDate?`, `gender`, `notes?`) |
| GET | `/bookings/libraries/:libraryId/seats/booked` | Get booked seats (query: `date`, `shiftType`) |
| GET | `/bookings/my-bookings` | My booking history (query: `page`, `limit`, `status`) |
| GET | `/bookings/:bookingId` | Booking details by ID |

---

## 5. Library – Business (`helpers/api/api-library-business.ts`)

| Method | Endpoint | Purpose |
|--------|----------|--------|
| POST | `/libraries` | Create library |
| PUT | `/libraries/:id` | Update library |
| GET | `/libraries/business/my-libraries` | My libraries |
| GET | `/libraries/:libraryUserName` | Get library by username (public or owner) |
| GET | `/libraries/check-library-username/:libraryUserName` | Check username availability |
| PATCH | `/libraries/business/:id` | Partial update library |
| PATCH | `/libraries/business/:id/amenities` | Update amenities (body: `amenities`) |
| PATCH | `/libraries/business/:id/shifts` | Update shifts (body: `shifts`) |
| PATCH | `/libraries/business/:libraryId/photos` | Update/delete photos (body: `photosToDelete`, `newPhotos`) |
| POST | `/libraries/:libraryId/staff` | Add staff (body: `userId`, `role`) |
| POST | `/libraries/:libraryId/photos?type=...` | Upload photos (multipart; type: `photos` \| `logo` \| `coverImage`) |
| GET | `/auth/librarian/students/:libraryId` | Get library students |
| PATCH | `/auth/librarian/students/:libraryId` | Update library students |
| DELETE | `/auth/librarian/students/:userId` | Remove offline student |
| GET | `/auth/librarian/staff/:libraryUserName` | Get library staff |
| GET | `/bookings/business/my-bookings` | Business bookings (query: `page`, `limit`) |
| GET | `/bookings/business/:id` | Booking details |
| GET | `/bookings/business/student/:id` | Bookings by student ID |
| POST | `/bookings/business/:id/accept` | Accept booking (body: optional `newSeatId`) |
| POST | `/bookings/business/:id/reject` | Reject booking (body: optional `reason`) |
| POST | `/bookings/business/:id/cancel` | Cancel booking |
| POST | `/seats/:libraryId` | Add seat |
| PATCH | `/seats/:id` | Update seat |
| DELETE | `/seats/:id` | Delete seat |

---

## 6. Dashboard / seat-fillers (`helpers/api/api-dashboard.ts`)

| Method | Endpoint | Purpose |
|--------|----------|--------|
| GET | `/seat-fillers/dashboard` | Dashboard data (params: see `IDashboardRequest`) |
| GET | `/seat-fillers/last-month-students/:libraryUserName` | Last month students |
| POST | `/seat-fillers/offline-booking` | Create offline booking |

Legacy (still in code):

| Method | Endpoint |
|--------|----------|
| POST | `/dashboard/offline-booking` |
| GET | `/dashboard/offline-booking` |

---

## 7. Referral (`helpers/api/api-referral.ts`)

**Note:** These endpoints use the full path `/api/v1/...` in the code; `Request.ts` also prepends `baseURL` + `v1`, so the final URL can be wrong. For consistency, consider changing endpoints to relative paths (e.g. `/referrals/stats`) so the request helper builds the URL correctly. Backend must match.

| Method | Endpoint | Purpose |
|--------|----------|--------|
| POST | `/api/v1/referrals/track-install` | Track install (body: `installationId`, `referralCode`) |
| GET | `/api/v1/referrals/stats` | Referral stats |
| POST | `/api/v1/referrals/influencers` | Create influencer |
| GET | `/api/v1/referrals/influencers/:id` | Influencer details |

---

## 8. Request helper behavior (`helpers/Request.ts`)

- **Inject store**: `injectStore(store)` so the helper can read `auth.accessToken` / `auth.refreshToken` and dispatch refresh/logout.
- **Refresh queue**: Only one refresh in flight; concurrent 401s wait on the same promise.
- **Retry**: After successful refresh, original request is retried once with the new token.
- **File uploads**: `file: true` → `Content-Type: multipart/form-data`; `Authorization` still sent.

---

## 9. Types (for request/response shapes)

Relevant types live under `types/`:

- `user.type.ts`, `app.type.ts` – User and app state
- `library.types.ts`, `booking.types.ts`, `seat.types.ts`, `seatFiller.types.ts` – Domain models
- `store.types.ts` – Redux state

The **API contract** in practice is “what the frontend sends and expects”; there is no separate OpenAPI/Swagger file in the repo. The source of truth is the backend; this doc and the `helpers/api/*.ts` files are the **client-side contract** you can point to in an interview.

---

## 10. Related docs

- [04-uat-credentials.md](./04-uat-credentials.md) – Base URL and env for UAT  
- [LOGOUT_ISSUE_FIX.md](../../LOGOUT_ISSUE_FIX.md) – Token refresh and 401 handling  
- `helpers/Request.ts` – Implementation of base URL, version, auth, and refresh
