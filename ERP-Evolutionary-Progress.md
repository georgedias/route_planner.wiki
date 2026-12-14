The Endurance Route Planner (ERP) releases process and progress is documented here.

## [v1.0.0 - Initial Release](https://github.com/georgedias/route_planner/releases#release-v1.0.0)

ERP initial release provides the base capabilities [see release notes]()

## [v1.0.1 — Security Maintenance Release](https://github.com/georgedias/route_planner/releases#release-v1.0.1)

This release is a consolidated security maintenance release that strengthens application security, improves operational resilience, and preserves the functionality established in the initial v1.0.0 production release.

## [v1.1.0 - Consolidated Performance and Functional Enhancements](https://github.com/georgedias/route_planner/releases#release-v1.1.0)

This release introduces consolidated performance improvements, enhanced application version identification, synchronized elevation units, improved Ride with GPS route library pagination, and user interface refinements.

### Operations Monitor
The ERP application [System Status](https://stats.uptimerobot.com/Jokvybmb5b) can now be monitor, where the Application, API, and Documentations hosted capabilities are verified to be operational.

### API Additions

See [[ERP-API]] for existing API documentation.

#### Version
The following endpoint was added: `GET /api/v1/version` returns HTTP 200 with: `Cache-Control: no-store`. 

Fields: 
  `name`, `version`, `buildDate` (UTC ISO timestamp or null), `commit` (Git revision or null), and `environment` (`hosted`, `production`, or `local`). 

#### Ride with GPS (modifications)
Route library requests may specify `pageSize=10|25|50|100` and `refresh=0|1`

Invalid options return 400. Omitting pageSize retains legacy 100-route pages. The UI explicitly requests 25 by default.

Example: `GET /api/v1/integrations/ridewithgps/routes?page=1&pageSize=25&source=all&visibility=all`.

* Authentication remains required; unauthenticated requests return 401.
* Eligible explicit-page-size requests use in-memory snapshots scoped to session, verified account and source, with 60-second TTL, up to 20 snapshots and 512 KiB serialized data per snapshot.
* Identity is validated before reuse.
* Refresh bypasses completed snapshots; identical in-flight retrievals may coalesce.
* Disconnect and authorization failures invalidate relevant snapshots; incomplete retrievals retain warnings and are not cached as complete.
* This is not durable route storage or a distributed cache.

---

## Release management

Develop from `main`; promote approved application releases to `deployment/render`. Preserve all three stable tags. Documentation-only changes remain separate from production deployment.
