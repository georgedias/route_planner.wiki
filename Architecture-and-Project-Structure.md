# Endurance Route Planner – Architecture and Project Structure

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
- **Hosted Mode:** Provides the foundation for server-side API and database functionality. Full hosted route persistence and authentication are not yet implemented.

---

## 2. High-Level Architecture

```mermaid
flowchart TB
    User[User]

    subgraph Frontend["apps/web – Vue 3 Frontend"]
        UI[Application UI]
        Store[Pinia Route Store]
        Services[Application Services]
        Map[MapLibre Map]
        Calculations[Turf / Route Calculations]
        Settings[Application Settings]
    end

    subgraph Shared["packages/shared"]
        Models[Shared Route Models]
    end

    subgraph Local["Local Mode"]
        Repository[Route Repository]
        IndexedDB[(IndexedDB)]
        LocalStorage[(localStorage Fallback)]
        Files[GPX / TCX Import and Export]
    end

    subgraph Hosted["Hosted Mode – Foundation"]
        API[NestJS REST API]
        Health[Health Endpoint]
        ORM[TypeORM]
        DB[(PostgreSQL / PostGIS)]
    end

    User --> UI
    UI --> Store
    UI --> Map
    Store --> Calculations
    Store --> Services
    Store --> Settings

    Models --> Store
    Models --> API

    Services --> Repository
    Services --> Files
    Repository --> IndexedDB
    Repository --> LocalStorage

    Services -. Future hosted operations .-> API
    API --> Health
    API --> ORM
    ORM --> DB
```

### Architecture principles

1. **Separation of concerns:** User interface, route state, persistence, and shared domain models are separated.
2. **Shared models:** The frontend and backend consume common TypeScript route definitions.
3. **Local-first operation:** Core route planning does not depend on a running API or database.
4. **Repository abstraction:** Route persistence is separated from the route store so different storage implementations can be used.
5. **Canonical units:** Route distances and speed calculations use kilometres and kilometres per hour internally, with user-facing unit conversion handled separately.
6. **Incremental hosted development:** Backend infrastructure is established separately from the currently functional local planning workflow.

---

## 3. Repository Structure

The repository root is:

```text
E:\route_planner
```

The following tree shows the confirmed workspace layout and important source files. It is a documentation view of the known structure, not a guarantee that every file in the repository is listed.

```text
route_planner/
│
├── apps/
│   │
│   ├── web/                         # Vue 3 frontend application
│   │   ├── src/
│   │   │   ├── App.vue              # Main application interface
│   │   │   ├── main.ts              # Frontend entry point
│   │   │   ├── style.css            # Global styles
│   │   │   ├── env.d.ts             # TypeScript environment definitions
│   │   │   │
│   │   │   ├── config/
│   │   │   │   ├── appConfig.ts     # Application configuration
│   │   │   │   └── runtimeMode.ts   # Local / Hosted runtime mode
│   │   │   │
│   │   │   ├── services/
│   │   │   │   ├── routeFiles.ts    # GPX / TCX file operations
│   │   │   │   └── persistence/
│   │   │   │       ├── routeRepository.ts
│   │   │   │       ├── localRouteRepository.ts
│   │   │   │       └── hostedRouteRepository.ts
│   │   │   │
│   │   │   ├── stores/
│   │   │   │   ├── routeStore.ts    # Route state and planning logic
│   │   │   │   └── settingsStore.ts # Application preferences
│   │   │   │
│   │   │   └── types/
│   │   │       └── route.ts         # Frontend route type definitions
│   │   │
│   │   ├── index.html
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   ├── tsconfig.app.json
│   │   └── vite.config.ts
│   │
│   └── api/                         # NestJS backend application
│       ├── src/
│       │   ├── main.ts              # API entry point
│       │   ├── app.module.ts        # Root NestJS module
│       │   │
│       │   └── health/
│       │       ├── health.controller.ts
│       │       └── health.module.ts
│       │
│       ├── database/                # Database-related workspace area
│       └── package.json
│
├── packages/
│   │
│   └── shared/                      # Shared application models
│       ├── src/
│       │   ├── index.ts             # Shared package exports
│       │   └── route.ts             # Shared route model
│       │
│       └── package.json
│
├── docker-compose.yml               # Local infrastructure configuration
├── package.json                     # Root workspace configuration
├── package-lock.json
├── .prettierrc.json                 # Formatting configuration
└── README.md
```

