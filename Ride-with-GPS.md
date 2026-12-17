# Ride with GPS OAuth

ERP v1.2.0 uses one server-side registered OAuth application; each rider authorizes their own account. The integration is import-only.

Source: [apps/api/src/ride-with-gps](https://github.com/georgedias/route_planner/blob/v1.2.0/apps/api/src/ride-with-gps) (module, controller and service), and frontend `rideWithGpsClient.ts`, `rideWithGps.ts`, `rideWithGpsImport.ts`, `workspace.ts` and `App.vue`.

| Method | Endpoint (under `/api/v1/integrations/ridewithgps`) | Purpose |
|---|---|---|
| GET | `/connect` | Authorization URL and state cookie |
| GET | `/callback` | Verify state, exchange code and redirect |
| GET | `/status` | Local session status |
| GET | `/identity` | Authenticated account ID and name, or null |
| GET | `/routes` | Search, filter and paginate authorized routes |
| GET | `/routes/:id` | Route detail for import |
| POST | `/disconnect` | Attempt revocation and clear session |

## OAuth Operational Workflow

```mermaid
sequenceDiagram
 actor Rider
 participant ERP
 participant API
 participant RWGPS
 Rider->>ERP: Connect
 ERP->>API: Request authorization URL
 API-->>ERP: URL and state cookie
 ERP->>RWGPS: Authorize own account
 RWGPS->>API: Callback with code and state
 API->>RWGPS: Exchange code
 API-->>ERP: Encrypted session cookie and redirect
 ERP->>API: Resolve identity
 ERP->>ERP: Restore account workspace
```

## OAuth Operational Architecture

<img width="953" height="694" alt="image" src="https://github.com/user-attachments/assets/2e83a539-bafe-4db5-a807-36a40ef56fa5" />

## Ride with GPS integration configuration

The integration is import-only. Configure the following on the secure API host:

| Variable | Purpose |
|---|---|
| `RWGPS_API_KEY` | API client identification |
| `RWGPS_CLIENT_ID` | OAuth client ID |
| `RWGPS_CLIENT_SECRET` | OAuth client secret |
| `RWGPS_REDIRECT_URI` | Registered callback URI, e.g. `https://api.example.com/api/v1/integrations/ridewithgps/callback` |
| `RWGPS_RETURN_URL` | Frontend return URL |
| `RWGPS_SESSION_ENCRYPTION_KEY` | Session encryption secret |
| `RWGPS_STATE_SECRET` | OAuth state secret |

Generate the last two independently using `openssl rand -base64 32`. Keep all secrets out of frontend environment variables and source control. Register the exact callback URI with Ride with GPS. Set `WEB_ORIGIN` to the exact frontend origin(s), comma-separated if needed. Serve deployed services over HTTPS, preferably on same-site frontend and API domains.

The API handles OAuth token exchange and read-only route listing/detail retrieval; the browser receives an encrypted HttpOnly session cookie. No route writes or synchronization are supported. This integration does not provide ERP account authentication or hosted route persistence. One registered OAuth client serves all users; individual users authorize their own Ride with GPS accounts, not their own developer credentials. The public Render deployment and database-disabled health response were confirmed on December 7, 2026, before the multi-user update. The subsequent five multi-user production acceptance checks passed by user report on December 7, 2026.

### Account identity and workspace checks

`GET /api/v1/integrations/ridewithgps/identity` returns `{account: null}` when disconnected or `{account: {id, name}}` for the authenticated account, using the provider current-user endpoint. The new frontend sends `x-erp-account` on route and disconnect requests; the API checks it against the authenticated identity. Legacy clients omitting the header retain existing behavior. Identity lookup adds an upstream request and can fail independently of the local session status. No ERP account database is created.

### Route library and security hardening

`GET /api/v1/integrations/ridewithgps/routes` accepts `page`, `search`, `source` (`all`, `account`, `pinned`) and `visibility` (`all` or a provider visibility value). The service combines `/api/v1/routes.json` and `/api/v1/collections/pinned.json`, excludes activities, deduplicates by route ID, filters and sorts before returning pages of 10, 25, 50 or 100 (legacy default 100 when pageSize is omitted). Metadata includes pagination, warnings and visibility options. Account retrieval is bounded to 1,000 records; warnings indicate incomplete retrieval. `GET /api/v1/integrations/ridewithgps/routes/:id` retrieves an authorized route for import, including direct URL/ID imports. No general collection browsing is implemented.

OAuth state expires after ten minutes; encrypted sessions have a server-enforced 30-day maximum. Upstream requests are bounded by timeouts. Disconnect requires a trusted Origin and `x-erp-request: 1`; the response distinguishes local disconnection from confirmed revocation. Production cookies use Secure, HttpOnly and SameSite=Lax. Prefer same-origin deployment or compatible same-site HTTPS domains; cross-site cookie behavior remains a deployment acceptance requirement. Both secrets must be independent base64-encoded 32-byte values. OAuth configuration is required when using the integration, not for basic API startup.

## API rate limiting (optional configuration)

Rate limiting is enabled automatically in local, Render and VPS API processes. No additional Render environment variables are required. Set an override only when needed; values must be positive safe integers (requests per minute). Missing or invalid values use the defaults.

| Environment variable | Default | Endpoint category |
|---|---:|---|
| `ERP_RATE_CONNECT_PER_MINUTE` | 10 | OAuth connect |
| `ERP_RATE_CALLBACK_PER_MINUTE` | 20 | OAuth callback |
| `ERP_RATE_STATUS_PER_MINUTE` | 60 | Connection status |
| `ERP_RATE_IDENTITY_PER_MINUTE` | 60 | Account identity |
| `ERP_RATE_ROUTES_PER_MINUTE` | 20 | Route library |
| `ERP_RATE_ROUTE_PER_MINUTE` | 30 | Individual route |
| `ERP_RATE_DISCONNECT_PER_MINUTE` | 10 | Disconnect |
| `ERP_RATE_REST_PER_MINUTE` | 15 | Rest stop endpoints |

The limiter uses fixed one-minute windows per client IP and category, with a per-process global category ceiling of 20 times the configured limit and a maximum of 10,000 client/category buckets per window. Exceeding a limit returns HTTP 429 with `Retry-After` (seconds until the next window). Health endpoints and OPTIONS requests are exempt. Counters reset on process restart; this is not distributed rate limiting. The separate Overpass six-upstream-attempts-per-minute limit still applies.

`ERP_TRUST_PROXY_HOPS` is optional: unset or 0 leaves Express proxy trust disabled; integers 1–5 enable that number of trusted hops. Behind Render or a VPS reverse proxy, users may share a socket-peer bucket by default. Do not enable proxy trust until the actual proxy topology and forwarded-header handling have been verified; incorrect trust can permit spoofing. No proxy hop count is prescribed for Render.

For example, to increase only the route-library limit, set `ERP_RATE_ROUTES_PER_MINUTE=40` in Render Environment and save/deploy. Keep the defaults initially. No Redis or database is needed.

## Import workflow

Browse account or pinned routes, or import by supported route URL/ID. Provider data is converted into GPX and passed through the existing import workflow; the map fits the imported route and autosave persists it in the current workspace. No provider writes or synchronization. See [[Routes-Storage-Architecture]].

## v1.1.0 API additions

`GET /api/v1/version` returns HTTP 200 with `Cache-Control: no-store`. Fields: `name`, `version`, `buildDate` (UTC ISO timestamp or null), `commit` (Git revision or null), and `environment` (`hosted`, `production`, or `local`). The deployed v1.1.0 response identifies environment `hosted`, revision `998bd3c331150b655b8e2ecf099c52a9f0580c19` and build date `2026-12-10T20:03:05.027Z`. No secrets are included.

Route library requests may specify `pageSize=10|25|50|100` and `refresh=0|1`; invalid options return 400. Omitting pageSize retains legacy 100-route pages. The UI explicitly requests 25 by default. Example: `GET /api/v1/integrations/ridewithgps/routes?page=1&pageSize=25&source=all&visibility=all`. Authentication remains required; unauthenticated requests return 401. Eligible explicit-page-size requests use in-memory snapshots scoped to session, verified account and source, with 60-second TTL, up to 20 snapshots and 512 KiB serialized data per snapshot. Identity is validated before reuse. Refresh bypasses completed snapshots; identical in-flight retrievals may coalesce. Disconnect and authorization failures invalidate relevant snapshots; incomplete retrievals retain warnings and are not cached as complete. This is not durable route storage or a distributed cache.

## v1.2.0 compatibility

The import-only integration and browser workspace model are retained. The maintainer confirmed production OAuth connection, account route retrieval and URL import after the v1.2.0 deployment. Imported routes can be modified locally using [[Route-Modification]]; ERP does not write modifications back to Ride with GPS. Optional analytics is independent of OAuth; see [[Web-Analytics-and-Privacy]].
