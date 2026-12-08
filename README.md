<h1 align="center">Ampere</h1>

<p align="center">
  <strong>Find a charger your EV can reach, use, and book.</strong><br>
  EV charging, shared. Designed for drivers on the move.
</p>

<p align="center">
  <img alt="React 19" src="https://img.shields.io/badge/React-19-087EA4?logo=react&amp;logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&amp;logoColor=white">
  <img alt="Vite" src="https://img.shields.io/badge/Vite-646CFF?logo=vite&amp;logoColor=white">
  <img alt="Leaflet" src="https://img.shields.io/badge/Leaflet-397F27?logo=leaflet&amp;logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&amp;logoColor=white">
</p>

<p align="center">
  <a href="https://ampere-stochastic.onrender.com/"><strong>Live&nbsp;Website&nbsp;↗</strong></a>
  &nbsp; · &nbsp;
  <a href="https://ampere-stochastic.onrender.com/app/?demo=driver"><strong>Try&nbsp;the&nbsp;Mobile&nbsp;Demo&nbsp;↗</strong></a>
  <br>
  <a href="https://ampere-stochastic.onrender.com/app/signin">Demo&nbsp;Accounts</a>
  &nbsp; · &nbsp;
  <a href="https://ampere-stochastic.onrender.com/app/jury">Jury&nbsp;Console</a>
</p>

<p align="center">
  <a href="https://ampere-stochastic.onrender.com/">
    <img src="assets/readme/ampere-desktop-mockup.png" width="100%" alt="Ampere website displayed in a MacBook Pro mockup, with the mobile EV charging app on its landing page">
  </a>
</p>

