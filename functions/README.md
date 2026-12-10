# SŌMA booking and payment API

The Vue website remains a static Render site. This folder contains the small serverless API required for secure Yoco checkout, booking storage, slot protection and verified payment confirmations.

## Architecture

- **Render Static Site:** serves the Vue frontend.
- **Cloudflare Worker:** creates Yoco checkout sessions, accepts signed webhooks and exposes a booking-status endpoint.
- **Cloudflare D1:** stores pending and confirmed bookings and de-duplicates webhook events.
- **Yoco Checkout API:** hosts the card payment page.
- **Optional Resend:** sends booking confirmation emails after a verified payment.

The browser never receives the Yoco secret key or webhook signing secret. Booking status checks use a random access token sent as an Authorization header, not as a URL parameter.

## 1. Create the D1 database

Install the Cloudflare Wrangler CLI (or use `npx wrangler`):

```bash
npx wrangler login
npx wrangler d1 create soma-spa-bookings
```

Copy the returned database ID into `functions/wrangler.toml` in place of `REPLACE-WITH-CLOUDFLARE-D1-DATABASE-ID`.

Apply the schema:

```bash
npx wrangler d1 migrations apply soma-spa-bookings --remote --config functions/wrangler.toml
```

## 2. Configure and deploy the Worker

Edit `functions/wrangler.toml`:

- Set `FRONTEND_ORIGIN` to the exact Render static-site origin (no trailing slash).
- Keep `DEPOSIT_PERCENT = "30"` or change it to the spa's approved deposit percentage. Set the same value in the Render variable `VITE_DEPOSIT_PERCENT` so the page shows the same amount.
- Set the database ID from step 1.
- Change `EMAIL_FROM` to a sender address on a domain verified with your email provider.

Add Yoco's test secret key as a Worker secret:

```bash
npx wrangler secret put YOCO_SECRET_KEY --config functions/wrangler.toml
```

Deploy:

```bash
npx wrangler deploy --config functions/wrangler.toml
```

Copy the Worker URL, for example `https://soma-spa-api.<your-account>.workers.dev`.

## 3. Register the Yoco webhook

In the Yoco developer / e-Commerce integration area, create or copy a **test-mode** secret key. Register the webhook once the Worker has been deployed:

**Windows PowerShell**

```powershell
$env:YOCO_SECRET_KEY = "sk_test_your_key"
$env:YOCO_WEBHOOK_URL = "https://YOUR-WORKER-URL/api/webhooks/yoco"
node functions/scripts/register-yoco-webhook.mjs
```

**macOS / Linux**

```bash
YOCO_SECRET_KEY="sk_test_your_key" \
YOCO_WEBHOOK_URL="https://YOUR-WORKER-URL/api/webhooks/yoco" \
node functions/scripts/register-yoco-webhook.mjs
```

The registration response includes a webhook signing secret. It is shown only once. Save it immediately:

```bash
npx wrangler secret put YOCO_WEBHOOK_SECRET --config functions/wrangler.toml
```

Paste the returned `whsec_...` value when prompted. Do not commit it to Git.

## 4. Connect the static frontend

In the Render Static Site environment settings, add:

- Key: `VITE_API_BASE_URL`
- Value: your Worker origin, e.g. `https://soma-spa-api.<your-account>.workers.dev`
- Key: `VITE_DEPOSIT_PERCENT`
- Value: `30` (or the same approved percentage configured in the Worker)

Trigger a new static-site deploy so Vite includes the API URL in the build.

## 5. Optional confirmation emails

The booking status is confirmed in D1 as soon as a signed Yoco payment notification has been verified against Yoco's checkout record. For customer and spa-owner email notices, create a Resend account, verify a sender domain and set:

```bash
npx wrangler secret put RESEND_API_KEY --config functions/wrangler.toml
npx wrangler secret put ADMIN_EMAIL --config functions/wrangler.toml
```

Set `EMAIL_FROM` in `wrangler.toml` to the verified sender. Email delivery is best-effort; it does not change the persisted booking status.

## Payment behaviour

- The customer can choose a **30% deposit** or **full payment**.
- The amount is calculated from the server-side treatment catalogue. The browser cannot change prices.
- A pending booking temporarily reserves the time while the Yoco checkout is open.
- Booking intervals are checked for overlaps, including longer spa packages.
- Only a signature-verified `payment.succeeded` webhook plus a successful Yoco checkout lookup confirms the booking.
- The success redirect alone never confirms payment.
- Yoco webhook retries are de-duplicated.
- A payment arriving after the slot was released is flagged for manual follow-up rather than silently double-booking the slot.

## Current sample business settings

The treatment prices, package prices, durations, opening hours (09:00–18:00) and 30% deposit are sample settings. Confirm the actual spa menu, appointment lengths, deposit policy, opening hours, cancellation policy and business details before accepting real payments.

## Privacy and operational notes

The API stores the name, email address, selected treatment, appointment time and payment status needed to manage a booking. Publish a privacy notice and booking / cancellation terms appropriate for the business before collecting real customer details. Restrict access to Cloudflare and Yoco dashboards to authorised staff only.
