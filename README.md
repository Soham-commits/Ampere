<h1 align="center">Ampere</h1>

<p align="center">
  <strong>Find a charger your EV can reach, use, and book.</strong><br>
  EV charging, shared. Designed for drivers on the move.
</p>

<p align="center">
  <a href="https://ampere-stochastic.onrender.com/">
    <img src="assets/readme/ampere-desktop-mockup.png" width="100%" alt="Ampere website displayed in a MacBook Pro mockup, with the mobile EV charging app on its landing page">
  </a>
</p>

> [!TIP]
> **Made for mobile. Best explored in portrait.** 📱
>
> Open the [live website](https://ampere-stochastic.onrender.com/) on your phone for the intended experience. On desktop, switch your browser’s developer tools to a **mobile viewport** before exploring the app.

<p align="center">
  <img src="assets/phone_4.png" width="25%" alt="Ampere Driver Profile showing vehicle details, battery level, range budget, and charge target">
  <img src="assets/readme/ampere-home.webp" width="28%" alt="Ampere Home with a map preview, reachable chargers, and battery and range controls">
  <img src="assets/readme/ampere-bookings.webp" width="28%" alt="Ampere Bookings showing an upcoming reservation and its time, planned energy, and price">
</p>

<p align="center"><em>Mobile demo mockups · Driver Profile, Home, and Bookings with sample data</em></p>

## Overview

Ampere is a mobile-first EV charging demo for Pune. Drivers find reachable, connector-compatible community chargers, request a time slot, receive host confirmation, and follow a simulated charging visit through checkout, arrival, charging, and receipt. Hosts manage bays and availability; operations reviews listings; the jury console exercises the same booking services through text commands.

The repository currently has two relevant implementations:

| Version | Branch | What it contains |
| --- | --- | --- |
| **Deployed demo** | [`deploy/render-ampere`](https://github.com/Soham-commits/Ampere/tree/deploy/render-ampere) · `9017f18` | Render-hosted landing page, charging PWA, Hono API, PostgreSQL persistence, cross-device updates, and the original manual trip planner. |
| **AI and trip-planning update** | [`feat/ampere-trip-planning`](https://github.com/Soham-commits/Ampere/tree/feat/ampere-trip-planning) · `84a2598` | Ask Ampere, route comparison, arrival-battery targets, expanded vehicle profiles, and updated driver tools. These changes are separate from the deployment branch. |

Unless marked **AI branch**, the features below describe the deployed implementation. Community listings and accounts are synthetic; payments, refunds, metering, receipts, and payouts remain simulated. The backend also includes an Open Charge Map public-charger snapshot with OSRM road-distance evidence. Those directory entries appear in the search API and jury console; they are not bookable through Ampere.

## Portals and features

| Role | What to try |
| --- | --- |
| **Driver** · Aarav or Kabir | Set a vehicle and battery level, browse reachable chargers, request a bay, complete demo checkout, use an arrival code, and view bookings and receipts. The **AI branch** adds natural-language trip requests and improved route planning. |
| **Host** · Rohan or Meera | Create and submit listings; set schedules, blocked times, and resource status; accept or decline requests; check arrival codes; run simulated sessions; and review illustrative earnings. |
| **Operations** · Ops admin | Review listing checks, request changes through check outcomes, activate, reject, or suspend sites, and inspect the audit trail. |
| **Jury** · Jury panel | Run `TICKET` to search and request a demo booking, then the printed `READY` command to confirm it through the same booking services used by the app. |

### Driver workflows

- **Discover** — Home, Stations, and quotes share the fixed MIT-WPU, Pune demo origin. Nearby search expands by 1 km per battery percentage point while the vehicle's calculated road budget remains a separate hard limit. Connector, site type, approval, bookability, and resource status further restrict results. Map and list views share the search result set.
- **Reserve and charge** — Review the site and cable arrangements, select a physical bay and available time, get a quote, and request host approval. Complete simulated checkout, mark departure, retrieve an arrival code, and let the host check in and start the session. Expiry rules release unconfirmed or unpaid holds. Charging completion produces a visit summary and receipt.
- **Bookings and receipts** — Booking state is derived from append-only events, with live alerts for relevant updates. Drivers can inspect upcoming and past visits; hosts see their own site's requests. The seeded receipt `AMP-DEMO02` illustrates a ₹132 transaction breakdown.
- **Ask Ampere · AI branch** — In the trip planner, enter a request such as “Pune to Mumbai, arrive with 20%.” The backend extracts a supported corridor and optional departure/arrival battery percentages using the OpenAI Responses API. The driver reviews and edits those values before selecting **Apply trip**. Unsupported or ambiguous requests ask for clarification; missing configuration or provider failures leave manual planning available.

### Tools in Profile

- **Trip planner and saved stations** — The deployed planner uses seeded highway routes, sample charging stops, a departure-battery control, an itinerary map, a Google Maps handoff, and device-local plan/station saves. These highway stops cannot be reserved. The **AI branch** adds seven directional corridors, Fastest versus EV-reliable comparisons, longest-gap and coverage warnings, a minimum arrival target, driving-condition presets, and a fewest-stop feasible itinerary. It keeps a 10% stop reserve, caps planned charging at 80%, and estimates time from the lesser of vehicle and charger power. Long Google Maps handoffs are split into sections with at most three intermediate waypoints each.
- **Vehicle profiles · AI branch** — The vehicle screen reads a versioned catalogue delivered in the server snapshot. It adds Nexon EV and XUV400 battery variants with manufacturer-source links for pack size and connector evidence. Usable energy, consumption, and charging power remain labelled demo planning assumptions. Battery and target controls also update discovery, station estimates, and savings tools.
- **Savings and driving journal** — Compare estimated EV and fuel costs with editable inputs, add driving-log entries, and keep the journal on the device. The **AI branch** refines those controls and uses the current vehicle profile consistently.
- **Society hub and solar badges** — Browse sample charging-community posts and illustrative solar information. The **AI branch** adds area-specific charging-circle lists, station saves, booking-option links, and expandable circle notes. Notes, memberships, and reactions remain device-local demo activity.
- **Connections and fleet planning** — Explore simulated vehicle connections and sample fleet vehicles, then save charging drafts. These are browser-local tools, not live manufacturer or fleet integrations.

## Architecture

| Layer | Stack and responsibility |
| --- | --- |
| Landing page and PWA | The repository-root Vite project builds the GSAP/Lenis landing page at `/` and the separate React 19, TypeScript, React Router, Tailwind CSS 4 app at `/app/`. `vite-plugin-pwa` / Workbox provides the installable app shell. |
| Build-time backend selection | `backend/web/vite.remote.config.mjs` replaces imports of `frontend/src/server/*` with matching `backend/client/*` adapters. The backend build fails if an in-browser server module leaks into the client bundle. Root `npm run build` retains the browser simulation; `backend`'s `build:web` produces the server-backed app. |
| Browser-only mode | The shared booking services run locally with `localStorage`, Web Locks, and BroadcastChannel. Tabs of one browser share demo state; different devices do not. Ask Ampere returns `AI_UNAVAILABLE` in this mode. |
| HTTP API and identity | Node.js, Hono, and `@hono/node-server` serve the web files and `/api/session`, `/api/rpc/:method`, `/api/console`, `/api/snapshot`, and `/api/stream`. HMAC-signed, expiring per-tab demo tokens identify the actor. Snapshots project only the actor's permitted data and anonymous occupied intervals. |
| Shared booking engine | `backend/src/engine.ts` reuses `frontend/src/server/*` and domain rules for range, connectors, quotes, holds, lifecycle transitions, arrival codes, and jury commands. One in-memory engine runs per server; an expiry worker runs every two seconds. |
| Persistence and realtime | A serialized write-through queue commits booking events and the demo document to PostgreSQL before a successful mutation reply. `booking_events` is append-only with contiguous per-booking sequences; `app_state` stores the remaining document; `resource_holds` is an event-derived projection with a no-overlap exclusion constraint. After commit, filtered SSE notices update eligible clients and refresh their read replicas. Startup and persistence-error recovery reload state from PostgreSQL. |
| Maps and charger evidence | Leaflet / React Leaflet displays OpenStreetMap data. The deployment branch uses OSM France HOT discovery tiles; the AI branch uses the standard OSM tile endpoint. Public directory records come from the bundled Open Charge Map snapshot with stored OSRM road distances. Discovery can optionally use the OSRM evidence provider. |
| AI request interpretation · AI branch | Authenticated drivers call `POST /api/trips/interpret`. A server-side `fetch` sends the request to OpenAI Responses with a strict JSON schema for `routeId`, `departureSoc`, and `arrivalSoc`; the response is validated against the supported corridor catalogue and percentage bounds. Keys stay on the server. |
| Trip planning · AI branch | After the driver's review, TypeScript planning functions compare seeded route alternatives and calculate stops, charge amounts, arrival state of charge, and estimated charging time. The map requests OSRM road geometry and falls back to a dashed connection if unavailable. Google Maps receives a route preview; neither the model nor OSRM supplies verified charger availability. |

```mermaid
flowchart TB
  Landing["Landing page /"] --> App["Charging PWA /app/"]
  App -->|Browser-only build| Local["Local services: storage, locks, channel"]
  App -->|Server-backed build| Client["HTTP adapters and per-actor read replica"]
  Client -->|Signed tab token| API["Hono API and account checks"]
  API --> Engine["Shared booking and discovery services"]
  Worker["Expiry worker"] --> Engine
  Engine --> Queue["Serialized write-through queue"]
  Queue --> Events[("PostgreSQL: booking_events")]
  Queue --> State[("PostgreSQL: app_state")]
  Events -->|Event projection| Holds[("PostgreSQL: resource_holds")]
  Events -.->|Replay on load or recovery| Engine
  Queue -->|After commit| SSE["Filtered SSE updates"]
  SSE --> Client
  Snapshot["Open Charge Map and stored OSRM evidence"] --> Engine

  subgraph AI["AI branch only: feat/ampere-trip-planning"]
    Ask["Ask Ampere request"] --> Interpret["Authenticated /api/trips/interpret"]
    Interpret --> OpenAI["OpenAI Responses: structured extraction"]
    OpenAI --> Review["Driver reviews route and battery targets"]
    Review --> Planner["Deterministic route and charging planner"]
    Planner --> Map["Leaflet itinerary and Google Maps handoff"]
    OSRM["Optional OSRM road geometry"] --> Map
  end
  App -.-> Ask
```

The live booking path is **request → shared domain checks → PostgreSQL commit → response and SSE update**. If a persistence write fails, the server restores its in-memory state from PostgreSQL rather than confirming an unsaved change. The browser-only build uses the same booking rules without network persistence. Installability and cached app assets do not make server-backed booking operations available offline.

The AI path is separate from booking. It interprets the driver's text; it does not select an unrestricted destination, invent chargers, reserve a bay, or charge a payment method. Requests are limited to 1–500 characters, five per driver and fifteen per process per minute, with an eight-second provider timeout. The model request uses `store: false`. The driver's approved inputs go to the deterministic planner, which can report that no feasible itinerary satisfies the battery target.

## Folder overview

| Path | Contents |
| --- | --- |
| `src/`, `public/`, `index.html`, `vite.config.js` | Animated landing page, assets, and combined landing/PWA development and build integration |
| `frontend/src/pages/`, `frontend/src/components/`, `frontend/src/app/` | Driver, host, operations, jury screens, shared mobile UI, and data/session hooks |
| `frontend/src/domain/`, `frontend/src/server/` | Vehicle catalogue, policy/calculations, booking events, discovery, availability, listing services, and browser simulation reused by the backend |
| `frontend/src/features/` | Trip planner, saved stations, savings/journal, society hub, connections, and fleet tools; the AI branch adds `trips/AskAmpere.tsx`, expanded `routes.ts`, and planner logic |
| `backend/src/`, `backend/client/`, `backend/web/` | Hono service, auth, actor-scoped snapshots, realtime/persistence, HTTP client adapters, and build-time module replacement |
| `backend/src/tripInterpretation.ts` · AI branch | OpenAI request/validation and the driver-only trip interpretation endpoint; this file is not on the deployment branch |
| `backend/db/`, `backend/data/`, `backend/src/seed/` | PostgreSQL migrations, public-charger snapshot, import and seed routines |
| `frontend/tests/`, `backend/test/`, `.github/workflows/` | Domain/flow/integration tests and GitHub checks; `main` also contains the scheduled live health-check workflow |
| `assets/readme/` | README showcase images; some of these assets are present on `main` and the deployment branch but not on the AI branch |

## Render deployment

[ampere-stochastic.onrender.com](https://ampere-stochastic.onrender.com/) is the deployed demo. The deployment source is **`deploy/render-ampere`**; the separate **`feat/ampere-trip-planning`** branch contains the AI update described above. Updating this README on `main` does not merge that feature or change the deployed server.

| Route | Purpose |
| --- | --- |
| `/` | Animated landing page |
| `/app/` | Charging PWA entry point |
| `/app/?demo=driver` | Start as Aarav, the seeded driver |
| `/app/signin` | Choose a driver, host, operations, or jury account |
| `/app/jury` | TICKET / READY console; select Jury panel at sign-in |
| `/app/trip-planner` | Manual trip planner in the deployed version; enhanced planner and Ask Ampere in the AI branch |
| `/healthz` | Service health and a PostgreSQL booking-events query |
| `/api/trips/interpret` · AI branch | Driver-authenticated POST endpoint; absent from the deployment branch |

To reproduce the server-backed deployment, configure a **Render Node Web Service** and PostgreSQL. The repository does not contain a Render Blueprint; these are repository-root setup commands, not a dump of private dashboard settings.

| Setting | Value |
| --- | --- |
| Branch | `deploy/render-ampere` for the current demo; use `feat/ampere-trip-planning` in a separate service to try the AI version |
| Root Directory | Repository root (leave blank) |
| Build Command | `npm ci --include=dev && npm ci --prefix frontend --include=dev && npm ci --prefix backend --include=dev && npm run build:web --prefix backend` |
| Start Command | `npm start --prefix backend` |
| Health Check Path | `/healthz` |
| Instances | **One**; in-memory engine state and AI request counters are process-local |

Set `DATABASE_URL` and a stable `TOKEN_SECRET` in Render's environment settings. Select a supported Node version explicitly; CI uses Node 26. The server binds to `0.0.0.0` and honors Render's `PORT`. `WEB_DIR` can override the built asset directory; its default points to the repository's `dist/`.

For an **AI-branch** deployment, additionally set server-side `OPENAI_API_KEY` and optionally `OPENAI_MODEL` (code default: `gpt-4.1-mini`). Without a key, the AI endpoint returns `AI_UNAVAILABLE`; the manual planner remains usable. Setting these variables on the current deployment branch does not add the missing AI code.

`build:web` builds the landing page and replaces `dist/app/` with the network-backed PWA. Root `npm run build` retains the browser simulation. The build tools and `tsx` launcher are dev dependencies, so the install commands explicitly include them. When app and API share an origin, leave `VITE_AMPERE_API_URL` unset and no extra CORS origin is required. For a split deployment, set that public API URL at build time and the allowed web origin in `CORS_ORIGIN`; credentials belong only in server environment variables.

See Render's [web service configuration](https://render.com/docs/web-services) and [Node version settings](https://render.com/docs/node-version).

## Run locally

Use Node.js **22.12+** and npm; CI uses Node 26. Server-backed mode also needs PostgreSQL **15+** with permission to install the migration's `btree_gist` extension.

```bash
git clone --branch deploy/render-ampere https://github.com/Soham-commits/Ampere.git
cd Ampere
npm ci --include=dev
npm ci --prefix frontend --include=dev
```

For the AI and trip-planning update, choose that branch before installing/building:

```bash
git switch feat/ampere-trip-planning
npm ci --include=dev
npm ci --prefix frontend --include=dev
```

### Browser demo

```bash
npm run dev
```

Open the [landing page](http://localhost:5173/) or [start as Aarav](http://localhost:5173/app/?demo=driver). The default browser demo requires no database or credentials and shares state between tabs of this browser. To try a host, open `/app/signin` in a second tab and select Rohan. On the AI branch, manual route comparison works in this mode, but **Ask Ampere requires the server-backed build**.

### PostgreSQL-backed demo

After selecting the desired branch:

```bash
createdb ampere
cd backend
npm ci --include=dev
cp example.env .env
```

Set the local connection URI and signing key in `backend/.env`; generate a signing key with `openssl rand -hex 32`. The connection below assumes PostgreSQL accepts your current local user.

```dotenv
DATABASE_URL=postgres://localhost:5432/ampere
TOKEN_SECRET=replace_with_a_generated_signing_key
PORT=8787
```

On the **AI branch only**, add these optional settings:

```dotenv
OPENAI_API_KEY=replace_with_your_server_side_key
OPENAI_MODEL=gpt-4.1-mini
```

Build and start from `backend/`:

```bash
npm run build:web
node --env-file=.env --import tsx src/main.ts
```

The deployment branch's `npm start` expects exported variables; it does not load `.env` automatically. The **AI branch** adds a loader for `backend/.env` without overriding existing environment variables, and can also read `OPENAI_API_KEY` from the root `.env`. The explicit `--env-file` command above works for both versions. Neither build exposes the provider key through a `VITE_` variable.

The first server start migrates and seeds an empty database; later starts replay booking history and load saved demo state. Open the [server-backed app](http://localhost:8787/app/) or [jury console](http://localhost:8787/app/jury). Phones on the same Wi-Fi can use the network URL printed by the server.

| Optional setting | When to use it |
| --- | --- |
| `OPENAI_API_KEY`, `OPENAI_MODEL` · AI branch | Enable natural-language trip interpretation on the server; the model name defaults to `gpt-4.1-mini`. |
| `CORS_ORIGIN`, `VITE_AMPERE_API_URL` | Separate web and API origins; set the API URL during the server-backed web build. |
| `AMPERE_DEV_API` | Override the local API proxy target for `npm run dev:web`; default `http://localhost:8787`. |
| `OCM_API_KEY`, `IMPORT_RADIUS_KM`, `OSRM_URL` | Refresh the public directory with `npm run import:chargers`; the committed snapshot needs no importer key at runtime. |
| `WEB_DIR` | Serve a different built landing/PWA directory. |

For a booking walkthrough, select Jury panel and run `TICKET|Tata Nexon EV|4|18.5362|73.8939|CCS2`, then follow the returned `READY` command. For the **AI branch**, sign in as a driver, open Trip planner → Ask Ampere, enter “Pune to Mumbai, arrive with 20%,” review the extracted fields, and apply them. No trip request automatically creates a booking.

## Checks

Install the relevant package dependencies first, then run these commands from the repository root:

```bash
npm test --prefix frontend
npm run build
npm run typecheck --prefix backend
```

For the server-backed bundle, run `npm run build:web --prefix backend`. Backend integration tests use a separate, disposable PostgreSQL database (`ampere_test` by default, or `TEST_DATABASE_URL`) and reset its fixtures:

```bash
createdb ampere_test
npm test --prefix backend
```

The **AI branch** adds frontend route-comparison, Google Maps waypoint, and charging-planner tests, plus `backend/test/tripInterpretation.test.ts` for structured extraction, validation, missing-provider fallback, rate limiting, and provider failures. The interpreter tests mock the provider rather than making paid model calls. Its isolated interpreter test can run without PostgreSQL:

```bash
cd backend
npx vitest run test/tripInterpretation.test.ts
```

GitHub's Checks workflow runs app tests and the combined browser build. `main` also has a scheduled workflow that checks the live `/healthz` response; it is not a substitute for backend tests or a guarantee of uptime. See the [backend guide](backend/README.md) for database checks, reset, and hot reload. Never use the deployed database as the integration-test database.

## Demo boundaries

- **Branch availability:** the deployed branch and AI branch are separate. Ask Ampere and the enhanced planner are source-verified on the AI branch, not claimed as deployed features.
- **Accounts and transactions:** demo accounts are selectable; signed tokens enforce the selected actor's ownership checks, not production identity verification. Listings and all payment, refund, metering, receipt, and payout values remain simulated.
- **Charger evidence:** the public directory is a snapshot, not a live network. Highway markers are sample corridor locations rather than verified station entrances; availability is unverified and those trip stops cannot be reserved.
- **AI scope:** the model extracts supported trip constraints for review. It does not perform battery calculations, verify charger access, operate a vehicle, or execute a booking. No provider key is required for manual planning.
- **Planning estimates:** route distances/times are seeded; live OSRM geometry and Google Maps directions may differ. EV-reliable means smaller gaps in the sample charger set, not guaranteed reliability. Manufacturer references cover selected pack/connector fields; usable energy, consumption, charging time, solar, and savings figures retain demo assumptions.
- **Storage and operation:** saved plans, community notes, journals, and fleet drafts stay on the device. Server-backed booking history lives in PostgreSQL. Shared clock/reset controls affect connected devices. Run one server instance; multi-instance coordination is not implemented.

## Team

Team Stochastic · Harsh Gidwani, Soham Nigam, Samarth Bolkotgi, and Aryan More.

[Product solution document](Ampere_Solution_Document.md) · [Charging app guide](frontend/README.md) · [Backend guide](backend/README.md)
