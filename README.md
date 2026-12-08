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

Ampere is a mobile-first EV charging platform built around one journey: **find a compatible charger, reserve a bay, and complete a charging visit.** Drivers explore nearby sites and plan longer trips; hosts share chargers and manage requests; operations reviews listings; the jury console demonstrates the booking workflow.

The implementation combines a React PWA, a Node.js API, PostgreSQL-backed bookings, and optional AI-assisted trip planning. Ask Ampere turns a natural-language request into route and battery preferences for the driver to review, while deterministic planning logic calculates the charging itinerary.

Community listings and accounts are synthetic. Payments, refunds, metering, receipts, and payouts are simulated. The public-charger directory uses a bundled Open Charge Map snapshot with OSRM road-distance evidence; these directory entries cannot be reserved through Ampere.

## Portals and features

| Role | What to try |
| --- | --- |
| **Driver** · Aarav or Kabir | Set a vehicle and battery level, discover compatible chargers, reserve a bay, track visits, view receipts, and explore trip-planning tools. |
| **Host** · Rohan or Meera | Submit listings, manage schedules and blocked times, accept or decline requests, check arrival codes, run demo sessions, and review illustrative earnings. |
| **Operations** · Ops admin | Review listing checks, activate or reject sites, suspend listings, and inspect the audit trail. |
| **Jury** · Jury panel | Use `TICKET` to search and request a booking, then the printed `READY` command to confirm it through the same services used by the app. |

### Driver workflows

- **Discover** — Explore map and list views filtered by connector, site type, approval, availability, and estimated driving range. Nearby search expands with the battery level while the vehicle's calculated road budget remains a hard limit. Discovery uses a fixed MIT-WPU, Pune demo origin.
- **Reserve and charge** — Review access and cable arrangements, choose a bay and time, request host confirmation, and complete demo checkout. Follow departure, arrival-code check-in, charging, and completion. Expiry rules release unconfirmed or unpaid holds.
- **Bookings and receipts** — Track upcoming and completed visits, receive live booking updates, and inspect session summaries. Booking history is reconstructed from append-only events; the seeded receipt `AMP-DEMO02` illustrates a ₹132 transaction.
- **Ask Ampere** — Describe a supported trip, such as “Pune to Mumbai, arrive with 20%.” The AI service extracts the route and battery targets; the driver reviews and edits them before applying the plan. Ambiguous requests ask for clarification, and manual controls remain available when AI is unavailable.

### Tools in Profile

- **Trip planner and saved stations** — Compare Fastest and EV-reliable options across seven sample corridors. Adjust departure battery, minimum arrival target, and driving conditions; inspect coverage gaps, charging stops, and estimated charging time. Save a plan on the device or preview it in Google Maps. The planner uses a 10% stop reserve and an 80% charging cap; highway stops are illustrative and cannot be reserved.
- **Vehicle profiles** — Choose a vehicle and battery variant, set the current battery and charge target, and inspect connector and planning assumptions. Selected Nexon EV and XUV400 variants include manufacturer-source links for pack size and connector evidence. Usable energy, consumption, and charge power remain demo estimates.
- **Savings and driving journal** — Compare EV and fuel costs with editable assumptions, then record drives in a device-local journal.
- **Society hub and solar badges** — Browse area-specific charging circles, save stations, open booking options, and keep community notes. Posts and solar information are illustrative; notes, memberships, and reactions stay on the device.
- **Connections and fleet planning** — Explore simulated vehicle connections, sample fleet vehicles, and saved charging drafts. These are demo tools rather than live manufacturer or fleet integrations.

## Architecture

Ampere has three main parts: **the mobile experience, the application services, and the data layer.** AI interprets trip preferences; the booking engine and trip planner enforce the rules.

| Layer | Responsibility |
| --- | --- |
| **Web experience** | React 19, TypeScript, React Router, and Tailwind CSS power the charging PWA at `/app/`. Vite, GSAP, and Lenis build the landing page at `/`; Workbox provides the installable app shell. |
| **API and access** | Node.js and Hono serve the web app, HTTP endpoints, and actor-scoped snapshots. Signed, expiring tab tokens identify the selected demo account. |
| **Booking services** | Shared domain logic handles discovery, compatibility, availability, quotes, holds, arrival codes, and visit transitions. A background worker expires abandoned holds. |
| **Persistence and realtime** | PostgreSQL stores append-only booking events, the application state, and overlap-protected bay holds. Writes commit before successful replies; server-sent events keep eligible driver and host sessions updated. |
| **AI and trip planning** | A server-side OpenAI Responses integration extracts supported route and battery preferences using a validated schema. After driver review, TypeScript planning logic calculates feasible stops, energy, arrival battery, and charging time. |
| **Maps and external data** | Leaflet / React Leaflet displays OpenStreetMap data. Open Charge Map supplies the public-charger snapshot; OSRM provides road evidence or map geometry; Google Maps opens the itinerary preview. |

