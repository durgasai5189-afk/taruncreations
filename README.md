# TARUN CREATIONS — iPhone Videography & Editing Booking Platform

A complete, production-ready booking website for **TARUN CREATIONS**, an iPhone videography & editing studio serving the **East Godavari** and **Dr. B. R. Ambedkar Konaseema** districts of Andhra Pradesh. Every shoot is filmed on iPhone and edited in-house — the site is positioned for videography and editing only (no photography or camera-gear claims).

Built with Next.js (App Router) + TypeScript + Tailwind CSS v4, with a cinematic dark design, an end-to-end manual booking + PhonePe QR payment verification workflow, PDF receipts, WhatsApp notifications, customer accounts and a full admin console.

- Instagram: [@tarun_creations14](https://www.instagram.com/tarun_creations14/)
- Brand colours: black `#080808`, white `#FFFFFF`, orange `#F47B16`, warm grey `#A5A5A5`

---

## Contents

1. [Feature overview](#feature-overview)
2. [Tech stack](#tech-stack)
3. [Quick start (local)](#quick-start-local)
4. [Environment variables](#environment-variables)
5. [Booking, payment & refund workflow](#booking-payment--refund-workflow)
6. [WhatsApp notifications](#whatsapp-notifications)
7. [PDF receipts](#pdf-receipts)
8. [File storage & privacy](#file-storage--privacy)
9. [Admin guide](#admin-guide)
10. [Services & starting prices](#services--starting-prices)
11. [Portfolio & Instagram](#portfolio--instagram)
12. [Production deployment (Vercel + Supabase)](#production-deployment-vercel--supabase)
13. [Database schema & migrations](#database-schema--migrations)
14. [Scripts & verification](#scripts--verification)
15. [Pre-launch checklist](#pre-launch-checklist)
16. [Project structure](#project-structure)
17. [Known limitations](#known-limitations)

---

## Feature overview

**Public website**
- Cinematic landing page with preloader, GSAP scroll animations, Lenis smooth scrolling and Framer Motion micro-interactions — all respecting `prefers-reduced-motion`.
- Services listing with category filters and service detail pages (packages, add-ons, gallery, starting price, FAQ, booking CTA).
- Portfolio with category filters (Wedding Films, Event Highlights, Cinematic Shoots, Reels & Promotions, Portrait Films), official Instagram embeds (no scraping), uploaded reels/videos/images, "Follow Us on Instagram" and "View More on Instagram". The legacy `photography` category key is kept in the database/URLs and labelled "Portrait Films" in the UI.
- About, Contact (enquiry form saved to the database + WhatsApp fallback), service-area coverage, reviews (only admin-published reviews appear), 404 and error pages, `robots.txt`, `sitemap.xml`, Open Graph metadata and JSON-LD.
- Dark cinematic design with the original uploaded logo (on a white plate) and subtle orange highlights. Mobile-first and responsive down to 360px.

**Booking**
- 4-step booking wizard (service → package/add-ons → date, slot & venue → review & submit) with a live price summary and server-side re-validation of every price.
- Direct booking only for towns in the admin-managed service-area list; out-of-area customers are redirected to a WhatsApp enquiry. Out-of-area direct booking is also blocked on the server.
- Every request starts as **Waiting for Availability Confirmation**. No payment is possible at this stage.
- Customers can cancel a pending request, accept an alternative date proposed by the admin, and track the full status timeline.

**Payments (manual PhonePe QR + admin verification)**
- Payment unlocks only after the admin approves availability.
- Customer scans the original PhonePe QR, pays the advance, and uploads a private payment screenshot + optional UPI reference.
- Admin verifies or rejects (with a reason) every payment manually. The booking is confirmed **only** after the admin verifies the payment.
- Full refund tracking: Refund Pending → Refunded.

**Accounts & admin**
- Customer dashboard: bookings with status timeline, unlockable payment panel, receipts, delivery links, profile & password.
- Admin console: overview, bookings & booking action center, payments & verification logs, services/packages/add-ons, portfolio, service areas, team, customers, reviews, enquiries, notifications, availability blocks, and business/booking/payment/content settings.
- Automatic PDF receipt generation after payment verification.
- WhatsApp Cloud API integration with honest delivery status (`sent` / `failed` / `not_configured`) and a `wa.me` click-to-chat fallback.

---

## Tech stack

| Layer | Choice |
| --- | --- |
| Framework | Next.js 16 (App Router, Server Components, Server Actions) + React 19 + TypeScript |
| Styling | Tailwind CSS v4 (via `@tailwindcss/turbopack`), shadcn-style primitives on Radix UI, `lucide-react` |
| Motion | Framer Motion, GSAP + ScrollTrigger, Lenis |
| Database | PostgreSQL — Supabase in production via `postgres` (postgres.js); embedded PGlite (`./data/pgdata`) for zero-setup local development. Raw SQL, no ORM. |
| File storage | Supabase Storage (private bucket) in production, or local `./data/uploads` for development |
| Auth | Email + password with scrypt hashing and database-backed session cookies (`tc_session`, httpOnly) |
| PDF | `pdf-lib` + `@pdf-lib/fontkit` with bundled fonts |
| Validation | `zod` |

---

## Quick start (local)

Requirements: **Node.js 20.9+** (developed on Node 24) and npm.

```bash
npm install
npm run dev
```

Open http://localhost:3000.

No configuration is needed for local development:
- Without `DATABASE_URL`, the app runs an embedded PostgreSQL database (PGlite) persisted in `./data/pgdata`. The schema is applied and seeded automatically on first use.
- Uploaded files are stored under `./data/uploads` and served through `/api/files/[...key]`.
- WhatsApp messages are logged as `not_configured` with a `wa.me` fallback link.

**Default admin account** (created by the first seed from `ADMIN_EMAIL` / `ADMIN_PASSWORD`):

| Email | Password | Login URL |
| --- | --- | --- |
| `admin@taruncreations.in` | `TarunCreations@2026` | http://localhost:3000/login?next=/admin |

> **Important:** change these before your first production run (see `.env.example`), or change the password later from **Account → Profile → Password & security**. The seed never overwrites an existing user, so changing the env vars after seeding does not rotate the password.

**Production build locally:**

```bash
npm run build
npm start            # http://localhost:3000
```

**Resetting your local data:** stop the server, delete `./data/pgdata` and `./data/uploads`, then start again. The database re-seeds itself with services, areas, settings, portfolio placeholders and the admin account.

---

## Environment variables

Copy `.env.example` to `.env.local` (local) or add the variables in your hosting provider's dashboard (production). Every variable is optional for local development.

| Variable | Required (prod) | Purpose |
| --- | --- | --- |
| `NEXT_PUBLIC_APP_URL` | Recommended | Public site URL, used for metadata, canonical URLs, sitemap and links in messages. |
| `APP_URL` | No | Server-side fallback alias for `NEXT_PUBLIC_APP_URL`. |
| `DATABASE_URL` | Yes (Vercel) | Supabase Postgres connection string — use the **Transaction Pooler** string (port 6543). When unset, the embedded PGlite database is used. |
| `DATABASE_SSL` | No | Set to `disable` only for a remote database without SSL (localhost is detected automatically). |
| `PGLITE_DATA_DIR` | No | Override the embedded database directory (default `./data/pgdata`). |
| `AUTO_SEED` | No | Set to `false` to skip automatic seeding (the seed only runs once and never overwrites existing data). |
| `ADMIN_EMAIL` | Recommended | Initial admin email used by the seed (default `admin@taruncreations.in`). |
| `ADMIN_PASSWORD` | Recommended | Initial admin password used by the seed. **Set a strong value before first deploy.** |
| `SUPABASE_URL` | Yes (Vercel) | Supabase project URL; enables Supabase Storage. |
| `SUPABASE_SERVICE_ROLE_KEY` | Yes (Vercel) | Service-role key used server-side only for Storage uploads/downloads. Never expose it to the browser. |
| `SUPABASE_STORAGE_BUCKET` | No | Private bucket name (default `tarun-creations`). |
| `LOCAL_UPLOAD_DIR` | No | Local storage directory (default `./data/uploads`). |
| `WHATSAPP_ACCESS_TOKEN` | No | Meta WhatsApp Cloud API permanent token. |
| `WHATSAPP_PHONE_NUMBER_ID` | No | Meta WhatsApp Cloud API phone number ID. |
| `WHATSAPP_API_VERSION` | No | Graph API version (default `v21.0`). |
| `COOKIE_SECURE` | No | Set to `false` only to test a production build over plain `http://localhost`. |

Check the runtime configuration any time at `GET /api/health`:

```json
{ "status": "ok", "database": "pglite-local", "storage": "local", "whatsapp": "not_configured" }
```

---

## Booking, payment & refund workflow

### Booking statuses

```
pending_availability      Waiting for Availability Confirmation   ← every new request starts here
unavailable               Date Unavailable (customer may accept an alternative date)
availability_approved     Availability Approved — Payment Unlocked
payment_verification_pending  Payment Verification Pending
booking_confirmed         Booking Confirmed
payment_rejected          Payment Rejected (customer may re-upload proof)
shoot_completed           Shoot Completed
editing                   Editing in Progress
quality_check             Quality Check
delivered                 Delivered
cancelled                 Cancelled
```

### Payment statuses

`awaiting_payment` → `verification_pending` → `payment_verified` → (`refund_pending` → `refunded`) or `payment_rejected` (customer re-uploads).

### Rules enforced in the backend (`src/lib/bookings.ts`)

1. A new request is created as **Waiting for Availability Confirmation** and its payment record stays **locked**. There is no way to pay before approval.
2. The admin checks the date and either:
   - **Approves availability** → status becomes *Availability Approved*, the payment unlocks, and the customer is notified.
   - **Marks unavailable** with a note and an optional alternative date/time → the booking becomes *Date Unavailable*. The customer can **accept the alternative date**, which updates the date and puts the booking back to *Waiting for Availability Confirmation* — the admin still has to approve it. (The payment stays locked the whole time.)
3. Approval **never confirms** a booking. After approval the customer sees the original PhonePe QR, the advance amount (admin-configured percentage, default 30% of the total) and the UPI reference field.
4. The customer uploads a payment screenshot (JPG/PNG/WebP, max 8 MB). It is stored privately and is visible **only to admins**. The payment becomes *Verification Pending*.
5. The admin verifies the payment → payment becomes **Payment Verified**, the booking becomes **Booking Confirmed**, the PDF receipt is generated, and the customer is notified. Or the admin rejects it with a reason → payment becomes *Payment Rejected*, the booking stays payable and the customer can re-upload.
6. Refunds: the admin moves a verified payment to **Refund Pending** and then to **Refunded** (the booking status is separate; the admin can move the booking to *Cancelled*). Both steps are logged in `payment_verification_logs`.
7. Forward progress after confirmation: *Booking Confirmed* → *Shoot Completed* → *Editing in Progress* → *Quality Check* → *Delivered* (the admin may skip ahead within this forward order; only forward moves are allowed from the progress form).
8. Customers can cancel a pending / unavailable / approved (unpaid) request themselves. Paid bookings are cancelled by the admin, who handles the refund separately.
9. Availability blocks added in **Admin → Availability** are enforced on the server: a booking for a blocked date/slot is rejected with *"The team is marked unavailable for this date / time slot."*
10. Server-side pricing: the booking wizard re-reads the service, package and add-on prices from the database when the request is submitted; client-supplied totals are never trusted.

### Idempotency & audit trail

- `booking_status_history` records every status change with old/new values, note, actor and timestamp.
- `payment_verification_logs` records every admin payment action (submitted, verified, rejected, refund pending, refunded).
- `notifications` records every WhatsApp/notification attempt with its real status.

---

## WhatsApp notifications

Notifications are sent through the official **WhatsApp Cloud API** only when both `WHATSAPP_ACCESS_TOKEN` and `WHATSAPP_PHONE_NUMBER_ID` are set.

Events that trigger a notification: new booking request (customer + admin alert), availability approved, date unavailable, alternative date accepted (admin alert), booking cancelled (admin alert), payment proof submitted (customer + admin alert), payment verified, payment rejected, booking status advanced, new website enquiry (admin alert) and new customer review (admin alert).

- Every attempt is logged in `notifications` with its **actual** result: `sent` (with Meta message ID), `failed` (with the Meta error) or `not_configured`. The app never displays "sent" unless Meta accepted the message.
- The admin **Notifications** page shows the real status for each message, the error if any, and a **wa.me** click-to-chat link containing the same message so it can be sent manually.
- Customer-facing screens (booking page, receipt, etc.) include "Ask on WhatsApp" links using the business WhatsApp number from **Admin → Settings**.

**Limitation — message templates:** this integration sends free-form text messages only. Meta only allows free-form text to users who have messaged your business within the last 24 hours; for proactive business-initiated notifications outside that window you must register message templates in Meta Business Manager and send them with a `template` payload. The integration point is `sendWhatsApp()` in `src/lib/whatsapp.ts` (all call sites pass a `templateKey` such as `availability_approved`, so template names can be mapped there). Without templates, keep using the wa.me fallback links shown in the admin Notifications page — that is why the UI always provides them.

The WhatsApp number is read from **Admin → Settings** (seeded as `919381775123` from the number printed on the uploaded PhonePe QR poster — confirm it is the correct business WhatsApp number).

---

## PDF receipts

- Generated on the server with `pdf-lib` immediately after the admin verifies a payment (and downloadable any time by the customer from the booking page or **Account**).
- Content: TARUN CREATIONS logo, receipt ID (e.g. `TC-2612-00034`), booking reference, customer name and phone, service (and package/add-ons), shoot date and location, total, advance paid, balance, payment method (PhonePe UPI), UPI reference, verification date and a **PAYMENT VERIFIED** stamp.
- Stored in `receipts` and streamed through `/api/receipts/[id]` — only the booking's owner or an admin can download it (anonymous requests get `401`).
- Fonts are bundled in `src/assets/fonts` so the PDF renders identically on serverless hosts.

---

## File storage & privacy

All file access goes through `/api/files/[...key]` (and `/api/receipts/[id]` for receipts), which enforces:

| Key prefix | Who can read |
| --- | --- |
| `public/...` (service & portfolio images, reels, team photos) | Anyone |
| `private/payment-proofs/...` (PhonePe screenshots) | Admins only — never the customer who uploaded it, never other customers |
| `private/receipts/...` | The receipt's owner and admins |

- Local mode stores files under `./data/uploads/<key>`.
- Supabase mode stores files in a **private** Storage bucket (`SUPABASE_STORAGE_BUCKET`, default `tarun-creations`). Create the bucket without public access. The service-role key is used only in server code.
- Uploads are validated by magic bytes (not just file extension): JPG/PNG/WebP up to 8 MB and MP4/WebM/MOV up to 40 MB (for portfolio reels/videos). Payment screenshots must be JPG/PNG/WebP up to 8 MB.
- Server Actions accept request bodies up to 40 MB (`next.config.ts`).

---

## Admin guide

Log in at `/login?next=/admin` with an admin account and open `/admin`.

| Page | What you can do |
| --- | --- |
| `/admin` | Overview: pending availability requests, payments awaiting verification, upcoming shoots, recent activity. |
| `/admin/bookings` | Search and filter all bookings by status, payment status, reference, customer or phone. |
| `/admin/bookings/[id]` | **Action center:** approve availability / mark unavailable / suggest an alternative date; verify or reject payment (view the private screenshot); internal notes & delivery links; advance booking status; assign team members; move payment to Refund Pending / Refunded; view full status and payment history. |
| `/admin/payments` | All payments with statuses, UPI references and verification log. |
| `/admin/services` | Create/edit services, packages, add-ons, gallery images; toggle active/featured; starting prices and Traditional entries are edited here. |
| `/admin/portfolio` | Add official Instagram reel/post URLs, paste hosted video URLs, upload images/videos, choose category, publish/unpublish, feature on home. |
| `/admin/locations` | Manage districts and towns, travel charges, notes; active toggle; add new towns. Out-of-area customers see a WhatsApp enquiry prompt. |
| `/admin/team` | Team members (name, role, phone, notes, active). |
| `/admin/availability` | Block specific dates / time slots with a note (e.g. out of station). |
| `/admin/customers` | Customer list with contact details and booking counts. |
| `/admin/reviews` | Publish or unpublish customer reviews. Only published reviews appear on the site. |
| `/admin/enquiries` | Website enquiries with status (New → Contacted → Closed) and WhatsApp reply links. |
| `/admin/notifications` | Log of every notification attempt with real delivery status and wa.me fallback links. |
| `/admin/settings` | Business info (name, phone, WhatsApp, email, Instagram, address), booking rules (advance %, payment deadline hours, slots, minimum notice), payment settings (UPI ID, payee name, instructions), homepage content. |

**Adding another admin:** register a normal account at `/register`, then promote it in the database:

```sql
update users set role = 'admin' where email = 'person@example.com';
insert into admins (user_id, display_name)
select id, 'Admin Name' from users where email = 'person@example.com'
on conflict (user_id) do nothing;
```

Admins cannot be created through the public website.

**Business settings to review after launch:** business phone/WhatsApp/email/address, Instagram URL, UPI ID & payee name, advance percentage, payment deadline, time slots, minimum notice, service areas and travel charges. Several of these were derived from the uploaded QR poster and are flagged in the [pre-launch checklist](#pre-launch-checklist).

---

## Services & starting prices

Seeded services and their **starting prices** (editable in **Admin → Services**; the two Traditional entries are separate services):

| # | Service | Starting price (₹) |
| --- | --- | --- |
| 1 | Wedding | 3,500 |
| 2 | Pre-Wedding | 3,000 |
| 3 | Baby Shower | 2,000 |
| 4 | Naming Ceremony | 1,500 |
| 5 | Birthday | 1,000 |
| 6 | Engagement | 3,000 |
| 7 | Maternity | 2,000 |
| 8 | Newborn Baby | 1,500 |
| 9 | Half Saree Ceremony | 2,000 |
| 10 | House Warming | 1,500 |
| 11 | Puberty Ceremony | 2,000 |
| 12 | Outdoor Cinematic | 1,500 |
| 13 | Couple | 2,000 |
| 14 | Family | 1,500 |
| 15 | Event Highlight | 1,500 |
| 16 | Traditional (₹1,500) | 1,500 |
| 17 | Traditional (₹2,000) | 2,000 |
| 18 | Reels & Instagram Promotional | 500 |
| 19 | Fashion | 1,000 |
| 20 | Wedding Card Invitation | 600 |

Each service is seeded with a "Base Package" priced at its starting price and no add-ons. Add packages and add-ons in the admin panel.

**Service areas** (seeded; managed in **Admin → Locations**):

- **East Godavari:** Rajamahendravaram, Dowleswaram, Kadiam, Anaparthi, Mandapeta, Ramachandrapuram
- **Dr. B. R. Ambedkar Konaseema:** Amalapuram, Mummidivaram, Razole, Kothapeta, P. Gannavaram, Allavaram, Ainavilli, Ambajipeta, Uppalaguptam

Towns that are not in the active list cannot be booked directly — the wizard shows a WhatsApp enquiry option instead. Travel charges per town are shown transparently in the booking summary when set.

---

## Portfolio & Instagram

- Only **official Instagram embeds** are used for Instagram content: an admin pastes a public reel/post URL in **Admin → Portfolio** and the site renders Instagram's own embed (`instagram.com/embed.js`). Nothing is scraped from Instagram.
- Admin-uploaded images/videos and hosted video URLs are also supported. Videos uploaded in admin are stored via the storage layer and served through `/api/files/...`.
- The seed contains 17 placeholder portfolio items built from stock photos (see the checklist below). When an admin is logged in, the public portfolio page shows an "Admin preview" reminder that seeded placeholder photos are still in the gallery and should be replaced; regular visitors never see that notice.

---

## Production deployment (Vercel + Supabase)

The app is serverless-ready, with two host-specific requirements: a hosted Postgres database (`DATABASE_URL`) and Supabase Storage (local file storage is not persistent on Vercel).

1. **Create a Supabase project** (https://supabase.com).
2. **Create the database schema:** open the Supabase SQL Editor and run the contents of [`supabase/migrations/20261221000001_init.sql`](supabase/migrations/20261221000001_init.sql). It creates every table, enum, index, trigger, constraint and RLS policy.
3. **Create a private Storage bucket:** in Supabase → Storage, create a bucket named `tarun-creations` (or your own name, matching `SUPABASE_STORAGE_BUCKET`) and leave **Public bucket OFF**. No storage policies are required because the app accesses it with the service-role key server-side and streams files through its own access-controlled routes.
4. **Get the connection string:** Supabase → Project Settings → Database → Connection string → **Transaction pooler** (port `6543`). Use it as `DATABASE_URL`.
5. **Deploy to Vercel:** import the repository (or run `vercel`), framework preset Next.js, Node 20+.
6. **Set environment variables** in Vercel (Production and Preview):
   - `DATABASE_URL` (pooler connection string)
   - `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `SUPABASE_STORAGE_BUCKET`
   - `NEXT_PUBLIC_APP_URL=https://your-domain`
   - `ADMIN_EMAIL`, `ADMIN_PASSWORD` (choose a strong password — these are used only for the initial admin creation on first boot)
   - Optional: `WHATSAPP_ACCESS_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID`, `WHATSAPP_API_VERSION`
7. **First boot:** on the first request against the empty database the app seeds services, areas, settings, portfolio placeholders, business settings and the admin account (idempotent, guarded by an advisory lock and a seed marker). If you prefer to control seeding, set `AUTO_SEED=false` and seed manually; otherwise leave it on.
8. **Verify:** open `/api/health` (expect `"database":"postgres"`, `"storage":"supabase"`), log in as admin, review all settings, change the admin password from Account → Profile, then run through a test booking.
9. **Custom domain:** add it in Vercel → Domains, then update `NEXT_PUBLIC_APP_URL` and redeploy.

Notes:
- Row Level Security is enabled on all 22 tables: anonymous/public API access is denied by default, with read-only policies for public catalogue content (active services, packages and add-ons, service images, published portfolio items and reviews, active service areas). The app connects as the database owner/service role from the server only, and enforces every authorization rule in server code (admin actions, booking ownership, private payment screenshots, receipts).
- On other Node hosts (VPS, Docker, Render, Railway) you can skip Supabase Storage and use local storage by mounting a persistent disk for `LOCAL_UPLOAD_DIR` — but a managed Postgres via `DATABASE_URL` is still recommended.
- `next.config.ts` marks `@electric-sql/pglite`, `postgres`, `pdf-lib` and `@pdf-lib/fontkit` as server-external packages and bundles the fonts and brand files for the receipt route.

---

## Database schema & migrations

- Canonical schema: [`supabase/migrations/20261221000001_init.sql`](supabase/migrations/20261221000001_init.sql) — tables `users`, `sessions`, `customer_profiles`, `admins`, `services`, `service_packages`, `service_addons`, `service_images`, `portfolio_items`, `service_areas`, `bookings`, `booking_status_history`, `payments`, `payment_verification_logs`, `receipts`, `notifications`, `team_members`, `team_assignments`, `availability`, `business_settings`, `reviews`, `enquiries`; enums for booking/payment/portfolio statuses; foreign keys, check constraints, indexes and RLS policies.
- The local PGlite mode applies the same schema inlined in `src/lib/schema-sql.ts`, which is generated from the migration file (so the two can never drift).
- **After editing the schema:** update `supabase/migrations/20261221000001_init.sql`, then run:

```bash
node scripts/gen-schema.mjs      # regenerates src/lib/schema-sql.ts from the migration
node scripts/test-schema.mjs     # applies the migration to a fresh in-memory Postgres
```

For existing production databases, apply incremental changes manually in the Supabase SQL editor.

---

## Scripts & verification

```bash
npm run dev          # start the dev server (Turbopack + Tailwind v4)
npm run build        # production build
npm start            # serve the production build
npm run lint         # ESLint (next/core-web-vitals + TypeScript + React hooks rules)
npm run typecheck    # TypeScript, no emit
npm run test:schema  # apply the Supabase migration to a fresh in-memory database
```

The booking/payment/refund/notification logic is covered by an end-to-end browser test that was run against the production build: registration, the 4-step booking wizard, admin approval, payment unlock, proof upload, rejection and re-upload, verification, receipt download, access-control checks on private files, status progression through delivery, review publishing, alternative-date acceptance, refunds, customer cancellation, availability blocks, team assignment, settings persistence, enquiries, service-area management and admin CRUD pages.

### Single-file static website (`publish/`)

`publish/index.html` is a self-contained, one-page marketing site generated from the same seed data and starting prices as the Next.js app. It needs no server, database or external assets — CSS, vanilla JavaScript, fonts, photos, the original logo, favicons and the PhonePe QR are inlined — and makes zero external requests at runtime.

```bash
npm run build:static   # export seed → optimize images → write publish/index.html + publish/og-image.jpg
```

Requirements: Node with the project's `tsx` dev dependency and Python 3 with Pillow (`python3 -m pip install pillow`). Upload both files from `publish/` to any static host (Netlify, Cloudflare Pages, GitHub Pages, cPanel, etc.), keeping `og-image.jpg` next to `index.html`.

The static page is an enquiry and information site only: it prepares the booking enquiry for WhatsApp, shows the PhonePe QR/UPI ID and live starting-price estimates, but it does not save enquiries or bookings to a database, issue PDF receipts, or include the admin dashboard. Those remain in the full Next.js app. There is no reviews section on the static page (no reviews are seeded).

Before publishing on a custom domain, make the social/SEO image URLs absolute in the template (`og:image`, `twitter:image`, and the JSON-LD `image`/`@id` are relative because the live domain is not fixed yet) and add a canonical link.

---

## Pre-launch checklist

**Must do before going live**

- [ ] **Replace the stock placeholder photos.** `public/assets/photos/` contains 54 stock photos (from Pexels) used as visual placeholders for service covers, galleries and portfolio items — they are not TARUN CREATIONS' work. Replace them in **Admin → Portfolio** and **Admin → Services**, and upload real shoot stills / video thumbnails. The seed portfolio items are labeled "Placeholder visual".
- [ ] **Confirm the contact & payment details.** The seeded phone (`+91 93817 75123`), WhatsApp (`919381775123`), UPI ID (`9381775123-4@axl`) and payee name (`AMALAPURAM TARUN SRINIVAS`) were read from the uploaded PhonePe QR poster, and the email is blank. Verify every one in **Admin → Settings**.
- [ ] **Review the seeded business settings**: advance percentage (30%), payment deadline (24 hours), time slots, minimum notice (1 day), service areas and travel charges.
- [ ] **Replace the default admin credentials** with a strong password (`ADMIN_EMAIL` / `ADMIN_PASSWORD` env vars before first boot, or Account → Profile → Password & security afterwards). The default `TarunCreations@2026` password is public knowledge in this codebase.
- [ ] **Configure production storage** (private Supabase Storage bucket) — local uploads do not persist on Vercel.
- [ ] **Review portfolio & Instagram content:** placeholder items are seeded until real ones are added. Add real reel/post URLs in **Admin → Portfolio** (official Instagram embeds only).
- [ ] **Reviews:** only admin-published reviews appear publicly. The seed contains no reviews; publish real customer reviews only.
- [ ] **Delivery-time promises:** no delivery timelines are promised on the site unless you configure them in settings.
- [ ] **WhatsApp:** set `WHATSAPP_ACCESS_TOKEN` / `WHATSAPP_PHONE_NUMBER_ID` and understand the 24-hour / template limitation (see [WhatsApp notifications](#whatsapp-notifications)). Until then notifications are logged as "Not configured" with wa.me fallback links.

**Brand assets**

- `public/brand/tarun-creations-logo.jpg` — original uploaded logo, used unchanged (shown on a white plate on dark backgrounds).
- `public/brand/phonepe-qr.jpg` — original uploaded PhonePe QR, used unchanged. No Razorpay/Stripe or other payment gateway is integrated; payments are manual UPI transfers verified by the admin.
- `public/brand/price-list-reference.jpg` — the uploaded price list, kept for reference.
- `public/brand/og-image.jpg`, `src/app/icon.png`, `src/app/apple-icon.png` — social share image and favicons generated from the brand colours and logo.

---

## Project structure

```
src/
  app/
    (site)/                 Public pages: home, services, portfolio, about, contact, legal…
    booking/                Booking wizard + /booking/[reference] customer booking page
    account/                Customer dashboard (bookings, profile, security)
    admin/                  Admin console (overview, bookings, payments, services, portfolio,
                            locations, team, customers, reviews, enquiries, notifications,
                            availability, settings)
    actions/                Server Actions (admin, admin-catalog, admin-content, customer, public, auth)
    api/                    /api/files/[...key], /api/receipts/[id], /api/health
    layout.tsx, not-found.tsx, error.tsx, robots.ts, sitemap.ts, icon.png, apple-icon.png
  components/
    site/                   Header, footer, hero, preloader, smooth scroll, scroll animations,
                            service card, portfolio gallery, Instagram embed, contact form…
    booking/                Booking wizard, payment panel, cancel form, alternative-date form
    admin/                  Admin shell, booking action forms, catalog/content forms, tables…
    account/                Account forms
    ui/                     shadcn-style primitives (button, input, dialog, select, …)
  lib/
    db.ts                   Unified Postgres layer (Supabase postgres.js / local PGlite) + auto-migrate/seed
    schema-sql.ts / seed.ts
    auth.ts                 Password hashing, sessions, requireUser / requireAdmin
    bookings.ts             Booking, payment, refund, receipt and notification logic
    catalog.ts, content.ts, settings.ts, admin.ts   Data access
    storage.ts, uploads.ts  File storage abstraction + magic-byte validation
    whatsapp.ts             WhatsApp Cloud API + honest logging + wa.me links
    receipt-pdf.ts          PDF receipt generation (pdf-lib)
    validation.ts           zod schemas
    status.ts, format.ts, url.ts, utils.ts, action-state.ts, types.ts
  assets/fonts/             Fonts bundled for PDF receipts
supabase/migrations/        Canonical SQL schema for Supabase
scripts/                    gen-schema.mjs, test-schema.mjs
public/
  brand/                    Original uploaded logo, PhonePe QR, OG image, price-list reference
  assets/photos/            Stock placeholder photos (replace before launch)
data/                       Local database + uploads (git-ignored, created on first run)
```

---

## Known limitations

- **Manual payments only.** PhonePe QR is static; there is no automatic payment confirmation. An admin must verify every payment. Refunds are recorded in the system; the actual money transfer is done by the business via PhonePe/UPI.
- **WhatsApp Cloud API text messages** are limited by Meta's 24-hour customer-service window and require approved templates for proactive notifications. Until templates are added in `sendWhatsApp()`, use the wa.me links in the admin Notifications page.
- **Email notifications are not sent.** The `notifications` log is WhatsApp-focused; the business email field is for display/contact only.
- **Instagram embeds** depend on Instagram's embed script and on the posts being public; private accounts or removed posts will not render.
- **Upload size limits:** images up to 8 MB, videos up to 40 MB. For longer films, paste a hosted URL (YouTube, Vimeo, Instagram, etc.) in Admin → Portfolio.
- **Placeholder imagery:** the bundled stock photos are not the studio's work and must be replaced before launch.
- **Local mode** (PGlite + local uploads) is intended for development and single-process self-hosting only; use `DATABASE_URL` + Supabase Storage for serverless/production deployments.
