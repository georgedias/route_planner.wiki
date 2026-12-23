# Endurance Route Planner – Project Structure

## 1. Project Overview

The Endurance Route Planner is a web-based route planning and scheduling application designed for long-distance endurance cycling.

The project uses an **npm-workspaces monorepo** to organize the frontend, backend API, and shared application models.

The architecture separates the application into three main workspaces:

| Workspace | Responsibility | Technology |
|---|---|---|
| `apps/web` | User interface and route planning functionality | Vue 3, TypeScript, Pinia, MapLibre, Turf |
| `apps/api` | Backend API and database integration foundation | NestJS, TypeORM, PostgreSQL, PostGIS |
| `packages/shared` | Shared route and domain models | TypeScript |

The application supports two operating modes:

- **Local Mode:** Route planning and persistence are handled in the browser. The backend and database are not required.
- **Hosted Mode:** Provides the foundation for server-side API and database functionality. Ride with GPS OAuth and account-scoped browser storage are implemented; server route persistence is not.

---

## 2. Repository Structure

The repository root is:

```text
E:\route_planner
```

The following tree shows the confirmed workspace layout and important source files. It is a documentation view of the known structure, not a guarantee that every file in the repository is listed.

```text
README.md
apps/api/README.md
apps/api/src/app.module.ts
apps/api/src/health/health.controller.ts
apps/api/src/health/health.module.ts
apps/api/src/main.ts
apps/api/src/rate-limit.ts
apps/api/src/rest-stop-discovery/rest-stop-discovery.controller.ts
apps/api/src/rest-stop-discovery/rest-stop-discovery.module.ts
apps/api/src/rest-stop-discovery/rest-stop-discovery.service.ts
apps/api/src/ride-with-gps/ride-with-gps.controller.ts
apps/api/src/ride-with-gps/ride-with-gps.module.ts
apps/api/src/ride-with-gps/ride-with-gps.service.ts
apps/web/README.md
apps/web/src/App.vue
apps/web/src/config/appConfig.ts
apps/web/src/config/runtimeMode.ts
apps/web/src/env.d.ts
apps/web/src/main.ts
apps/web/src/services/persistence/activeRoutePersistence.ts
apps/web/src/services/persistence/hostedRouteRepository.ts
apps/web/src/services/persistence/localRouteRepository.ts
apps/web/src/services/persistence/routeRepository.ts
apps/web/src/services/rideWithGps.ts
apps/web/src/services/rideWithGpsClient.ts
apps/web/src/services/rideWithGpsImport.ts
apps/web/src/services/routeFiles.ts
apps/web/src/services/workspace.ts
apps/web/src/stores/routeStore.ts
apps/web/src/stores/settingsStore.ts
apps/web/src/style.css
apps/web/src/types/route.ts
deployment/render/Dockerfile
deployment/render/Dockerfile.dockerignore
docker-compose.yml
package-lock.json
package.json
packages/shared/src/index.ts
packages/shared/src/route.ts
render.yaml
scripts/build-local-production.cmd
scripts/check-local-production.cmd
scripts/rwgps-ts-loader.cjs
scripts/start-local-production-api.cmd
scripts/start-local-production-web.cmd
scripts/test-active-route-persistence.cjs
scripts/test-rwgps-frontend.cjs
scripts/test-rwgps-http.cjs
scripts/test-rwgps-integration.cjs
scripts/test-rwgps-workflow.cjs
scripts/test-rwgps.cjs
```

### Important frontend files

| File | Responsibility |
|---|---|
| `apps/web/src/App.vue` | Main application interface and navigation between application pages |
| `apps/web/src/main.ts` | Initializes the Vue application and its application-level services |
| `apps/web/src/stores/routeStore.ts` | Manages route state, checkpoints, and planning calculations |
| `apps/web/src/stores/settingsStore.ts` | Manages application preferences and defaults |
| `apps/web/src/services/routeFiles.ts` | Handles GPX and TCX import and GPX export |
| `apps/web/src/services/persistence/routeRepository.ts` | Defines the route persistence abstraction |
| `apps/web/src/services/persistence/localRouteRepository.ts` | Implements browser-based route persistence |
| `apps/web/src/services/persistence/hostedRouteRepository.ts` | Placeholder for future hosted persistence |
| `apps/web/src/config/runtimeMode.ts` | Determines the application runtime mode |
| `apps/web/src/types/route.ts` | Frontend route-related types |