```mermaid
flowchart TB
  App["Mobile PWA<br/>Driver · Host · Operations · Jury"]
  API["Application API<br/>Sessions and access control"]
  Booking["Booking engine<br/>Availability and charging visits"]
  DB[("PostgreSQL<br/>Events · State · Bay holds")]
  AI["Ask Ampere<br/>Trip request interpretation"]
  OpenAI["OpenAI Responses"]
  Review["Driver review<br/>Route and battery targets"]
  Planner["Trip planner<br/>Stops, energy and arrival"]
  Maps["Maps and directions<br/>Leaflet · OSRM · Google Maps"]

  App --> API
  API --> Booking
  Booking <--> DB
  Booking -.->|Live updates| App
  API --> AI
  AI <--> OpenAI
  AI --> Review
  Review --> Planner
  Planner --> Maps

  classDef experience fill:#edf2ff,stroke:#6b83ce,color:#22335d
  classDef service fill:#f3f4f6,stroke:#9ba3af,color:#263244
  classDef data fill:#edf7f1,stroke:#77a38a,color:#244c37
  class App,Review,Planner,Maps experience
  class API,Booking,AI,OpenAI service
  class DB data
```

**Booking flow:** a request passes the shared domain checks, commits to PostgreSQL, and then returns a response and live updates. `booking_events` preserves the history; `app_state` stores the remaining demo document; `resource_holds` prevents overlapping holds. Startup and failed-write recovery restore the in-memory engine from PostgreSQL. The service runs as one instance.

**AI flow:** the driver describes a trip, reviews the extracted preferences, and applies them to the planner. The model does not calculate the battery budget or create bookings. Manual controls feed the same planner. Requests have input validation, rate limits, and an eight-second provider timeout; the OpenAI request uses `store: false` and credentials remain server-side.

**Local demo mode:** the same booking rules can run in the browser using local storage, Web Locks, and BroadcastChannel. The server-backed build replaces these local modules with HTTP adapters at build time. Cached app assets support installation, but server-backed bookings and AI requests still need connectivity.

## Folder overview

| Path | Contents |
| --- | --- |
| `src/`, `public/`, `index.html`, `vite.config.js` | Landing page, animation, static assets, and combined landing/PWA build integration |
| `frontend/src/pages/`, `frontend/src/components/`, `frontend/src/app/` | Portal screens, mobile UI, session hooks, and data hooks |
| `frontend/src/domain/`, `frontend/src/server/` | Vehicle catalogue, calculations, booking events, discovery, availability, and shared service rules |
| `frontend/src/features/` | Trip planning, saved stations, savings, driving journal, society hub, connections, and fleet tools |
| `backend/src/`, `backend/client/`, `backend/web/` | API, authentication, snapshots, persistence, realtime, HTTP adapters, and build configuration |
| `backend/db/`, `backend/data/`, `backend/src/seed/` | PostgreSQL migrations, public-charger snapshot, import, and seeding |
| `frontend/tests/`, `backend/test/`, `.github/workflows/` | App and server tests, build checks, and scheduled health checks |
| `assets/readme/` | Project showcase images |

## Render deployment

