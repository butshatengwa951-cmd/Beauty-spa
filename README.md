# OFFSCRIPT Beauty Club

An editorial-style beauty and wellness landing page built with Vue 3, TypeScript and Vite. Designed to deploy as a **Render Static Site** — no Node web service or backend deployment is required for the frontend.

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

Create a new **Static Site** in Render and connect this repository.

- **Branch:** `main`
- **Build command:** `npm install && npm run build`
- **Publish directory:** `dist`

Alternatively, use the included `render.yaml` Blueprint. Render builds the site and serves the generated files from its CDN.

## Current demo content

The OFFSCRIPT name, sample treatment names/prices, imagery and review text are creative placeholders. Replace them with the actual salon's brand, service menu, pricing, location, contact information and verified customer reviews before launch.

The appointment form currently provides a client-side preview only. It does not send, store or confirm bookings. A static site can connect to a third-party booking platform or a hosted form service without requiring a backend service on Render.

## Payments without deploying a backend

For a simple launch, use a hosted checkout or payment link from a payment provider and link to it from the site. For example, Yoco offers payment links for collecting appointment deposits. A custom checkout flow that creates payment sessions and verifies payment notifications securely requires server-side logic; never put secret API keys in frontend code.

## Tech

- Vue 3
- TypeScript
- Vite
- lucide-vue-next
- CSS