### Important backend files

| File | Responsibility |
|---|---|
| `apps/api/src/main.ts` | Starts the NestJS API |
| `apps/api/src/app.module.ts` | Configures the root API module and database connection |
| `apps/api/src/health/health.module.ts` | Registers the health module |
| `apps/api/src/health/health.controller.ts` | Exposes the health endpoint |

### Shared package files

| File | Responsibility |
|---|---|
| `packages/shared/src/index.ts` | Exports shared package definitions |
| `packages/shared/src/route.ts` | Defines shared route model types |

---

## 3. Development Environment

### Technology stack

| Area | Technology |
|---|---|
| Language | TypeScript |
| Frontend framework | Vue 3 |
| Frontend build tool | Vite |
| State management | Pinia |
| Mapping | MapLibre |
| Geospatial calculations | Turf |
| Backend framework | NestJS |
| ORM | TypeORM |
| Database | PostgreSQL |
| Spatial database extension | PostGIS |
| Package management | npm |
| Monorepo management | npm Workspaces |
| Local infrastructure | Docker Compose |

### Workspace package names

The monorepo contains three workspaces:

```text
apps/web
apps/api
packages/shared
```

Root and all workspace package versions are `1.0.0` in the accepted release.

---

## 4. Development Commands

Run commands from the repository root:

```cmd
cd /d E:\route_planner
```

### Install dependencies

```cmd
npm install
```

### Start the frontend

```cmd
npm run dev
```

The frontend can operate in Local Mode without the API or database.

### Start PostgreSQL/PostGIS (optional)

Start Docker Desktop, then run:

```cmd
docker compose up -d postgres
```

### Start the backend API

```cmd
npm run dev:api
```

### Run type checking

```cmd
npm run typecheck
```

### Build the applications

```cmd
npm run build
```

### Format source files

```cmd
npm run format
```

### Check formatting

```cmd
npm run format:check
```

---

## 5. Configuration and Environment

Configuration is separated between the frontend and backend.

### Frontend

Important frontend configuration files:

- `apps/web/src/config/appConfig.ts`
- `apps/web/src/config/runtimeMode.ts`
- `apps/web/vite.config.ts`

The frontend uses environment-specific configuration for development and Hosted Mode.

Local environment files include:

```text
apps/web/.env.development.local
apps/web/.env.hosted.local
```

These local environment files are excluded from Git.

The frontend API base path is:

```text
/api/v1
```

The development Vite proxy uses:

```text
http://localhost:3000
```

### Backend

The backend database connection is configured using:

```text
DATABASE_URL
```

An example environment configuration is provided in the API workspace.

Do not commit real database credentials, passwords, or other secrets to the repository.

---

## 6. Current Implementation Status

| Capability | v1.3.0 implementation |
|---|---|
| Route planning, map, checkpoints, cue sheets | Implemented |
| GPX/TCX import and GPX export | Implemented |
| Active route autosave and My Routes | Implemented in browser |
| Ride with GPS OAuth, route import, identity | Implemented |
| Guest/account workspace isolation | Implemented in browser |
| Traditional Rest Stops and Enhanced POI Discovery | Implemented; enhanced requires qualified provider coverage |
| About, build metadata, elevation units and pagination | Implemented |
| API rate limiting and health | Implemented |
| Checkpoint-driven route modification and production cycling routing | Implemented; includes new POI stop insertion |
| Durable Apply/Undo and collapsible elevation | Implemented |
| Searchable Help | Implemented |
| Optional Cloudflare analytics | Implemented; opt-in hosted build |
| Render public deployment | Hosted configuration supported; deployed version is separate |
| Auto Compute and time-dependent pacing | Implemented in browser Web Worker |
| Geographic time-zone / pinned rules | Generated same-origin polygons and pinned IANA rules |

