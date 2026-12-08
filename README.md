# ZIBA Order Taking — Gold & Diamonds Order Book

A single-page order book for ZIBA Gold & Diamonds: take jewellery orders with multiple items and photos, track status and payments, see KPI totals, and export clean PDF order slips (via jsPDF). The app is protected by a simple login password (default `1234`, changeable in the app).

## Tech
- Plain HTML, CSS and JavaScript in `public/index.html` — no build step
- jsPDF (loaded from cdnjs) for PDF slips
- Data, logo and password are saved in the browser's `localStorage`, so they live on the device/browser where they were entered
- Hosted on Netlify (`netlify.toml` publishes `public/`)

## Run locally
Open `public/index.html` in a browser, or run `netlify dev` from the project root.

## Possible next steps
- Move orders to Netlify Database so they sync across devices
- Replace the client-side password with real user accounts (Netlify Identity)