> [!TIP]
> **Made for mobile. Best explored in portrait.** 📱
>
> Open the [charging demo](https://ampere-stochastic.onrender.com/app/?demo=driver) on your phone for the intended experience. On desktop, switch your browser’s developer tools to a **mobile viewport** before exploring the app.

<p align="center">
  <img src="assets/phone_4.png" width="25%" alt="Ampere Driver Profile showing vehicle details, battery level, range budget, and charge target">
  <img src="assets/readme/ampere-home.webp" width="28%" alt="Ampere Home with a map preview, reachable chargers, and battery and range controls">
  <img src="assets/readme/ampere-bookings.webp" width="28%" alt="Ampere Bookings showing an upcoming reservation and its time, planned energy, and price">
</p>

<p align="center"><em>Mobile demo mockups · Driver Profile, Home, and Bookings with sample data</em></p>

## Overview

A map pin alone cannot tell an EV driver whether a charger is within range, fits their car, or can be reserved. Ampere is a deployed EV charging demo for Pune that filters chargers by an estimated road budget and plug compatibility, then lets drivers book a demo bay at a café, office, or residential site.

Community listings and accounts are synthetic. Checkout, refunds, charging measurements, receipts, and payouts use simulated values. The backend also ships a snapshot of real public chargers from Open Charge Map with OSRM road distances measured from the console's demo origin. Those directory entries appear in the jury console and search API. The driver's Stations screen shows bookable demo sites.

## Portals and features

| Role | What to try |
| --- | --- |
| **Driver** · Aarav or Kabir | Edit a vehicle profile and battery level, find a charger, reserve a bay, track bookings, and see visit summaries and receipts. |
| **Host** · Rohan or Meera | Submit and manage listings, configure schedules and blocked times, respond to booking requests, run demo charging sessions, and review illustrative earnings. |
| **Operations** · Ops admin | Review listing checks, request changes, activate or suspend listings, and inspect the audit trail. |
| **Jury** · Jury panel | Run `TICKET` to filter chargers and request a demo booking, then use the printed `READY` command to confirm it through the same booking services. |

### Driver workflows

- **Discover** — Search eligible sites in map or list view. The driver starts from a fixed MIT-WPU location in Pune and provides their battery level. Ampere filters by estimated road range, connector, listing approval, and charger status.
- **Reserve and charge** — Compare access and price, select a bay and time, confirm cable arrangements, then request host approval. Complete demo checkout, use an arrival code, and follow the session through charging and completion. Recent alerts distinguish booking and payment updates.
- **Bookings and receipts** — Manage upcoming reservations and open completed visit summaries. The seeded receipt `AMP-DEMO02` includes an illustrative ₹132 revenue breakdown.

### Tools in Profile

- **Trip planner and saved stations** — Compare sample highway routes using departure battery, view suggested charging stops and pins on a map, save a plan on the device, and bookmark stations.
- **Savings and driving journal** — Estimate EV versus fuel costs using editable assumptions and log drives.
- **Society hub and solar badges** — Browse or save apartment-charging learnings and see illustrative solar information on supported listings.
- **Connections and fleet planning** — Try simulated vehicle connections, inspect sample fleet vehicles, and save charging drafts. These tools use demo data and browser-local storage.

## Architecture

| Layer | Stack and responsibility |
| --- | --- |
| Landing page | Vite, GSAP, and Lenis serve the landing page at `/` and link to the charging app at `/app/`. |
| Web app | React 19, TypeScript, React Router, and Tailwind CSS 4. The installable PWA uses Workbox, Leaflet, and OpenStreetMap tiles. |
| Browser demo | The booking engine runs in the browser. Local storage persists demo state, Web Locks coordinate writes, and BroadcastChannel shares updates between tabs. |
| Server-backed demo | Node.js and Hono run the same booking engine behind HTTP APIs. Signed tab sessions identify the actor, and server-sent events sync bookings across devices. |
| Persistence | PostgreSQL stores append-only booking events and rejects overlapping charger holds. Replaying those events restores bookings after a server restart. |

```mermaid
flowchart LR
  Landing["Landing page"] --> App["Charging PWA"]
  App -->|Browser demo| Local["Local booking engine"]
  App -->|Server-backed demo| API["Hono API and booking engine"]
  API --> DB["PostgreSQL events and holds"]
  API -->|Booking updates| App
```

A booking request records an event and holds the slot. In server-backed mode, the API commits the event to PostgreSQL before replying and streams the update to eligible sessions. The server runs a single booking engine instance. The separate browser-only build works without PostgreSQL or API credentials. The deployed build requires the API for booking operations. Both builds use **Leaflet / React Leaflet** with OpenStreetMap data and **OSM France HOT tiles**; tiles require network access. Public map pins do not establish current availability or permission to charge.

## Folder overview

| Path | Contents |
| --- | --- |
| `src/` and `public/` | Landing page, animations, and static assets |
| `frontend/src/pages/` and `frontend/src/features/` | Portal screens and driver tools |
| `frontend/src/domain/` and `frontend/src/server/` | Booking, availability, discovery, and simulation logic shared with the backend |
| `backend/src/` and `backend/client/` | Hono API, realtime updates, persistence, and web client adapters |
| `backend/db/` and `backend/data/` | PostgreSQL migrations and the public charger snapshot |
| `assets/readme/` | README mockups |

## Render deployment

The Render deployment uses the **`deploy/render-ampere`** branch. It serves the landing page, charging PWA, and Hono API from one origin, with PostgreSQL-backed booking events and cross-device updates.

The live service is [ampere-stochastic.onrender.com](https://ampere-stochastic.onrender.com/). Its routes are:

| Route | Purpose |
| --- | --- |
| `/` | Animated product landing page |
| `/app/` | Charging PWA and demo account sign-in |
| `/app/?demo=driver` | Start as Aarav, the seeded driver |
| `/app/signin` | Choose a driver, host, operations, or jury account |
| `/app/jury` | TICKET / READY console; choose Jury panel at sign-in |
| `/healthz` | JSON health check that also queries PostgreSQL |

To reproduce this branch's server-backed deployment, use a **Render Node Web Service** with a PostgreSQL database and these repository-root commands. These are reproducible setup instructions; the repository does not contain a Render Blueprint.

| Setting | Value |
| --- | --- |
| Branch | `deploy/render-ampere` |
| Root Directory | Repository root (leave blank) |
| Build Command | `npm ci --include=dev && npm ci --prefix frontend --include=dev && npm ci --prefix backend --include=dev && npm run build:web --prefix backend` |
| Start Command | `npm start --prefix backend` |
| Health Check Path | `/healthz` |
| Instances | **One**; the booking engine keeps a write-through in-memory state |

Set `DATABASE_URL` to the database connection URI and `TOKEN_SECRET` to a stable, generated signing key in Render's environment settings. Never commit either value. Pin a supported Node version explicitly; CI currently uses Node 26. Render supports the `NODE_VERSION` environment variable. The server binds to `0.0.0.0` and uses Render's `PORT` when provided.

`build:web` writes the landing page to `dist/` and rebuilds `dist/app/` against the HTTP backend. A plain root `npm run build` produces the **browser-only** app instead, so it is not interchangeable with the deployment build. Build tools and the `tsx` start command are dev dependencies, which is why the install commands include them explicitly.

No `VITE_AMPERE_API_URL` or additional CORS origin is needed when the web app and API share this origin. If you split them, set the API URL **at build time** and add the web origin to `CORS_ORIGIN`. Only public configuration belongs in `VITE_` variables.

See Render's [web service configuration](https://render.com/docs/web-services) and [Node version settings](https://render.com/docs/node-version).

## Run locally

Use Node.js **22.12+** and npm (CI uses Node 26). The server-backed mode also requires PostgreSQL **15+**.

```bash
git clone --branch deploy/render-ampere --single-branch https://github.com/Soham-commits/Ampere.git
cd Ampere
npm ci --include=dev
npm ci --prefix frontend --include=dev
```

### Browser demo

```bash
npm run dev
```

Open the [landing page](http://localhost:5173/) or [start as Aarav](http://localhost:5173/app/?demo=driver). This mode requires no `.env`. To try driver and host together, open a second tab at `/app/signin` and select Rohan.

### PostgreSQL-backed demo

Create a local database and build the server-backed web app.

```bash
createdb ampere
cd backend
npm ci --include=dev
cp example.env .env
npm run build:web
```

Set the connection URI and a unique signing key in `backend/.env`. The URI below works for a local PostgreSQL instance that accepts your current user. Generate a key with `openssl rand -hex 32`.

```dotenv
DATABASE_URL=postgres://localhost:5432/ampere
TOKEN_SECRET=replace_with_a_generated_signing_key
PORT=8787
```

```bash
node --env-file=.env --import tsx src/main.ts
```

`npm start` reads exported environment variables; it does not automatically load `.env`. The command above loads the local file explicitly. On Render, the dashboard provides the environment variables.

The first start migrates and seeds the database. Open the [server-backed app](http://localhost:8787/app/) or the [jury console](http://localhost:8787/app/jury). Phones on the same Wi-Fi can use the network URL printed at startup.

| Optional setting | When to use it |
| --- | --- |
| `CORS_ORIGIN`, `VITE_AMPERE_API_URL` | Configure a separate web origin and API URL. Export the API URL when running `npm run build:web`. |
| `OCM_API_KEY` | Refresh the bundled charger snapshot with `npm run import:chargers`. Export your key before running the importer. `IMPORT_RADIUS_KM` and `OSRM_URL` customize the import. |

In the jury console, try `TICKET|Tata Nexon EV|4|18.5362|73.8939|CCS2` as **Jury panel**. Follow the printed `READY` command to confirm the demo request.

## Checks

From the repository root:

```bash
npm test --prefix frontend
npm run build
npm run typecheck --prefix backend
```

For the deployment build, use `npm run build:web --prefix backend`. Backend integration tests require a separate disposable PostgreSQL database (`ampere_test` by default, or `TEST_DATABASE_URL`); they reset fixtures. Never point them at the deployed database. See the [backend guide](backend/README.md) for those tests, local reset, and hot reload.

## Demo boundaries

- Demo accounts are selectable by anyone. Signed per-tab tokens enforce the selected actor's permissions; this is not production user authentication.
- Community listings, checkout, refunds, metering, receipts, and host payouts remain simulated even when booking events are stored in PostgreSQL.
- The public charger directory is a bundled snapshot, not a live availability feed, and those entries cannot be reserved.
- Trip planning uses sample routes and stops. Distances, energy budgets, charging estimates, and solar/savings figures are planning aids, not verified operating guarantees.
- Demo clock changes and resets affect the shared server state across devices. Run one server instance; horizontal scaling is not implemented.

## Team

Team Stochastic · Harsh Gidwani, Soham Nigam, Samarth Bolkotgi, and Aryan More.

[Product solution document](Ampere_Solution_Document.md) · [Charging app guide](frontend/README.md) · [Backend guide](backend/README.md)