| PostgreSQL/PostGIS infrastructure | Optional; disabled in production |
| Server route CRUD, ownership and synchronization | Not implemented |

## 7. Future Architecture Development

See [[ERP-Evolutionary-Progress]] for future enhancements.

## 8. Architectural Design Goals

The long-term architecture should preserve the following goals:

1. **Local-first functionality:** Core planning should remain usable without requiring an account or backend connection.
2. **Consistent route model:** Shared definitions should prevent frontend/backend data inconsistencies.
3. **Reliable calculations:** Route distances, speeds, checkpoint schedules, and stop durations should be calculated consistently.
4. **Replaceable persistence:** Storage implementations should remain separated from route-planning logic.
5. **Scalable hosted functionality:** Hosted route storage and authentication should be added without disrupting Local Mode.
6. **Maintainable codebase:** UI components, state management, domain models, file operations, and persistence should have clearly separated responsibilities.
7. **Data portability:** Users should retain the ability to import and export standard route formats.

---

## 9. Summary

The monorepo provides a local-first planner and hosted API integrations. Browser storage remains the route persistence mechanism in both modes. See [[Architecture]] and [[Deployment]].

New components: `apps/web/src/components/AboutDialog.vue`, `HelpPage.vue`, `utils/elevationUnits.ts`; API `src/version/version.controller.ts`; shared build coordination in `scripts/build-all.mjs`, `build-workspace.mjs`, `generate-build-metadata.mjs`.

## Integration implementation locations

| Path | Responsibility |
|---|---|
| `apps/api/src/routing/ors.ts` | Provider request, validation and error handling |
| `apps/api/src/routing/routing.controller.ts` | Routing API |
| `apps/web/src/services/productionRouting.ts` | Production leg adapter and normalization |
| `apps/web/src/services/routeUpdateService.ts` | Route update domain operations |
| `apps/web/src/help/helpTopics.ts` | Searchable Help content |
| `apps/web/src/services/webAnalytics.ts` | Optional analytics initializer |
| `deployment/render/Dockerfile` | Hosted build/runtime and analytics build arguments |

See [[Route-Modification]], [[Web-Analytics-and-Privacy]] and [[App-Modes]] for configuration. Routing credentials are backend-only.


## Planning and discovery implementation locations

| Path | Responsibility |
| --- | --- |
| `packages/shared/src/planning.ts` | Versioned planning contracts |
| `packages/shared/src/poi.ts` / `poiCatalog.ts` | Provider-neutral POI types, entity catalog and presets |
| `apps/web/src/components/AutoComputeDialog.vue` | Configuration, validation, result review and Apply |
| `apps/web/src/services/planning/routeSnapshot.ts` | Immutable input snapshot |
| `apps/web/src/services/planning/autoComputeEngine.ts` | Optimization foundation |
| `apps/web/src/services/planning/scheduleSimulator.ts` / `movingTraversal.ts` | Schedule and time-dependent traversal |
| `apps/web/src/services/planning/geographicProvider.ts` / `pinnedClockRules.ts` | Geographic lookup and versioned civil clock |
| `apps/web/src/services/planning/preferenceObjective.ts` / `restAllocation.ts` | Preference ranking and bounded proportional rest |
| `apps/web/src/components/PoiDiscoveryHelp.vue` | Discovery modes and restrictions |
| `apps/api/src/rest-stop-discovery/` | Discovery request handling, spatial planning and Overpass mappings/provider integration |
| `scripts/build-geographic-data.py` | Generate pinned geographic assets |
| `data/planning-geography/` / `data/planning-time/` | Dataset licensing |
| `deployment/render/Dockerfile` | Geographic generation, frontend/backend build, hosted runtime |

Generated `apps/web/public/planning-geography/` is excluded from Git; clean hosted builds generate it before compilation. See [[Deployment]].
