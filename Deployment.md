# Deployment

Accepted production: [ERP v1.2.0](https://endurance-route-planner.onrender.com/). Branch `deployment/render`; deployment commit `1b30ee114d3e0ba6be9d3b5acb3cabaf3a9acf52`. The release tag points to main commit `6f4dbfed5703a379f262e18f54a00fa1cceab593`; both commits have identical trees. Render Blueprint `render.yaml` specifies `0.5c-512mb` Docker compute. PostgreSQL is disabled.

## Public Render deployment

The initial public deployment is at https://endurance-route-planner.onrender.com/ on branch `deployment/render`. The Render Dockerfile builds both workspaces with hosted mode and a same-origin `/api/v1` base URL. Keep `ERP_RENDER_HOSTED=true`, `ERP_ACCESS_MODE=public`, `NODE_ENV=production` and the existing OAuth secrets in Render. Set `WEB_ORIGIN` to the public origin, `RWGPS_RETURN_URL` to the homepage with trailing slash, and register `RWGPS_REDIRECT_URI=https://endurance-route-planner.onrender.com/api/v1/integrations/ridewithgps/callback`. Leave `DATABASE_URL` unset for database-free operation. Optional rate-limit overrides and proxy trust are documented in the [API README](https://github.com/georgedias/route_planner/blob/v1.2.0/apps/api/README.md).

Render uses `/healthz` for readiness. The public `/api/v1/health` returned HTTP 200 with `database: not_configured` and `postgis: null` on December 7, 2026. The corrected OpenStreetMap referrer policy was confirmed in that response. Retain MapLibre/OpenStreetMap for light use subject to the tile usage policy; consider a configurable provider such as MapTiler if traffic grows. See the [API configuration and security guidance](https://github.com/georgedias/route_planner/blob/v1.2.0/apps/api/README.md) and [frontend workspace guidance](https://github.com/georgedias/route_planner/blob/v1.2.0/apps/web/README.md). The five multi-user production acceptance checks and four profile UI refinement checks passed by user report on December 7, 2026.

### Deploy or update on Render

1. For a new deployment, choose New > Blueprint in the [Render dashboard](https://dashboard.render.com), connect the repository and select the branch containing `render.yaml`. The existing deployment already uses `deployment/render`; no new service is needed.
2. Configure the service environment as described above and in the API README. If the assigned hostname differs, update `WEB_ORIGIN`, `RWGPS_RETURN_URL`, `RWGPS_REDIRECT_URI` and the registered provider callback together. Render supplies `PORT`.
3. For source updates, run `npm run verify`, review the candidate and preserve the rollback baseline before publishing to the connected branch. Keep Auto-Deploy Off for the existing service and manually deploy the approved commit. Wiki and project website updates do not require a Render build. Verify the intended commit is deployed.
4. Open the homepage in a private browser window, verify map rendering and check `/api/v1/health`. Free instances may sleep and cold starts may be slow.

Public access is the Blueprint default. To restore the shared HTTP Basic access gate, set `ERP_ACCESS_MODE=private`, configure `ERP_ACCESS_USER` and a strong `ERP_ACCESS_PASSWORD` of at least 24 characters, and persist the mode in `render.yaml` to avoid Blueprint reconciliation. Keep HTTPS enabled. Basic authentication is not individual account authentication. Public mode exposes anonymous planner and discovery endpoints; provider account routes still require OAuth. Basic rate limiting is included in the multi-user update, not a complete security audit.

The VPS deployment is independent of Render; do not set `ERP_RENDER_HOSTED=true` for the existing VPS startup. Browser storage is origin-specific; export important routes before moving between deployments.

### Multi-user deployment acceptance

All five production acceptance checks passed by user report on December 7, 2026: guest preservation, OAuth identity/import/save, disconnect/reconnect restoration, independent accounts, and map/health. All four profile UI checks also passed: themed copy dialog, cancellation, preservation of originals and profile alignment. No new mandatory environment variables or dependencies are introduced.

## Security and readiness

Render serves the built frontend and API on one HTTPS origin when `ERP_RENDER_HOSTED=true`. `ERP_ACCESS_MODE=public` permits anonymous planner access; private mode (the runtime default) requires `ERP_ACCESS_USER` and `ERP_ACCESS_PASSWORD` (at least 24 characters). Ride with GPS routes still require individual OAuth authorization. `/healthz` is the generic hosted readiness probe; `/api/v1/health` reports database status. The database-free response is HTTP 200 with `database: not_configured` and `postgis: null`. The hosted referrer policy is `strict-origin-when-cross-origin` for OpenStreetMap tiles.

This is not a general-purpose multi-tenant route-storage API. Browser workspaces are not server-enforced access control. Keep secrets secure and review proxy trust, database TLS, backups, migrations and operational controls as applicable. See [Render deployment](https://github.com/georgedias/route_planner/blob/v1.2.0/README.md#public-render-deployment) and [frontend workspace guidance](https://github.com/georgedias/route_planner/blob/v1.2.0/apps/web/README.md#guest-and-connected-workspaces).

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

## v1.0.1 production acceptance

On December 10, 2026, v1.0.1 was accepted as the then-current production baseline by user report: all six regression/deployment checks, eight production smoke checks and eight release publication checks passed. Both npm audits reported zero vulnerabilities. This does not establish container vulnerability status. The verified production commit was tagged and the stable GitHub release published; v1.0.0 remains preserved. No independent live verification is claimed.

## v1.1.0 release verification

The stable release was published on December 10, 2026. Production commit: `998bd3c331150b655b8e2ecf099c52a9f0580c19`; build timestamp: `2026-12-10T20:03:05.027Z`; API environment: `hosted`. The production health and version endpoints returned HTTP 200 with the expected revision. For v1.1.0, the release tag identifies the deployed commit, not the main merge commit. The previous v1.0.0 and v1.0.1 tags remain preserved by acceptance.

Verification: 175/175 automated tests passed; 38/38 release requirements passed or accepted by disposition; 16/16 UI checks and 28/28 production smoke checks accepted. Dependency audits and the single Render deployment were accepted by the maintainer. No new database or infrastructure was introduced. Browser workflows and release publication are maintainer-confirmed.

### Performance dispositions

| Metric | v1.0.1 | v1.1.0 |
|---|---:|---:|
| Main application JS (kB) | 1157.37 | 113.38 |
| Comparable eager JS gzip (kB) | 317.95 | 315.40 |
| Observed frontend build (s) | 6.08 | 3.02 |

Framework and MapLibre bundles are separated; Help and About are deferred. The main chunk reduction of 90.20% is not a total download reduction. The 0.80% compressed eager JS reduction falls short of the 15% objective; total generated assets increased approximately 0.58% using rounded build output. Both deviations are accepted. The MapLibre chunk warning remains. Startup median was 100 ms in both small samples; no controlled startup or map-rendering benchmark is claimed.

[Official v1.1.0 release](https://github.com/georgedias/route_planner/releases/tag/v1.1.0)

The root build generates shared metadata for both workspaces; Render supplies the Git revision through the Docker build argument. Verify `/api/v1/version` against the deployed commit.

## v1.2.0 production configuration and verification

The existing service uses repository-root context (`.`), a blank Root Directory, `deployment/render/Dockerfile`, and `node:26-bookworm-slim` for build and runtime. No Docker command override is required. Auto-Deploy is Off. The exact runtime Node patch version was not recorded.

| Setting | Scope | Purpose |
|---|---|---|
| `ORS_ROUTING_ENABLED=true` | Backend runtime | Enable production cycling routing |
| `ORS_API_KEY` | Backend runtime secret | HeiGIT credential (alternative: `HEIGIT_API_KEY`) |
| `ORS_BASE_URL` | Backend runtime, optional | Defaults to `https://api.heigit.org/openrouteservice` |
| `VITE_WEB_ANALYTICS_ENABLED=true` | Frontend Docker build | Explicitly enable optional production analytics |
| `VITE_CLOUDFLARE_ANALYTICS_TOKEN` | Frontend Docker build | Cloudflare-issued public site identifier |

Do not put routing or OAuth secrets in Vite variables. The Dockerfile declares analytics ARG and ENV values before `npm run build`; changing analytics configuration requires rebuilding the frontend image. Keep analytics disabled by default in independent builds. See [[Web-Analytics-and-Privacy]].

On December 17, 2026 the maintainer confirmed manual deployment of `1b30ee114d3e0ba6be9d3b5acb3cabaf3a9acf52`, frontend and backend version 1.2.0, build UTC `2026-12-17T20:58:53.717Z`, successful health responses and normal application operation. Live routing, Ride with GPS account and URL imports, and Cloudflare reporting were subsequently accepted by the maintainer. The preceding production commit `998bd3c331150b655b8e2ecf099c52a9f0580c19` is the recorded rollback baseline. Rollback availability should be checked in Render before future changes; rollback of application code does not necessarily restore environment settings.

Verify `/healthz`, `/api/v1/health`, `/api/v1/version`, About metadata, routing and OAuth workflows, and analytics behavior after future deployments. Health alone does not establish upstream integration availability. [Official v1.2.0 release](https://github.com/georgedias/route_planner/releases/tag/v1.2.0).
