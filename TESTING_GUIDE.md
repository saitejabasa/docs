# TrainWithSaiTeja – Testing Guide

**Version:** 1.0  
**Audience:** QA / Testing team  
**Last updated:** February 2025

This document describes what to test, expected behaviour, validations, and edge cases for the booking system. Use it for manual testing, test case design, or as a sign-off checklist.

---

## 1. Overview

The application includes:

- **Customer flow:** Book a consultation → Pay (Razorpay) → Confirmation email (with calendar invite) → Dashboard → Optional reschedule.
- **Google Calendar:** Coach’s calendar is blocked when a booking is PAID; reschedule updates the event.
- **Admin:** Login (optional 2FA), manage bookings, availability, settings, export CSV.

**Stack:** NestJS (API), React (client), PostgreSQL, Razorpay, SMTP, Google Calendar API.

---

## 2. Prerequisites for testing

| Requirement | Details |
|------------|---------|
| **Environment** | Use a dedicated test/staging environment. Do not test payment on production with real cards. |
| **Razorpay** | Test mode: use [Razorpay test cards](https://razorpay.com/docs/payments/payments/test-card-details/). Webhook URL must be reachable (e.g. ngrok for local). |
| **SMTP** | Configure `SMTP_*` in server `.env` to receive confirmation and reschedule emails. |
| **Google Calendar** (optional) | If testing calendar block: set `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_CALENDAR_REFRESH_TOKEN` in server `.env`. |
| **Admin** | Admin user and (if 2FA is on) TOTP app. See `docs/admin-user-setup.md`. |

---

## 3. Customer flow – Create order & payment

### 3.1 Create order (booking form → API)

**Endpoint:** `POST /api/payment/create-order`  
**Body:** `{ "formData": { ... }, "idempotencyKey": "optional-unique-key" }`

**Validations to verify:**

| Check | Expected result |
|-------|------------------|
| **Name missing or empty** | `400` – "Name is required" |
| **Email missing or empty** | `400` – "Email is required" |
| **Phone missing or empty** | `400` – "Phone is required" |
| **Valid payload** | `200` – `{ id: "<order_id>", amount: <number> }` (amount = consultation price from settings) |
| **Duplicate request (same idempotencyKey within ~5 min)** | Same `id` and `amount` returned without creating a new booking (idempotent). |
| **Concurrent duplicate (same idempotencyKey)** | One succeeds; other gets `409` – "A payment is already in progress for this request..." or eventually same cached result. |

**Form data fields (optional but used):**  
`name`, `email`, `phone`, `age`, `weight`, `goal`, `experienceLevel`, `consultationDate`, `consultationTime`.  
Server enforces: name, email, phone required (controller-level).  
DTO limits: name/email/phone/goal etc. have max lengths (e.g. email 254, goal 2000). Oversized payloads should be rejected by validation.

### 3.2 Payment verification (after Razorpay checkout)

**Endpoint:** `POST /api/payment/verify`  
**Body:** `{ "razorpay_payment_id", "razorpay_order_id", "razorpay_signature" }`

**Validations:**

| Check | Expected result |
|-------|------------------|
| **Missing or invalid signature** | Verification fails; booking may stay PENDING. |
| **Valid signature, order exists** | Booking status → PAID; confirmation email sent; Google Calendar event created (if configured). Response `{ success: true, bookingId: "TWS-XXXX" }`. |
| **Order already verified (repeated call)** | Idempotent: still `200` with `success: true` and same `bookingId`. |
| **Order not found** | `404` – "Booking not found for order". |

### 3.3 Webhook (Razorpay → backend)

**Endpoint:** `POST /api/payment/webhook`  
**Headers:** `x-razorpay-signature: <hmac-hex>`  
**Body:** Raw JSON (must be unchanged for signature verification).

**Validations:**

| Check | Expected result |
|-------|------------------|
| **No body / no raw body** | `400` – "Missing body" |
| **Invalid or missing signature** | `400` – "Invalid signature" |
| **Valid `payment.captured`** | Booking → PAID; confirmation email sent; calendar event created if applicable; response `200` "OK". |
| **Valid `payment.failed`** | Booking (if PENDING) → FAILED; response `200` "OK". |
| **Other event types** | `200` "OK" (ignored). |

---

## 4. Success page & dashboard

### 4.1 Success page (after payment)

**URL:** `/success?bookingId=TWS-XXXX`

| Check | Expected result |
|-------|------------------|
| **Shows booking ID** | Same as in redirect (e.g. TWS-0028). |
| **Shows date & time** | Consultation date and time displayed (if set). |
| **WhatsApp link** | Opens WhatsApp with correct number and pre-filled message. |
| **Add to Calendar link** | Opens Google Calendar (or add-to-calendar) with correct date/time. |
| **Go to Dashboard** | Links to `/dashboard?bookingId=TWS-XXXX`. |

### 4.2 Dashboard (customer view)

**URL:** `/dashboard?bookingId=TWS-XXXX` or `/dashboard?bookingId=TWS-XXXX&token=<jwt>`

| Check | Expected result |
|-------|------------------|
| **No bookingId** | Message like "No booking ID provided" and link back. |
| **Invalid or missing bookingId** | Appropriate error (e.g. "Booking not found"). |
| **Valid bookingId, no token** | Limited view: booking details, date, time; no PII (name/email/phone), no meet link/summary. |
| **Valid bookingId + valid token** | Full view: name, email, phone, meet link (if set), summary PDF/text (if set). |
| **Expired or invalid token** | Treated as no token (limited view). |
| **Upcoming consultation** | Correct date and time. |
| **Reschedule** | If within rules (see Reschedule), reschedule option works and shows new date/time after success. |

---

## 5. Email

### 5.1 Confirmation email (after payment)

**Trigger:** When booking becomes PAID (via verify or webhook).

| Check | Expected result |
|-------|------------------|
| **Recipient** | Email sent to customer email (user or booking email). |
| **Subject** | "Consultation confirmed – TWS-XXXX \| TrainWithSaiTeja". |
| **Content** | Booking ID, date, time, dashboard link. |
| **Attachment** | If consultation date & time exist: `consultation.ics` attached. |
| **ICS behaviour** | Opening/adding the .ics adds an event to the user’s calendar with correct date, time, duration (e.g. 60 min) and timezone (e.g. Asia/Kolkata). |
| **No date/time** | No .ics attachment; no “calendar invitation” line. |
| **SMTP not configured** | No email; server log indicates email not configured. |

### 5.2 Reschedule confirmation email

**Trigger:** After a successful reschedule (API called).

| Check | Expected result |
|-------|------------------|
| **Recipient** | Sent to the booking’s user email (when available). |
| **Subject** | "Consultation rescheduled – TWS-XXXX \| TrainWithSaiTeja". |
| **Content** | New date and time, dashboard link. |
| **Attachment** | If date/time present: `consultation.ics` with **updated** date/time. |

---

## 6. Reschedule

**Endpoint:** `PATCH /api/bookings/:bookingId/reschedule`  
**Body:** `{ "consultationDate": "YYYY-MM-DD", "consultationTime": "HH:MM" }`

### 6.1 Validations

| Check | Expected result |
|-------|------------------|
| **Missing consultationDate or consultationTime** | `400` – "consultationDate and consultationTime are required" |
| **Booking not found** | `404` – "Booking not found" |
| **Booking not PAID/COMPLETED** | `400` – "Only paid or completed bookings can be rescheduled" |
| **Reschedule limit reached** | `400` – "You have reached the maximum number of reschedules (e.g. 2)..." (limit from config) |
| **Within min hours of current slot** | `400` – "Rescheduling is only allowed at least X hours before your current consultation time..." (e.g. 24 hours) |
| **Target slot already booked** | `409` – "This time slot is already booked. Please choose another slot." |
| **Valid payload, within rules** | `200` – booking updated; Google Calendar event updated (or created if none); reschedule confirmation email sent when user email exists. |

### 6.2 Business rules (config)

- **Reschedule limit:** Default 2 (env: `RESCHEDULE_LIMIT`).
- **Min hours before current slot:** Default 24 (env: `RESCHEDULE_MIN_HOURS_NOTICE`).

Verify behaviour when at limit and when inside/outside the “min hours” window.

---

## 7. Google Calendar integration

**Behaviour:** When a booking is marked PAID, the server creates an event on the coach’s Google Calendar. On reschedule, it updates (or creates) that event.

| Check | Expected result |
|-------|------------------|
| **Calendar not configured** | No errors; payment and reschedule succeed; no calendar calls. |
| **Calendar configured, payment success** | Event created on coach calendar; `booking.googleCalendarEventId` stored. |
| **Calendar configured, reschedule** | Existing event updated to new date/time; or if no event ID, new event created and ID saved. |
| **Event details** | Summary includes customer/booking info; start/end use configured duration (e.g. 60 min) and timezone (e.g. Asia/Kolkata). |

**Config (optional):**  
`GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_CALENDAR_REFRESH_TOKEN`, `GOOGLE_CALENDAR_ID`, `GOOGLE_CALENDAR_TIMEZONE`, `GOOGLE_CALENDAR_CONSULTATION_MINUTES`.

---

## 8. Get booking by ID

**Endpoint:** `GET /api/bookings/:bookingId?token=<jwt>`

| Check | Expected result |
|-------|------------------|
| **Unknown bookingId** | `404` – "Booking not found" |
| **Valid bookingId** | `200` – booking data; full PII and meet link/summary only when valid `token` provided. |

---

## 9. Availability (public)

**Endpoint:** `GET /api/availability/slots?date=YYYY-MM-DD&excludeBookingId=TWS-XXXX` (exclude optional)

| Check | Expected result |
|-------|------------------|
| **No date** | `200` – `{ slots: [] }` |
| **Valid date** | `200` – `{ slots: ["HH:MM", ...] }` (only available slots; excludes already booked when applicable). |

---

## 10. Admin

### 10.1 Login

**Endpoint:** `POST /api/admin/login`  
**Auth:** Basic (username + password from env).

| Check | Expected result |
|-------|------------------|
| **Wrong credentials** | `401` |
| **Correct credentials, 2FA disabled** | `200` – `{ accessToken: "..." }` |
| **Correct credentials, 2FA enabled** | `200` – `{ requires2fa: true, tempToken: "..." }` |

**2FA:** `POST /api/admin/login/verify-2fa`  
**Body:** `{ "tempToken": "...", "code": "<totp>" }`

| Check | Expected result |
|-------|------------------|
| **Missing tempToken or code** | `400` – "tempToken and code are required" |
| **Invalid/expired tempToken** | `400` – "Invalid or expired code. Please log in again." |
| **Wrong TOTP code** | `400` – "Invalid 2FA code." |
| **Correct** | `200` – `{ accessToken: "..." }` |

All subsequent admin requests use header: `Authorization: Bearer <accessToken>`.

### 10.2 Revenue

**Endpoint:** `GET /api/admin/revenue`  
**Auth:** Admin JWT.

| Check | Expected result |
|-------|------------------|
| **Unauthorized** | `401` |
| **Authorized** | `200` – e.g. `{ totalRevenue, paidCount }` (only PAID bookings). |

### 10.3 Bookings list

**Endpoint:** `GET /api/admin/bookings?page=1&limit=10&search=&status=`  
**Auth:** Admin JWT.

| Check | Expected result |
|-------|------------------|
| **Default pagination** | page=1, limit=10; limit capped (e.g. max 100). |
| **search** | Filters by booking ID / customer (implementation-specific). |
| **status** | Filter by status (PENDING, PAID, COMPLETED, FAILED). |

### 10.4 Export CSV

**Endpoint:** `GET /api/admin/bookings/export`  
**Auth:** Admin JWT.

| Check | Expected result |
|-------|------------------|
| **Response** | CSV file download; filename like `bookings-YYYY-MM-DD.csv`. |

### 10.5 Update booking

**Endpoint:** `PATCH /api/admin/bookings/:id`  
**Body:** `{ status?, meetLink?, upgraded?, summaryPdfUrl?, summaryText? }`  
**Auth:** Admin JWT.

| Check | Expected result |
|-------|------------------|
| **Invalid status** | `400` – "Invalid status. Allowed: ..." |
| **meetLink / summaryPdfUrl too long** | `400` (max length enforced). |
| **summaryText too long** | `400` (max length enforced). |
| **Valid** | `200` – updated booking. |

### 10.6 Delete booking

**Endpoint:** `DELETE /api/admin/bookings/:id`  
**Auth:** Admin JWT.

| Check | Expected result |
|-------|------------------|
| **Not found** | `404` |
| **Valid** | `200` (or 204); booking removed. |

### 10.7 Availability (admin)

**Endpoints:**  
`GET /api/admin/availability` – list.  
`POST /api/admin/availability` – create (body: `date` or `dayOfWeek`, `startTime`, `endTime`).  
`DELETE /api/admin/availability/:id` – delete.  
**Auth:** Admin JWT.

| Check | Expected result |
|-------|------------------|
| **Create: missing startTime/endTime or invalid format** | `400` – e.g. "startTime and endTime must be HH:MM" |
| **Create: endTime before startTime** | `400` |
| **Create: date in past (for date-based)** | `400` |
| **Delete: invalid id** | `404` – "Availability slot not found" |

### 10.8 Settings

**Endpoints:**  
`GET /api/admin/settings` – get (e.g. consultation price).  
`PATCH /api/admin/settings` – body: `{ consultationPrice: number }`.  
**Auth:** Admin JWT.

| Check | Expected result |
|-------|------------------|
| **consultationPrice out of range (e.g. &lt; 1 or &gt; 999999)** | `400` – "Price must be between 1 and 999999" |
| **Valid** | `200` – settings updated/returned. |

---

## 11. Other validations

### 11.1 Settings (price)

**Endpoint:** `GET /api/settings/price` (public).

| Check | Expected result |
|-------|------------------|
| **Response** | Current consultation price (used when creating order). |

### 11.2 Expired PENDING bookings

**Background job:** Runs periodically (e.g. every 10 minutes). Bookings in PENDING state older than 15 minutes are set to FAILED so slots can be rebooked.  
**Verify:** Create order, do not pay; wait (or simulate); confirm booking becomes FAILED and slot can be booked again.

---

## 12. Security & robustness

- **Admin routes:** All under `/api/admin/*` (except login) require valid admin JWT; 2FA when enabled.
- **Dashboard token:** JWT in query for full view; short-lived (e.g. 7 days); purpose and bookingId validated.
- **Webhook:** Razorpay signature verified with raw body; invalid signature → 400.
- **Idempotency:** Create order and verify payment are idempotent where specified.

---

## 13. Test checklist (summary)

Use this as a high-level sign-off list. Tick when the area is tested.

- [ ] **Create order** – validations, idempotency, amount from settings.
- [ ] **Payment verify** – success, not found, idempotent.
- [ ] **Webhook** – payment.captured, payment.failed, invalid signature.
- [ ] **Success page** – booking ID, date, time, links (WhatsApp, calendar, dashboard).
- [ ] **Confirmation email** – subject, body, .ics attachment, add-to-calendar.
- [ ] **Reschedule email** – subject, body, .ics with new date/time.
- [ ] **Dashboard** – without token (limited), with token (full), invalid/expired token.
- [ ] **Reschedule** – all validations (limit, min hours, slot conflict), calendar update, email.
- [ ] **Google Calendar** – event on PAID, update on reschedule (when configured).
- [ ] **Get booking** – 404, limited vs full view.
- [ ] **Availability slots** – with/without date, excludeBookingId.
- [ ] **Admin login** – basic auth, 2FA flow (tempToken + code).
- [ ] **Admin bookings** – list, export, update, delete.
- [ ] **Admin availability** – create (validations), list, delete.
- [ ] **Admin settings** – get, update price (validation).
- [ ] **Expired PENDING** – auto FAILED after 15 min (or simulated).

---

## 14. Contact & references

- **Admin setup:** `booking/docs/admin-user-setup.md`
- **Google Calendar setup:** `booking/docs/google-calendar-setup.md`
- **Razorpay test:** Use test keys and test cards; ensure webhook URL is reachable in your environment.

If you need more detail on any endpoint or validation, refer to the API implementation and this guide together.