The [live website](https://ampere-stochastic.onrender.com/) serves the landing page, charging app, and API from one origin.

| Route | Purpose |
| --- | --- |
| `/` | Product landing page |
| `/app/` | Charging PWA |
| `/app/?demo=driver` | Start as Aarav |
| `/app/signin` | Choose a demo account |
| `/app/jury` | TICKET / READY console |
| `/app/trip-planner` | Trip-planning workspace |
| `/healthz` | Service health and PostgreSQL connectivity |

Use a **Render Node Web Service** with PostgreSQL. Run the following commands from the repository root:

| Setting | Value |
| --- | --- |
| Root Directory | Repository root (leave blank) |
| Build Command | `npm ci --include=dev && npm ci --prefix frontend --include=dev && npm ci --prefix backend --include=dev && npm run build:web --prefix backend` |
| Start Command | `npm start --prefix backend` |
| Health Check Path | `/healthz` |
| Instances | **One** |

Set `DATABASE_URL` and a stable `TOKEN_SECRET` in Render's environment settings. Select a supported Node version; CI uses Node 26. The server binds to `0.0.0.0` and uses Render's `PORT`. `WEB_DIR` optionally changes the built asset directory, which defaults to `dist/`.

For an AI-enabled build, configure server-side `OPENAI_API_KEY` and optionally `OPENAI_MODEL` (implementation default: `gpt-4.1-mini`). The build must include the trip interpretation endpoint; adding a key alone does not install the integration. Missing provider configuration leaves manual planning available.

`build:web` produces the network-backed PWA; root `npm run build` produces the browser-only demo. Include dev dependencies during installation because Vite, TypeScript, and the `tsx` launcher are needed. When the app and API share an origin, leave `VITE_AMPERE_API_URL` unset. For separate origins, set that public URL at build time and allow the web origin through `CORS_ORIGIN`. Keep all credentials in server environment variables.

See Render's [web service configuration](https://render.com/docs/web-services) and [Node version settings](https://render.com/docs/node-version).

## Run locally

Use Node.js **22.12+** and npm; CI uses Node 26. Server-backed mode requires PostgreSQL **15+** with permission to install `btree_gist`.

```bash
git clone https://github.com/Soham-commits/Ampere.git
cd Ampere
npm ci --include=dev
npm ci --prefix frontend --include=dev
```

### Browser demo

```bash
npm run dev
```

Open the [landing page](http://localhost:5173/) or [start as Aarav](http://localhost:5173/app/?demo=driver). This mode needs no database or provider credentials and shares demo state between tabs of the same browser. To try a host, open `/app/signin` in another tab and choose Rohan. Natural-language trip requests require the server-backed app with the AI service included.

### PostgreSQL-backed demo

```bash
createdb ampere
cd backend
npm ci --include=dev
cp example.env .env
```

Set the database URI and a generated signing key in `backend/.env`. Generate a key with `openssl rand -hex 32`.

```dotenv
DATABASE_URL=postgres://localhost:5432/ampere
TOKEN_SECRET=replace_with_a_generated_signing_key
PORT=8787
```

For an AI-enabled build, add:

```dotenv
OPENAI_API_KEY=replace_with_your_server_side_key
OPENAI_MODEL=gpt-4.1-mini
```

Build and start from `backend/`:

```bash
npm run build:web
node --env-file=.env --import tsx src/main.ts
```

The explicit `--env-file` argument loads the local configuration. On Render, environment variables come from the dashboard. Provider credentials never belong in `VITE_` variables.

The first start migrates and seeds an empty database; subsequent starts restore saved state and booking history. Open the [server-backed app](http://localhost:8787/app/) or [jury console](http://localhost:8787/app/jury). Phones on the same Wi-Fi can use the network URL printed at startup.

| Optional setting | Purpose |
| --- | --- |
| `OPENAI_API_KEY`, `OPENAI_MODEL` | Configure the trip interpretation service when included in the build. |
| `CORS_ORIGIN`, `VITE_AMPERE_API_URL` | Connect separately hosted web and API services. |
| `AMPERE_DEV_API` | Change the local API proxy target for `npm run dev:web`; default `http://localhost:8787`. |
| `OCM_API_KEY`, `IMPORT_RADIUS_KM`, `OSRM_URL` | Refresh the bundled public-charger directory with `npm run import:chargers`. |
| `WEB_DIR` | Serve web assets from a different directory. |

For a booking walkthrough, select Jury panel and run `TICKET|Tata Nexon EV|4|18.5362|73.8939|CCS2`, then follow the returned `READY` command. In an AI-enabled app, open Trip planner → Ask Ampere, describe the trip, review the preferences, and apply the plan. Planning does not automatically create a booking.

## Checks

After installing the package dependencies, run these commands from the repository root:

```bash
npm test --prefix frontend
npm run build
npm run typecheck --prefix backend
```

Validate the server-backed bundle with `npm run build:web --prefix backend`. Integration tests require a disposable PostgreSQL database and reset its fixtures:

```bash
createdb ampere_test
npm test --prefix backend
```

`TEST_DATABASE_URL` overrides the default `ampere_test` connection. Do not point tests at the deployed database.

The trip-planning implementation includes tests for route comparison, charging calculations, and Google Maps waypoints. Its AI interpreter tests cover structured extraction, validation, provider availability, rate limiting, and failure handling with mocked model responses. When the interpreter module is included, run its isolated test from `backend/`:

```bash
npx vitest run test/tripInterpretation.test.ts
```

GitHub checks app tests and the combined browser build. A scheduled health check also monitors the live `/healthz` response. See the [backend guide](backend/README.md) for database checks, local reset, and hot reload.

## Demo boundaries

- **Preview coverage:** the hosted preview demonstrates the core charging journey. AI-assisted planning and the enhanced route tools require a build that includes those integrations; the preview may not expose the complete implementation described here.
- **Accounts and transactions:** accounts are selectable demo identities. Listings, payments, refunds, metering, receipts, and payouts are simulated.
- **Charger evidence:** directory records are a snapshot, not a live availability feed. Highway markers are sample corridor locations, not verified station entrances, and cannot be reserved.
- **AI and planning:** AI extracts preferences for review; deterministic rules calculate the itinerary. Route distances, times, and coverage are seeded estimates. EV-reliable describes smaller gaps in the sample charger set, not a guarantee of access or availability.
- **Vehicle assumptions:** manufacturer references cover selected pack and connector fields. Usable energy, consumption, charging time, solar information, and savings retain demo assumptions.
- **Storage and operation:** saved plans, community notes, journals, and fleet drafts stay on the device. Server-backed bookings live in PostgreSQL. Clock/reset controls affect connected devices; the service runs as one instance.

## Team

Team Stochastic · Harsh Gidwani, Soham Nigam, Samarth Bolkotgi, and Aryan More.

[Product solution document](Ampere_Solution_Document.md) · [Charging app guide](frontend/README.md) · [Backend guide](backend/README.md)
