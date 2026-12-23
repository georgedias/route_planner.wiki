## Running the Application

The Endurance Route Planner supports two operating modes:

- **Local Mode:** Runs the frontend using local application functionality.
- **Hosted Mode:** Runs the frontend with the NestJS API; PostgreSQL/PostGIS is optional.

### 1. Install Dependencies

From the project root:

```cmd
npm ci
```

### 2. Local Mode

Start the frontend in Local Mode:

```cmd
npm run dev
```

Or explicitly:

```cmd
npm run dev:web
```

Open:

`http://localhost:5173`

Local Mode is the default when `VITE_APP_MODE` is not set to `hosted`.

### 3. Hosted Mode

Hosted development uses separate frontend and API processes. Render serves both on one origin. Leave DATABASE_URL unset or empty for database-free operation.

**Terminal 1 – Start the API server**

```cmd
npm run dev:api
```

The API listens on:

`http://localhost:3000`

The API base path is:

`http://localhost:3000/api/v1`

The API port can be changed using the `PORT` environment variable in the `apps/api/.env` file.

**Terminal 2 – Start the frontend in Hosted Mode**

Set `VITE_APP_MODE=hosted` and `VITE_API_BASE_URL=/api/v1` in `apps/web/.env.hosted.local`. For Windows Command Prompt:

```cmd
npm run dev:hosted
```
The command relies on the `VITE_APP_MODE` and `VITE_API_BASE_URL` variables set in the `apps/web/.env.*` file(s)

Open:

`http://localhost:5173`

The API's default CORS configuration allows requests from:

`http://localhost:5173`

To allow additional frontend origins, configure the API's `WEB_ORIGIN` environment variable as a comma-separated list.

Example:

```cmd
npm run dev:api
```

The command relies on the `WEB_ORIGIN` variable set in the `apps/api/.env` file which controls the allowed CORS origins

### 4. Production Build

Build both the frontend and API:

```cmd
npm run build
```

Build separately:

```cmd
npm run build:web
npm run build:api
```

>[!IMPORTANT]
[VITE_APP_MODE](#8-runtime-environment-variables) and [VITE_API_BASE_URL](#8-runtime-environment-variables) are Vite environment variables. They must be configured before building the frontend so their values are included in the production build.

### 5. Preview the Production Frontend

After building the frontend:

```cmd
npm run preview --workspace=apps/web
```

Open the URL reported by Vite, normally:

`http://localhost:4173`

### 6. Code Quality and Type Checking

Run TypeScript checks:

```cmd
npm run typecheck
```

Format project files:

```cmd
npm run format
```

Check formatting without modifying files:

```cmd
npm run format:check
```

### 7. Available Root Commands

| Command | Description |
|---|---|
| `npm run dev` | Start frontend in Local Mode |
| `npm run dev:web` | Start frontend |
| `npm run dev:hosted` | Start frontend with hosted Vite mode |
| `npm run dev:api` | Start API server |
| `npm run build` | Build frontend and API |
| `npm run build:web` | Build frontend |
| `npm run build:api` | Build API |
| `npm run typecheck` | Type-check frontend and API |
| `npm run format` | Format project files |
| `npm run format:check` | Check project formatting |

### 8. Runtime Environment Variables

Vite variables are build-time inputs for production bundles; backend variables are runtime configuration.

**Frontend**

| Variable | Default / Value | Purpose |
|---|---|---|
| `VITE_APP_MODE` | `local` | Selects Local or Hosted Mode |
| `VITE_API_BASE_URL` | `/api/v1` | API base URL |
| `VITE_WEB_ANALYTICS_ENABLED` | `false` | Explicit production analytics opt-in |
| `VITE_CLOUDFLARE_ANALYTICS_TOKEN` | empty | Public site identifier; required when enabled |

**Backend**

| Variable | Default / Value | Purpose |
|---|---|---|
| `PORT` | `3000` | API server port |
| `ORS_ROUTING_ENABLED` | `false` (unless explicitly true) | Enable production routing |
| `ORS_API_KEY` / `HEIGIT_API_KEY` | unset | Server-only routing credential |
| `ORS_BASE_URL` | `https://api.heigit.org/openrouteservice` | Official provider base URL |
| `WEB_ORIGIN` | `http://localhost:5173` | Allowed frontend origin(s) for CORS |

>[!IMPORTANT]
The main.ts confirms that CORS is enabled and that the API defaults to port 3000. However, it does not confirm that PostgreSQL/PostGIS is running or that the API can connect to the database. Database connectivity is required only when DATABASE_URL is configured.

>[!WARNING]
Also, the WEB_ORIGIN example must be set in the API terminal before starting the API process; setting it after the server has started will not change its active CORS configuration.

### 9. Application Settings (Vite and Database)

| Variable            | Correct location | Reason                             |
| ------------------- | ---------------- | ---------------------------------- |
| `VITE_APP_MODE`     | apps/web/.env.*  | Selects Local or Hosted Mode       |
| `VITE_API_BASE_URL` | apps/web/.env.*  | Determines the API address         |
| `PORT`              | apps/api/.env    | Controls the NestJS listening port |
| `WEB_ORIGIN`        | apps/api/.env    | Controls allowed CORS origins      |
| `DATABASE_URL`      | apps/api/.env    | Database connection information    |
| `DATABASE_SSL`      | apps/api/.env    | Database SSL configuration         |

>[!NOTE]
These variables control the application's runtime environment, not the user's preferences.
Vite variables are embedded into the frontend at build/startup time.


## Capability availability

| Capability | Browser-only local mode | API available / hosted mode |
| --- | --- | --- |
| Import, manual planning, My Routes, GPX export | Yes | Yes |
| Auto Compute and Apply/Undo | Yes; geographic lookup and fixed-local pacing require generated assets | Yes; same browser engine and generated assets |
| Traditional Rest Stops | Requires API and reachable Overpass | Yes, subject to provider availability |
| Enhanced POI Discovery | Requires API and approved provider coverage | Yes, subject to coverage, freshness and limits |
| Cycling detour Apply | Requires enabled production routing API | Yes, if configured and validated |
| Ride with GPS import | Requires API with OAuth configuration | Yes, if configured |

See [[Deployment]] for geographic generation and API environment settings. Provider variables are backend runtime settings. Auto Compute does not require POI discovery, routing or a database.

## 10. Production and verification

See [[Route-Modification]] and [[Web-Analytics-and-Privacy]] for optional integrations. See [[Deployment]] for Render and local production scripts. Both modes restore the current browser workspace; API-backed features require the API even in local mode. Never put secrets in VITE_* variables.

`npm run verify` runs type checks, tests and build; `npm run test:persistence` runs persistence tests. See the [root README](https://github.com/georgedias/route_planner/blob/9ea78ff1784d26b6e844a69b0ae42336ca33571f/README.md) for all commands.
