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

On December 10, 2026, v1.0.1 was accepted as the official production baseline by user report: all six regression/deployment checks, eight production smoke checks and eight release publication checks passed. Both npm audits reported zero vulnerabilities. This does not establish container vulnerability status. The verified production commit was tagged and the stable GitHub release published; v1.0.0 remains preserved. No independent live verification is claimed. See [[Phase-V-Maintenance]] for remaining security work.
