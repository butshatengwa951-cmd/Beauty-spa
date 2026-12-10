# SŌMA Beauty Spa

An editorial-style beauty spa website built with Vue 3, TypeScript and Vite. Designed to deploy as a **Render Static Site** — no backend service or Node web service is required to serve the frontend.

## Run locally

```bash
npm install
npm run dev
```

## Production build

```bash
npm run build
npm run preview
```

Vite writes the production site to `dist/`.

## Deploy to Render

Create a new **Static Site** in Render and connect this repository:

- **Branch:** `main`
- **Build command:** `npm install && npm run build`
- **Publish directory:** `dist`

Alternatively, use the included `render.yaml` Blueprint. Render builds the site and serves the generated files as static assets.

## Before publishing for a real spa

The SŌMA name and identity are a creative working concept. Replace them with the spa's approved business name, logo and brand assets if different. Also replace the sample treatment menu, package inclusions, prices, imagery, contact/location details and sample testimonial copy with accurate business information. The sample prices are placeholders, not an advertised price list.

The booking form currently validates fields and displays an on-page enquiry preview only. It does not transmit or store personal details and does not confirm appointments. Connect a booking platform or static-friendly form service (for example, a hosted form endpoint) before collecting real enquiries.

## Payments without a backend deployment

A static website can link to a payment provider's hosted payment page or payment link for deposits and payments. A custom payment flow that creates checkout sessions or securely verifies payment notifications needs trusted server-side logic; do not put secret payment API keys in frontend code.

## Tech stack

- Vue 3
- TypeScript
- Vite
- lucide-vue-next
- CSS
