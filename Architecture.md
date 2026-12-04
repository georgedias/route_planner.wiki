# Endurance Route Planner – Architecture

## 1. High-Level Architecture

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

### 1.1. Architecture principles

1. **Separation of concerns:** User interface, route state, persistence, and shared domain models are separated.
2. **Shared models:** The frontend and backend consume common TypeScript route definitions.
3. **Local-first operation:** Core route planning does not depend on a running API or database.
4. **Repository abstraction:** Route persistence is separated from the route store so different storage implementations can be used.
5. **Canonical units:** Route distances and speed calculations use kilometres and kilometres per hour internally, with user-facing unit conversion handled separately.
6. **Incremental hosted development:** Backend infrastructure is established separately from the currently functional local planning workflow.

---

## 2. Development and Production

<img width="717" height="513" alt="image" src="https://github.com/user-attachments/assets/8437398b-24a6-481c-b893-47b19b39f2ba" />

### 3. Hosted 
<img width="740" height="668" alt="image" src="https://github.com/user-attachments/assets/289eba39-7fb6-46f4-93d6-c87cae65948e" />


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



