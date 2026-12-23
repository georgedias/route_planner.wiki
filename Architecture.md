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

## 2. Earlier deployed architecture illustration

The following historical illustration predates v1.2.0; the high-level diagram above includes the current routing, analytics and planning integrations.
<img width="734" height="748" alt="image" src="https://github.com/user-attachments/assets/37d66cec-2eba-4f72-8759-4261e5d119f3" />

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
