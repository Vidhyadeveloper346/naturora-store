# NATURORA

A responsive React + Vite storefront and Express API for a sample Tamil Nadu cooking-oil brand. The included product prices and contact details are illustrative placeholders; replace them with verified company information before publishing.

## Requirements

- Node.js 22.5 or later (uses Node's built-in `node:sqlite`)
- npm

## Run locally

```powershell
# If Node is installed but is not on this Windows session's PATH:
$env:PATH = 'C:\Program Files\nodejs;' + $env:PATH

npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173). Vite serves the React app and proxies `/api` requests to the Express API on port `3001`.

## Production build

```powershell
npm run build
$env:NODE_ENV = "production"
npm start
```

The Express server serves the built app and API together on port `3001`. Set `PORT` to choose another port. SQLite creates `data/naturora.sqlite` and seeds the six sample products on first run.

## Deploy a demo

The included `render.yaml` can be used to deploy the frontend and API together on Render:

1. Push this project to a GitHub repository.
2. In Render, create a new Blueprint and connect that repository.
3. Render reads `render.yaml`, builds the app, and provides a public URL when deployment succeeds.

This Blueprint uses Render's free web-service plan, whose filesystem is temporary. SQLite data, including submitted order enquiries, can be lost when the service restarts or redeploys. Use persistent storage or a managed database before relying on order records.

## Orders and payments

Product and order data are stored in SQLite. Orders are validated on the server, and totals are calculated from the database product prices (not from client-submitted prices). Cash on Delivery is saved as an order enquiry. The optional payment preview is explicitly a demo: it collects no payment details, takes no money, and is not connected to a payment provider.

## Editable placeholders

- Update the contact values in `src/content.js`.
- Update product descriptions, prices, and sample catalogue in `server/index.js`.
- The website identifies all sample prices as illustrative and makes no unverified certification, production-method, health, or company-history claims.

Product and process photography is loaded from Unsplash. An internet connection is needed to display the hosted photographs and web fonts.
