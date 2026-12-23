# Public API access architecture

<img width="678" height="565" alt="image" src="https://github.com/user-attachments/assets/df1259a3-b45c-471f-859e-b5e38465949c" />


## Endpoint access classification

|Endpoint | Access requirement
|-- | --
|/ | Public
|/healthz | Public — generic hosting health check
|/api/v1/health | Public — application health
|/api/v1/version | Public — build metadata
|/api/v1/routing/status | Service access policy — routing configuration status
|/api/v1/routing/leg | Service access policy — rate limited, routing must be enabled
|/api/v1/rest-stops/search | Public — rate limited
|/api/v1/pois/search | Public in public access mode — rate limited; approved geographic provider required |
|/api/v1/integrations/ridewithgps/connect | Public — rate limited
|/api/v1/integrations/ridewithgps/callback | Valid OAuth state and authorization code
|/api/v1/integrations/ridewithgps/status | Session status check
|/api/v1/integrations/ridewithgps/identity | Valid session for account information
|/api/v1/integrations/ridewithgps/routes | Valid OAuth session
|/api/v1/integrations/ridewithgps/routes/:id | Valid OAuth session
|/api/v1/integrations/ridewithgps/disconnect | Trusted origin and request marker; session used for revocation

### The application configures CORS using an explicit origin list:
```typescript
app.enableCors({
  origin: webOrigin.split(',').map((origin) => origin.trim()),
  credentials: true
})
```

Control | Assessment
-- | --
Configured origin allowlist | Implemented
Credentialed browser requests | Supported
Unrestricted wildcard origin | Not hardcoded
OAuth disconnect origin validation | Implemented
Production same-origin deployment | Established
Runtime origin configuration validation | Improvement opportunity

### The production configuration is:
```typescript
WEB_ORIGIN=https://endurance-route-planner.onrender.com
```

### API input validation and resource protection
The NestJS application implements a global validation pipe:
```typescript
app.useGlobalPipes(
  new ValidationPipe({
    whitelist: true,
    transform: true
  })
)
```
This provides validation and transformation for endpoints using appropriately decorated DTO classes. It does not automatically validate TypeScript interfaces at runtime.

## Production cycling routing

`GET /api/v1/routing/status` returns `{ "enabled": true }` when routing is explicitly enabled and a key is configured; it is not an upstream authentication probe.

`POST /api/v1/routing/leg` accepts JSON with `from` and `to` longitude/latitude pairs, for example:

```json
{"from":[-96.56,38.16],"to":[-96.55,38.16]}
```

The API validates distinct finite coordinates and bounds, requests road-cycling GeoJSON from the official HeiGIT HTTPS endpoint, and returns `coordinates`, `elevations` (meters or null), and optional sanitized `warnings`. The server uses a 15-second cancellation timeout and bounded upstream responses. Disabled routing returns 503; invalid endpoints return 400; provider failures are mapped to controlled errors, including 429 for quota exhaustion and 504 for timeout. Provider credentials and raw error bodies are not returned. The frontend validates geometry and enforces a 50 m endpoint tolerance. See [[Route-Modification]].

Cloudflare analytics is a browser-to-provider integration, not an ERP API endpoint. See [[Web-Analytics-and-Privacy]].


## Enhanced POI Discovery

`POST /api/v1/pois/search` accepts a structured search request using the shared POI catalog, selected scope, geometry and physical radius. The server validates the request, plans bounded sections, selects coverage-qualified Overpass providers, classifies failures and returns normalized facilities, coverage progress, warnings, freshness and retrieval metadata. Complete, partial, unavailable and failed responses are distinct; an empty complete response is not proof of real-world absence.

The configured registry supports up to eight ordered approved HTTPS endpoints. Coverage is global, one rectangle or a set of up to 32 rectangles. Selection uses buffered original and transmitted geometry, not browser location. Provider attempts (including retry/failover) are limited to four per search, with shared rate limits and deadlines; only complete results are cached. Traditional `POST /api/v1/rest-stops/search` remains separate.

No route mutation or Auto Compute service is provided by this endpoint. The frontend owns checkpoint planning and Apply/Undo. See [[POI-Discovery]], [[Deployment]] and the [API README](https://github.com/georgedias/route_planner/blob/9ea78ff1784d26b6e844a69b0ae42336ca33571f/apps/api/README.md) for the request contract and operational configuration.
