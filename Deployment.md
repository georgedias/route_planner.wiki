# Deployment

This page describes deployment of ERP v1.3.0. The existing Render service tracks `deployment/render`; the prior production release remains in place until the approved application release is deployed. See [GitHub Releases](https://github.com/georgedias/route_planner/releases) for published versions.

## Public Render deployment

The initial public deployment is at https://endurance-route-planner.onrender.com/ on branch `deployment/render`. The Render Dockerfile builds both workspaces with hosted mode and a same-origin `/api/v1` base URL. Keep `ERP_RENDER_HOSTED=true`, `ERP_ACCESS_MODE=public`, `NODE_ENV=production` and the existing OAuth secrets in Render. Set `WEB_ORIGIN` to the public origin, `RWGPS_RETURN_URL` to the homepage with trailing slash, and register `RWGPS_REDIRECT_URI=https://endurance-route-planner.onrender.com/api/v1/integrations/ridewithgps/callback`. Leave `DATABASE_URL` unset for database-free operation. Optional rate-limit overrides and proxy trust are documented in the [API README](https://github.com/georgedias/route_planner/blob/9ea78ff1784d26b6e844a69b0ae42336ca33571f/apps/api/README.md).

Render uses `/healthz` for readiness. The public `/api/v1/health` reports optional database status. MapLibre/OpenStreetMap tiles remain subject to their usage policy. Consult the API and frontend README files for runtime settings and security guidance.

### Deploy or update on Render

1. For a new deployment, choose New > Blueprint in the [Render dashboard](https://dashboard.render.com), connect the repository and select the branch containing `render.yaml`. The existing deployment already uses `deployment/render`; no new service is needed.
2. Configure the service environment as described above and in the API README. If the assigned hostname differs, update `WEB_ORIGIN`, `RWGPS_RETURN_URL`, `RWGPS_REDIRECT_URI` and the registered provider callback together. Render supplies `PORT`.
3. For source updates, run `npm run verify`, review the candidate and preserve the rollback baseline before publishing to the connected branch. Keep Auto-Deploy Off for the existing service and manually deploy the approved commit. Wiki and project website updates do not require a Render build. Verify the intended commit is deployed.
4. Open the homepage in a private browser window, verify map rendering and check `/api/v1/health`. Free instances may sleep and cold starts may be slow.

Public access is the Blueprint default. To restore the shared HTTP Basic access gate, set `ERP_ACCESS_MODE=private`, configure `ERP_ACCESS_USER` and a strong `ERP_ACCESS_PASSWORD` of at least 24 characters, and persist the mode in `render.yaml` to avoid Blueprint reconciliation. Keep HTTPS enabled. Basic authentication is not individual account authentication. Public mode exposes anonymous planner and discovery endpoints; provider account routes still require OAuth. Basic rate limiting is included in the multi-user update, not a complete security audit.

The VPS deployment is independent of Render; do not set `ERP_RENDER_HOSTED=true` for the existing VPS startup. Browser storage is origin-specific; export important routes before moving between deployments.


## Security and readiness

Render serves the built frontend and API on one HTTPS origin when `ERP_RENDER_HOSTED=true`. `ERP_ACCESS_MODE=public` permits anonymous planner access; private mode (the runtime default) requires `ERP_ACCESS_USER` and `ERP_ACCESS_PASSWORD` (at least 24 characters). Ride with GPS routes still require individual OAuth authorization. `/healthz` is the generic hosted readiness probe; `/api/v1/health` reports database status. The database-free response is HTTP 200 with `database: not_configured` and `postgis: null`. The hosted referrer policy is `strict-origin-when-cross-origin` for OpenStreetMap tiles.

This is not a general-purpose multi-tenant route-storage API. Browser workspaces are not server-enforced access control. Keep secrets secure and review proxy trust, database TLS, backups, migrations and operational controls as applicable. See [Render deployment](https://github.com/georgedias/route_planner/blob/9ea78ff1784d26b6e844a69b0ae42336ca33571f/README.md#public-render-deployment) and [frontend workspace guidance](https://github.com/georgedias/route_planner/blob/9ea78ff1784d26b6e844a69b0ae42336ca33571f/apps/web/README.md#guest-and-connected-workspaces).

## Optional managed PostgreSQL on Render

The Blueprint does not provision a database. For optional database infrastructure, create a managed PostgreSQL instance in the same region and enable PostGIS with administrative credentials (`CREATE EXTENSION IF NOT EXISTS postgis;`). Create a separate restricted login role with a strong password, no superuser, createdb or createrole privileges, and grant CONNECT on the database, USAGE on public and SELECT on public.spatial_ref_sys for the health check. Review public database and schema privileges before restricting them, especially on a shared database. Use the restricted role's internal connection URL as `DATABASE_URL`; use `DATABASE_SSL=false` only on an appropriately protected private network. The existing TLS option disables certificate verification, so do not use it as a secure external database connection without correcting that configuration. Restrict external database access. Redeploy and check `/api/v1/health` for `database: connected` and `postgis: true`. Remove `DATABASE_URL` and redeploy to disable database use. This infrastructure does not synchronize browser routes.

## Local production

Use `scripts\build-local-production.cmd`, then start `scripts\start-local-production-api.cmd` and `scripts\start-local-production-web.cmd` in separate terminals. Preview at http://localhost:4173; API at http://localhost:3000/api/v1. See [[App-Modes]].

## Health verification

```cmd
curl https://endurance-route-planner.onrender.com/api/v1/health
```

Expected database-disabled response:

```json
{"status":"ok","service":"endurance-route-planner-api","database":"not_configured","postgis":null}
```

Verify the intended deployed commit and homepage. Do not change OAuth secrets or proxy trust without a specific need. See [[Ride-with-GPS]] for OAuth and rate-limit configuration.


## Production configuration

The existing service uses repository-root context (`.`), a blank Root Directory, `deployment/render/Dockerfile`, and `node:26-bookworm-slim` for build and runtime. No Docker command override is required. Auto-Deploy is Off. The exact runtime Node patch version was not recorded.

| Setting | Scope | Purpose |
|---|---|---|
| `ORS_ROUTING_ENABLED=true` | Backend runtime | Enable production cycling routing |
| `ORS_API_KEY` | Backend runtime secret | HeiGIT credential (alternative: `HEIGIT_API_KEY`) |
| `ORS_BASE_URL` | Backend runtime, optional | Defaults to `https://api.heigit.org/openrouteservice` |
| `VITE_WEB_ANALYTICS_ENABLED=true` | Frontend Docker build | Explicitly enable optional production analytics |
| `VITE_CLOUDFLARE_ANALYTICS_TOKEN` | Frontend Docker build | Cloudflare-issued public site identifier |

Do not put routing or OAuth secrets in Vite variables. The Dockerfile declares analytics ARG and ENV values before `npm run build`; changing analytics configuration requires rebuilding the frontend image. Keep analytics disabled by default in independent builds. See [[Web-Analytics-and-Privacy]].

Review the current deployed revision and rollback availability in Render before updating. Application rollback does not necessarily restore runtime environment values.

Verify `/healthz`, `/api/v1/health`, `/api/v1/version`, About metadata, route planning, OAuth, cycling routing, both discovery modes and optional analytics after deployment. Health alone does not establish upstream integration availability.


## Geographic time-zone assets

The Render Dockerfile has a dedicated geography build stage. It downloads the pinned Timezone Boundary Builder 2026f archive over HTTPS and runs `scripts/build-geographic-data.py`, which verifies source, license and manifest integrity. Generated polygons are excluded from Git; the web build copies the generated same-origin assets and checks the complete public-to-dist directory comparison. Generation or comparison failure fails the build. The final Node runtime does not need Python or the original archive.

For local development, obtain the pinned archive from [Timezone Boundary Builder releases](https://github.com/evansiroky/timezone-boundary-builder/releases), then run from the repository root:

```cmd
python scripts\build-geographic-data.py "D:\path\to\timezones.geojson.zip"
npm run test:planning-geography-data
```

Check `/planning-geography/manifest.json`, referenced zone files, notice and ODbL license after hosted deployment. Review route-start lookup and fixed-local night pacing on known routes. The geographic dataset is independent of the map and discovery providers.

## Enhanced POI Discovery runtime configuration

Configure these in the existing API Web Service **Environment** in Render, not in Vite, Git or rider settings. Use Save only until the controlled application deployment. Restart/redeploy the API to activate changes.

| Variable | Purpose |
| --- | --- |
| `ERP_POI_OVERPASS_PROVIDERS` | Ordered JSON registry of up to eight approved HTTPS endpoints and explicitly qualified coverage |
| `ERP_POI_OVERPASS_MAX_DATA_AGE_HOURS` | Optional whole-hour freshness limit (1–8760); blank disables age limit; 168 hours is an initial proposed operational setting |
| `ERP_POI_DIAGNOSTICS` | Safe per-attempt diagnostics; false for normal production |

Registry example (illustrative only, not usable endpoints or qualified regions):

```json
[{"id":"regional","endpoint":"https://regional.example.invalid/api/interpreter","coverage":{"rectangles":[[-103,36,-94,41],[-89,33,-84,37]]}},{"id":"global","endpoint":"https://global.example.invalid/api/interpreter","coverage":"global"}]
```

Coverage is a verified operator assertion, not inferred from endpoint reachability. Each section including search radius must fit an eligible provider's coverage; multiple rectangles do not imply their enclosing rectangle is covered. A qualified alternate may be used on failure. Blank registry retains legacy Enhanced configuration; an explicit empty JSON array disables Enhanced. Invalid registry fails closed. Traditional Rest Stops has separate `OVERPASS_API_URLS` / `OVERPASS_USER_AGENT` configuration.

Review provider policies, coverage, freshness, permitted load and privacy before enabling endpoints. No actual production registry is provisioned by these instructions. Consult the [API README](https://github.com/georgedias/route_planner/blob/9ea78ff1784d26b6e844a69b0ae42336ca33571f/apps/api/README.md#enhanced-poi-discovery--approved-provider-registry) for legacy compatibility, registry syntax and opt-in local probes. See [[POI-Discovery]].
