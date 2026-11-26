# Northlane

**A ground transportation site with a working quote and booking engine, not a brochure with a contact form.**

HTML and CSS for the site, ES modules in the browser, and Node handlers that run unchanged as Vercel
serverless functions. No dependencies and no build step.

![The Northlane home page](docs/screenshot.png)

A brand-led site for a premium transportation company: services, fleet, coverage and a three-step
booking flow that quotes live availability, backed by a small bookings API a dispatcher can work from.

## What it does

- **A quote engine** with distance, fare class, extras and availability rules in one place.
- **A three-step booking flow** with a live quote and real availability before the customer commits.
- **A dispatcher board** that reads and updates the same bookings API.
- **Service, fleet, about and contact pages**, with five deep-linked service sections and sample fares.
- **A working enquiry form** that validates and posts to the API.
- **A documented integration path**: `INTEGRATIONS.md` explains how to replace the demo engine with a
  real booking platform.

## Run it locally

```bash
npm start
```

Open <http://127.0.0.1:4319>.

## Verify

```bash
npm test
```

226 checks over pricing edge cases, the booking API contract, site structure and design tokens.

## How it is built

| Path | Purpose |
|---|---|
| `index.html`, `services.html`, `fleet.html` | Home, services and fleet |
| `booking.html` | Three-step booking flow with live quote and availability |
| `ops.html` | Dispatcher board over the bookings API |
| `about.html`, `contact.html` | Brand story and a working enquiry form |
| `api/*.js` | Vercel endpoints: quote, bookings, catalog, contact |
| `lib/pricing.js` | Distance, fare and availability rules, the single source of truth |
| `lib/store.js` | `/tmp` JSON store with seeded bookings and a provider seam |
| `lib/api.js` | Framework-free handlers used by the server, the functions and the tests |
| `tests/run.mjs` | Verification |
| `INTEGRATIONS.md` | Replacing the demo engine with a booking platform |

## What is simulated

The company, copy, prices, availability and reviews are illustrative. The store is a JSON file in
`/tmp` with seeded bookings, and payment is not connected.

## About this prototype

Built as a working prototype for a real brief, then published as part of a portfolio. It is
web-shaped for Vercel from the first commit: static files at the root, functions in `api/`,
`vercel.json` for clean URLs, and the local server excluded from the upload.
