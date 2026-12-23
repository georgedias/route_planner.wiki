# Endurance Route Planner – Architecture

## 1. High-Level Architecture

```mermaid
flowchart TB
 U[User] --> UI[Vue UI / Pinia]
 UI --> C[Route calculations / GPX and TCX import]
 UI --> M[MapLibre / OSM tiles]
 UI --> W[Workspace repository]
 W --> G[(Guest browser storage)]
 W --> A[(Account browser storage)]
 UI --> API[NestJS API / rate limiter]
 API --> R[Ride with GPS OAuth and routes]
 API --> O[Traditional and Enhanced Overpass discovery]
 UI --> AC[Auto Compute Web Worker]
 AC --> GEO[Versioned geographic and clock data]
 API --> ORS[HeiGIT cycling routing]
 UI -. Optional production beacon .-> CF[Cloudflare Web Analytics]
 API --> H[Health endpoint]
 H -. Optional TypeORM .-> D[(PostgreSQL / PostGIS)]
 S[Shared TypeScript models] --> UI
 S --> API
```
[![Architecture diagram of georgedias/route_planner](https://gitdiagram.com/georgedias/route_planner/diagram.png)](https://gitdiagram.com/georgedias/route_planner?utm_source=readme&utm_medium=picture)


[![Architecture diagram](https://gitdiagram.com/diagram-badge.svg)](https://gitdiagram.com/georgedias/route_planner?utm_source=readme&utm_medium=badge)



Core calculations and persistence remain frontend responsibilities. The API is not a cloud route repository. Shared models, canonical km/km/h units, separation of concerns and local-first planning remain architectural principles.

### Auto Compute & POI Discovery

<img width="2712" height="1218" alt="image" src="https://github.com/user-attachments/assets/8954c879-322f-4d41-9879-0819ccf42fd1" />

## Auto Compute

<img width="806" height="462" alt="image" src="https://github.com/user-attachments/assets/8261646b-9db8-4f0c-a377-4e7956cff4ef" />

### Computation execution architecture
The orchestration layer automatically selects the appropriate optimization engine based on the configured rider and checkpoint constraints.

Configuration | Engine
-- | --
Standard speed and rest constraints | Static
Automatic nighttime pacing | Dynamic
Fixed nighttime pacing | Dynamic
Elevation-aware pacing | Dynamic
Checkpoint arrival or departure constraints | Dynamic

#### Execution and reliability capabilities
The implementation supports:

* Asynchronous background computation.
* All four Auto Compute strategies.
* Automatic optimization engine selection.
* Phase-based computation progress.
* Immediate cancellation through worker termination.
* A configurable watchdog, capped at 15 seconds.
* Candidate and computational work limits.
* Rejection of stale results following route or configuration changes.
* Rejection of malformed responses.
* Immutable computation inputs and results.
* Recovery following cancellation, timeout or worker failure.

The active route remains unchanged throughout computation. No worker result independently authorizes Apply.

### Geographic and POI data boundaries

Auto Compute uses versioned local clock rules and same-origin geographic assets, independent of map tiles and external routing. The worker receives a route snapshot and evaluated constraints, not mutable Pinia state. A current, verified result is explicitly applied through the persistence transaction.

Enhanced POI Discovery uses shared provider-neutral facility identifiers and a backend registry of up to eight qualified Overpass endpoints. Each buffered search section is checked for coverage; failover, freshness, bounded queries and partial results are handled by the API. The rider decides whether a result becomes a checkpoint or detour. See [[Auto-Compute]], [[POI-Discovery]] and [[ERP-API]].

## 2. Current Application Architecture — ERP v1.3.0

The following logical deployment and component view shows how the browser-based planner, isolated computation engine, local persistence, hosted API and external service providers work together. The architecture is local-first: browser-only planning and Auto Compute do not require an account, a backend optimization service or a database. API-backed discovery, cycling routing and Ride with GPS import require their corresponding services to be available and configured.

```mermaid
flowchart TB
    Rider([Rider])

    subgraph Browser[Browser - Vue 3 and TypeScript]
        UI[Route Planner UI - checkpoints, map, results and Help]
        State[Pinia route and settings stores]
        Manual[Manual schedule calculation - GPX and TCX import / GPX export]
        AC[Auto Compute coordinator - snapshot and validation]
        Worker[Web Worker - static or time-dependent optimization]
        Clock[Geographic time zone and pinned IANA clock rules]
        POI[POI discovery and route modification clients]
        Tx[Candidate review - explicit Apply and session Undo]
        Repo[Local route repository - active route and My Routes]
        Storage[(IndexedDB with localStorage fallback)]
        Map[MapLibre map and elevation profile]

        UI <--> State
        State <--> Manual
        State --> AC
        AC -->|Immutable snapshot and constraints| Worker
        AC --> Clock
        Clock --> Worker
        Worker -->|Verified result or diagnostics| AC
        AC -->|Current result| Tx
        UI --> POI
        POI -->|Explicit planning action| Tx
        UI -->|Rider confirms Apply or Undo| Tx
        Tx -->|Persist before activation| Repo
        Tx -->|Activate committed route| State
        State -->|Autosave| Repo
        Repo <--> Storage
        State --> Map
        POI -->|Informational markers and preview| Map
    end

    subgraph Hosted[Hosted deployment - Render Docker / NestJS]
        Web[Built frontend and versioned geographic assets]
        API[REST API - validation and rate limiting]
        OAuth[Ride with GPS OAuth and import]
        Legacy[Traditional Rest Stops service]
        Enhanced[Enhanced POI Discovery - query planning, coverage, freshness and cache]
        Routing[Production cycling routing]
        Health[Health and version endpoints]
        DB[(Optional PostgreSQL / PostGIS)]
        API --> OAuth
        API --> Legacy
        API --> Enhanced
        API --> Routing
        API --> Health
        Health -. Optional database check .-> DB
    end

    subgraph Providers[External providers]
        Tiles[OpenStreetMap tiles]
        RWGPS[Ride with GPS]
        Overpass[Approved Overpass endpoints]
        ORS[HeiGIT / openrouteservice]
        Analytics[Cloudflare Web Analytics - optional]
    end

    Shared[Shared TypeScript route, planning and POI contracts]
    Build[Build pipeline - generate and verify pinned geographic assets]

    Rider --> UI
    Web -->|Serve frontend| UI
    Web -->|Same-origin geographic assets| Clock
    Build --> Web
    Shared -. Compile-time contracts .-> State
    Shared -. Compile-time contracts .-> API
    POI <-->|HTTPS /api/v1| API
    UI <-->|OAuth and route import| API
    Map --> Tiles
    OAuth <--> RWGPS
    Legacy <--> Overpass
    Enhanced <--> Overpass
    Routing <--> ORS
    UI -. Optional production beacon .-> Analytics
```

### Architectural boundaries

- **Browser:** owns route geometry, checkpoints, planning constraints, schedule evaluation, map presentation and browser-based persistence. Calculation and discovery do not change the active route until the rider explicitly applies an eligible result. Saved routes remain in guest or account-scoped browser workspaces; they are not synchronized to a server.
- **Computation:** the dedicated Web Worker evaluates bounded static or dynamic candidate searches using a captured snapshot. Geographic time-zone assets and pinned clock rules are independent of the displayed map provider. A result must pass validation and remain current before Apply is allowed; cancellation and timeout do not authorize route changes.
- **Hosted API:** mediates provider integrations and enforces request validation, timeouts and rate limits. Enhanced discovery evaluates geographic coverage per buffered search section, selects qualified providers and can return partial results. Traditional discovery retains its separate provider configuration. Cycling routing supplies geometry for explicitly requested detours or reroutes.
- **Build and runtime:** the Docker build prepares and verifies geographic assets before frontend compilation. In hosted mode the backend serves the built browser application and assets alongside the API on one HTTPS origin. Local development uses Vite and a separate API when needed. No provider secrets are embedded in frontend assets.
- **Optional infrastructure:** PostgreSQL/PostGIS is not a route-storage service in this version, and Cloudflare analytics is optional. Neither is required for core route planning. The diagram describes the v1.3.0 implementation, not proof that a particular production deployment or provider is currently available.

## 3. Development and Production

Development uses Vite and NestJS separately; the Vite proxy forwards `/api/v1` to the API. Render Docker builds both workspaces and NestJS serves the frontend and API on one HTTPS origin.

## 4. Hosted Mode

Public access permits anonymous planning. Individual Ride with GPS authorization enables import and identity-based browser workspaces. Database infrastructure is optional. See [[Deployment]].

## 5. Frontend Architecture


The frontend is built using Vue 3 and TypeScript.

It is responsible for the user interface, route planning, map visualization, checkpoint management, schedule calculations, file operations, and local persistence.

### 5.1 Application interface

`App.vue` is the main application component.

It provides the application shell and navigation between the main application areas, including:

- Route Planner
- Settings
- Help
- My Routes, Ride with GPS and rest stop discovery

The Route Planner is kept mounted while navigating to Settings or Help so that the map and planner state are not unnecessarily destroyed and recreated.

### 5.2 State management

Pinia provides centralized application state management.

The main stores include:

**Route Store – `routeStore.ts`**

Responsible for route-related state and planning operations, including:

- Route information and geometry
- Checkpoint information
- Route distances
- Segment speeds
- Stop durations
- Estimated arrival and departure times
- Projected finish time
- Route planning calculations

Changes to relevant route or checkpoint values trigger recalculation of the affected schedule.

**Settings Store – `settingsStore.ts`**

Responsible for user-configurable application preferences, including:

- Default distance unit
- Default speed
- Speed planning mode
- Clock format

Settings are persisted in browser local storage.

### 5.3 Map visualization

MapLibre provides the interactive map.

The map is used to display route geometry and checkpoint locations.

Turf provides geospatial calculation functionality used by the route-planning implementation.

The map is a visualization and planning component. It does not provide live GPS tracking or turn-by-turn navigation.

### 5.4 Route calculations

Route calculations are driven by the route data and planning values maintained by the route store.

The calculation process uses:

- Route geometry and segment distances
- Overall average speed or individual segment speeds
- Ride start time
- Checkpoint positions
- Stop durations

When a relevant input changes, the application updates the estimated schedule.

The calculations are planning estimates rather than guaranteed riding times.

### 5.5 Route file handling

`services/routeFiles.ts` handles GPX and TCX file operations.

The application supports:

- Importing GPX routes
- Importing TCX routes
- Exporting GPX routes
- Retaining available waypoint names during route handling

Imported route geometry is used as the basis for subsequent planning.

---

## 6. Persistence Architecture

At startup the frontend resolves the authenticated account, selects a scoped LocalRouteRepository, restores the active route, and installs autosave before mounting. IndexedDB is preferred with localStorage fallback and a pending-write journal. Guest storage retains its original keys. Account storage is separate by provider ID. Settings are browser-wide. HostedRouteRepository is a placeholder, not a working server repository. See [[Routes-Storage-Architecture]].

## 7. Shared Package Architecture

`packages/shared` contains TypeScript definitions used by both the frontend and backend.

The shared package is imported by the frontend using:

```typescript
import { ... } from '@endurance-route-planner/shared';
```

The package includes the shared route model, versioned planning contracts, POI types, entity catalog and presets.

### Why a shared package is used

Without shared models, the frontend and backend could independently define route structures. This can lead to inconsistencies and conversion errors.

The shared package helps ensure that both applications use compatible definitions.

Benefits include:

- Consistent route data structures.
- Reduced duplication of TypeScript definitions.
- Easier integration between frontend and backend.
- A central location for shared domain types.

Future shared domain models can be added as the backend implementation grows.

---

## 8. Backend Architecture

The backend is built using NestJS.

It provides the foundation for future hosted functionality and database-backed operations.

### 8.1 API entry point

`apps/api/src/main.ts` starts the NestJS application.

### 8.2 Root application module

`apps/api/src/app.module.ts` configures the root application module.

The current configuration includes:

- NestJS configuration support.
- Optional TypeORM database integration when DATABASE_URL is configured.
- PostgreSQL connection configuration using `DATABASE_URL`.
- Automatic entity loading configuration.
- Database connection retry settings.
- Database schema synchronization disabled.

Schema synchronization is disabled (`synchronize: false`) to avoid automatically modifying the database schema at application startup.

### 8.3 Health endpoint

The health module provides an API health endpoint.

The API uses the `/api/v1` route prefix.

The health endpoint can be used to verify API availability and database connectivity.

### 8.4 Database

The backend is designed to use:

- PostgreSQL
- PostGIS
- TypeORM

PostGIS provides spatial database functionality that can support future geographic route operations.

The database is managed locally using Docker Compose.

### 8.5 Integrations and limitations

The API implements Ride with GPS OAuth, identity, route list/detail and disconnect, Traditional Rest Stops, Enhanced POI Discovery, production cycling routing and rate limiting. Hosted route CRUD, server-enforced ownership, cross-device synchronization and general ERP account authentication remain unimplemented.

## 9. Route modification and analytics

The frontend owns the route modification draft, traversal-occurrence anchors, candidate reconciliation, preview and persistence transaction. Production cycling legs are requested through the NestJS routing controller; the server alone holds the HeiGIT credential. Test geometry cannot be applied. See [[Route-Modification]] and [[Routes-Storage-Architecture]].

After application mount, an optional production-only initializer inserts the asynchronous Cloudflare beacon when explicitly enabled and supplied with a valid site token. The browser communicates directly with Cloudflare for analytics, independently of ERP API calls. Analytics is not required for planning or storage. See [[Web-Analytics-and-Privacy]].