### Important frontend files

| File | Responsibility |
|---|---|
| `apps/web/src/App.vue` | Main application interface and navigation between application pages |
| `apps/web/src/main.ts` | Initializes the Vue application and its application-level services |
| `apps/web/src/stores/routeStore.ts` | Manages route state, checkpoints, and planning calculations |
| `apps/web/src/stores/settingsStore.ts` | Manages application preferences and defaults |
| `apps/web/src/services/routeFiles.ts` | Handles GPX and TCX import/export |
| `apps/web/src/services/persistence/routeRepository.ts` | Defines the route persistence abstraction |
| `apps/web/src/services/persistence/localRouteRepository.ts` | Implements browser-based route persistence |
| `apps/web/src/services/persistence/hostedRouteRepository.ts` | Hosted persistence implementation entry point |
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

## 4. Frontend Architecture

The frontend is built using Vue 3 and TypeScript.

It is responsible for the user interface, route planning, map visualization, checkpoint management, schedule calculations, file operations, and local persistence.

### 4.1 Application interface

`App.vue` is the main application component.

It provides the application shell and navigation between the main application areas, including:

- Route Planner
- Settings
- Help
- Other navigation entries that may represent future functionality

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

The application uses a repository abstraction to separate route storage from the route store.

The repository interface allows the application to use different persistence implementations depending on its operating mode.

```mermaid
flowchart TD
    Store[Pinia Route Store]
    Interface[Route Repository Interface]

    Local[Local Route Repository]
    Hosted[Hosted Route Repository]

    IDB[(IndexedDB)]
    Fallback[(localStorage Fallback)]
    Server[NestJS API]

    Store --> Interface
    Interface --> Local
    Interface --> Hosted

    Local --> IDB
    IDB -. Fallback when needed .-> Fallback

    Hosted -. Future implementation .-> Server
```

### 5.1 Local Mode

Local Mode is the currently usable route-planning workflow.

The local repository uses browser-based persistence:

1. IndexedDB is used for route storage.
2. localStorage provides a fallback.
3. Route information can be restored when the application is reopened in the same browser environment.

Local Mode supports route planning without requiring the backend API or PostgreSQL database.

Browser persistence is not cloud storage. Users should export important routes and retain their own copies.

### 5.2 Hosted Mode

Hosted Mode establishes the foundation for future server-side persistence.

The repository abstraction provides a place for hosted operations, but full hosted route creation, retrieval, updating, and deletion are not yet implemented.

The API and database infrastructure should therefore not be treated as a completed cloud route-storage system.

---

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
- TypeORM database integration.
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

### 7.5 Current backend limitations

The backend is infrastructure, not yet a complete hosted route-management service.

The following capabilities remain unimplemented:

- Hosted route CRUD endpoints.
- Database-backed route persistence.
- User authentication.
- Account ownership and authorization.
- Account-based route management.
- Ride with GPS OAuth integration.

No assumption should be made that routes created in Hosted Mode are being saved to PostgreSQL.

---

## 8. Application Data Flow

### 8.1 Local route planning

The normal Local Mode data flow is:

```mermaid
sequenceDiagram
    actor User
    participant UI as Vue Interface
    participant Store as Pinia Route Store
    participant Calc as Route Calculations
    participant Repo as Local Repository
    participant DB as Browser Storage

    User->>UI: Edit route or checkpoint
    UI->>Store: Update route state
    Store->>Calc: Recalculate schedule
    Calc-->>Store: Updated distances and times
    Store-->>UI: Updated reactive state
    Store->>Repo: Persist route changes
    Repo->>DB: Save route data
    DB-->>Repo: Storage result
```

### 8.2 Route import

```mermaid
flowchart TD
    A[User selects GPX or TCX file]
    B[Route file service]
    C[Parse route data]
    D[Build route model]
    E[Update route store]
    F[Calculate route and checkpoint schedule]
    G[Display route on map]
    H[Persist route locally]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    E --> G
    E --> H
```

