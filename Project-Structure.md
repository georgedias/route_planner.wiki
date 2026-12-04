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
- **Hosted Mode:** Provides the foundation for server-side API and database functionality. Full hosted route persistence and authentication are not yet implemented.

---

## 2. Repository Structure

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

The package versions were established as `0.2.0` during the monorepo setup.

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

## 7. Future Architecture Development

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

The Endurance Route Planner uses a modular npm-workspaces monorepo architecture.

The Vue frontend contains the currently usable route-planning application, while the shared package provides common route definitions. The NestJS backend and PostgreSQL/PostGIS database provide the foundation for future hosted functionality.

The key architectural distinction is that **Local Mode is the operational route-planning and persistence workflow**, while Hosted Mode is still under development.

This separation allows the application to continue providing useful route-planning functionality while the hosted API, database persistence, authentication, and external integrations are developed incrementally.