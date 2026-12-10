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
 API --> O[Overpass rest stop discovery]
 API --> H[Health endpoint]
 H -. Optional TypeORM .-> D[(PostgreSQL / PostGIS)]
 S[Shared TypeScript models] --> UI
 S --> API
```

Core calculations and persistence remain frontend responsibilities. The API is not a cloud route repository. Shared models, canonical km/km/h units, separation of concerns and local-first planning remain architectural principles.

## 2. Development and Production

Development uses Vite and NestJS separately; the Vite proxy forwards `/api/v1` to the API. Render Docker builds both workspaces and NestJS serves the frontend and API on one HTTPS origin.

## 3. Hosted Mode

Public access permits anonymous planning. Individual Ride with GPS authorization enables import and identity-based browser workspaces. Database infrastructure is optional. See [[Deployment]].

## 4. Frontend Architecture



The frontend is built using Vue 3 and TypeScript.

It is responsible for the user interface, route planning, map visualization, checkpoint management, schedule calculations, file operations, and local persistence.

### 4.1 Application interface

`App.vue` is the main application component.

It provides the application shell and navigation between the main application areas, including:

- Route Planner
- Settings
- Help
- My Routes, Ride with GPS and rest stop discovery

The Route Planner is kept mounted while navigating to Settings or Help so that the map and planner state are not unnecessarily destroyed and recreated.

### 4.2 State management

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

### 4.3 Map visualization

MapLibre provides the interactive map.

The map is used to display route geometry and checkpoint locations.

Turf provides geospatial calculation functionality used by the route-planning implementation.

The map is a visualization and planning component. It does not provide live GPS tracking or turn-by-turn navigation.

### 4.4 Route calculations

Route calculations are driven by the route data and planning values maintained by the route store.

The calculation process uses:

- Route geometry and segment distances
- Overall average speed or individual segment speeds
- Ride start time
- Checkpoint positions
- Stop durations

When a relevant input changes, the application updates the estimated schedule.

The calculations are planning estimates rather than guaranteed riding times.

### 4.5 Route file handling

`services/routeFiles.ts` handles GPX and TCX file operations.

The application supports:

- Importing GPX routes
- Importing TCX routes
- Exporting GPX routes
- Exporting TCX routes
- Retaining available waypoint names during route handling

Imported route geometry is used as the basis for subsequent planning.

---

## 5. Persistence Architecture

At startup the frontend resolves the authenticated account, selects a scoped LocalRouteRepository, restores the active route, and installs autosave before mounting. IndexedDB is preferred with localStorage fallback and a pending-write journal. Guest storage retains its original keys. Account storage is separate by provider ID. Settings are browser-wide. HostedRouteRepository is a placeholder, not a working server repository. See [[Routes-Storage-Architecture]].

## 6. Shared Package Architecture

`packages/shared` contains TypeScript definitions used by both the frontend and backend.

The shared package is imported by the frontend using:

```typescript
import { ... } from '@endurance-route-planner/shared';
```

The package currently includes the shared route model.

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

## 7. Backend Architecture

The backend is built using NestJS.

It provides the foundation for future hosted functionality and database-backed operations.

### 7.1 API entry point

`apps/api/src/main.ts` starts the NestJS application.

### 7.2 Root application module

`apps/api/src/app.module.ts` configures the root application module.

The current configuration includes:

- NestJS configuration support.
- Optional TypeORM database integration when DATABASE_URL is configured.
- PostgreSQL connection configuration using `DATABASE_URL`.
- Automatic entity loading configuration.
- Database connection retry settings.
- Database schema synchronization disabled.

Schema synchronization is disabled (`synchronize: false`) to avoid automatically modifying the database schema at application startup.

### 7.3 Health endpoint

The health module provides an API health endpoint.

The API uses the `/api/v1` route prefix.

The health endpoint can be used to verify API availability and database connectivity.

### 7.4 Database

The backend is designed to use:

- PostgreSQL
- PostGIS
- TypeORM

PostGIS provides spatial database functionality that can support future geographic route operations.

The database is managed locally using Docker Compose.

### 7.5 Integrations and limitations

The API implements Ride with GPS OAuth, identity, route list/detail and disconnect, plus Overpass rest stop discovery and configurable rate limiting. See [[Ride-with-GPS]] and [[Deployment]]. Hosted route CRUD, server-enforced route ownership, cross-device synchronization and general ERP account authentication remain unimplemented.

## 8. HTTP Integration Testing Architecture

The Node test scripts exercise backend, HTTP integration, frontend validation/workflow, route-store integration and persistence. `npm run verify` combines type checking, tests and build. The 157-test passing result belongs to the accepted Phase III baseline, not a new full v1.0.0 test run. The release build and production checks passed by user report. See [[Phase-V-Maintenance]].

## Security maintenance baseline

On December 10, 2026, v1.0.1 was accepted as the then-current production baseline by user report: all six regression/deployment checks, eight production smoke checks and eight release publication checks passed. Both npm audits reported zero vulnerabilities. This does not establish container vulnerability status. The verified production commit was tagged and the stable GitHub release published; v1.0.0 remains preserved. No independent live verification is claimed. See [[Phase-V-Maintenance]] for remaining security work.

## v1.1.0 enhancements

- ERP-ENH-007: Select the application branding to open About; the footer displays the version. About provides build date, revision, operating mode and project links; close with the close button or Escape.
- ERP-ENH-008: Miles use feet for elevation; kilometers use meters. Elevation statistics and interactive profile labels update immediately without changing canonical meter data or route geometry. Gradient remains a percentage.
- ERP-ENH-009: Ride with GPS supports 10, 25, 50 or 100 routes per page (default 25), saved preference, search and Source/Visibility filters. Changing filters or page size resets pagination. Refresh retrieves a fresh library; eligible requests reuse bounded snapshots.
- ERP-PERF-001: Separate framework and mapping bundles and defer Help and About loading.

## v1.1.0 API additions

`GET /api/v1/version` returns HTTP 200 with `Cache-Control: no-store`. Fields: `name`, `version`, `buildDate` (UTC ISO timestamp or null), `commit` (Git revision or null), and `environment` (`hosted`, `production`, or `local`). The deployed v1.1.0 response identifies environment `hosted`, revision `998bd3c331150b655b8e2ecf099c52a9f0580c19` and build date `2026-12-10T20:03:05.027Z`. No secrets are included.

Route library requests may specify `pageSize=10|25|50|100` and `refresh=0|1`; invalid options return 400. Omitting pageSize retains legacy 100-route pages. The UI explicitly requests 25 by default. Example: `GET /api/v1/integrations/ridewithgps/routes?page=1&pageSize=25&source=all&visibility=all`. Authentication remains required; unauthenticated requests return 401. Eligible explicit-page-size requests use in-memory snapshots scoped to session, verified account and source, with 60-second TTL, up to 20 snapshots and 512 KiB serialized data per snapshot. Identity is validated before reuse. Refresh bypasses completed snapshots; identical in-flight retrievals may coalesce. Disconnect and authorization failures invalidate relevant snapshots; incomplete retrievals retain warnings and are not cached as complete. This is not durable route storage or a distributed cache.

## v1.1.0 release verification

The stable release was published on December 10, 2026. Production commit: `998bd3c331150b655b8e2ecf099c52a9f0580c19`; build timestamp: `2026-12-10T20:03:05.027Z`; API environment: `hosted`. The production health and version endpoints returned HTTP 200 with the expected revision. The release tag identifies the deployed commit, not the main merge commit. The previous v1.0.0 and v1.0.1 tags remain preserved by acceptance.

Verification: 175/175 automated tests passed; 38/38 release requirements passed or accepted by disposition; 16/16 UI checks and 28/28 production smoke checks accepted. Dependency audits and the single Render deployment were accepted by the maintainer. No new database or infrastructure was introduced. Browser workflows and release publication are maintainer-confirmed.

### Performance dispositions

| Metric | v1.0.1 | v1.1.0 |
|---|---:|---:|
| Main application JS (kB) | 1157.37 | 113.38 |
| Comparable eager JS gzip (kB) | 317.95 | 315.40 |
| Observed frontend build (s) | 6.08 | 3.02 |

Framework and MapLibre bundles are separated; Help and About are deferred. The main chunk reduction of 90.20% is not a total download reduction. The 0.80% compressed eager JS reduction falls short of the 15% objective; total generated assets increased approximately 0.58% using rounded build output. Both deviations are accepted. The MapLibre chunk warning remains. Startup median was 100 ms in both small samples; no controlled startup or map-rendering benchmark is claimed.

[Official v1.1.0 release](https://github.com/georgedias/route_planner/releases/tag/v1.1.0)