### 8.3 Schedule recalculation

The schedule is recalculated when relevant planning inputs change.

Examples include:

- Changing a segment speed.
- Moving a checkpoint.
- Changing a checkpoint distance.
- Modifying a stop duration.
- Changing the ride start time.

The updated calculations are reflected in the route planner and checkpoint information.

---

## 9. Development Environment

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

The package versions were established as `0.2.0` during the monorepo setup.

---

## 10. Development Commands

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

### Start PostgreSQL/PostGIS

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

## 11. Configuration and Environment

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

## 12. Current Implementation Status

The following table distinguishes the current application capabilities from planned functionality.

| Feature | Status |
|---|---|
| Vue 3 route-planning interface | Implemented |
| Interactive MapLibre map | Implemented |
| Route and checkpoint state management | Implemented |
| Reactive schedule calculations | Implemented |
| Overall average speed planning | Implemented |
| Individual segment speed planning | Implemented |
| Stop and rest duration planning | Implemented |
| Kilometre and mile display | Implemented |
| Application settings | Implemented |
| GPX import/export | Implemented in Local Mode |
| TCX import/export | Implemented in Local Mode |
| Browser-based route persistence | Implemented in Local Mode |
| Checkpoint cue sheet printing | Implemented |
| Help and user guide page | Implemented |
| NestJS API foundation | Implemented |
| PostgreSQL/PostGIS infrastructure | Implemented |
| API/database health check | Implemented |
| Hosted route CRUD and database persistence | Not implemented |
| User authentication | Not implemented |
| Account-owned routes | Not implemented |
| Ride with GPS integration | Not implemented |
| My Routes hosted management | Not implemented |
| POI search | Not implemented |

---

## 13. Future Architecture Development

The following development sequence is intended to build on the existing architecture.

### Phase 1 – Complete the shared domain model

- Review and formalize route and checkpoint models.
- Ensure frontend and backend use the same definitions.
- Define validation rules for route data.
- Establish consistent handling of route distances and speed units.

### Phase 2 – Implement hosted route persistence

- Implement route database entities.
- Create database migrations.
- Implement route CRUD API endpoints.
- Connect the hosted repository to the API.
- Add error handling and synchronization behaviour.

### Phase 3 – Implement authentication and ownership

- Add user authentication.
- Associate routes with user accounts.
- Enforce route ownership and authorization.
- Implement secure account-based route access.

### Phase 4 – External integrations

- Implement Ride with GPS OAuth.
- Add route import and synchronization capabilities where supported.
- Implement Points of Interest search.
- Complete My Routes functionality.

### Phase 5 – Expand testing and reliability

- Add unit tests for route calculations.
- Add tests for checkpoint scheduling.
- Add GPX and TCX import/export tests.
- Add API and database integration tests.
- Add end-to-end tests for important planning workflows.

---

## 14. Architectural Design Goals

The long-term architecture should preserve the following goals:

1. **Local-first functionality:** Core planning should remain usable without requiring an account or backend connection.
2. **Consistent route model:** Shared definitions should prevent frontend/backend data inconsistencies.
3. **Reliable calculations:** Route distances, speeds, checkpoint schedules, and stop durations should be calculated consistently.
4. **Replaceable persistence:** Storage implementations should remain separated from route-planning logic.
5. **Scalable hosted functionality:** Hosted route storage and authentication should be added without disrupting Local Mode.
6. **Maintainable codebase:** UI components, state management, domain models, file operations, and persistence should have clearly separated responsibilities.
7. **Data portability:** Users should retain the ability to import and export standard route formats.

---

## 15. Summary

The Endurance Route Planner uses a modular npm-workspaces monorepo architecture.

The Vue frontend contains the currently usable route-planning application, while the shared package provides common route definitions. The NestJS backend and PostgreSQL/PostGIS database provide the foundation for future hosted functionality.

The key architectural distinction is that **Local Mode is the operational route-planning and persistence workflow**, while Hosted Mode is still under development.

This separation allows the application to continue providing useful route-planning functionality while the hosted API, database persistence, authentication, and external integrations are developed incrementally.