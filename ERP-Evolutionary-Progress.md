The Endurance Route Planner (ERP) releases process and progress is documented here.

## [v1.0.0 - Initial Release](https://github.com/georgedias/route_planner/releases#release-v1.0.0)

ERP initial release provides the base capabilities [see release notes](https://github.com/georgedias/route_planner/releases/tag/v1.0.0)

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

## [v1.2.0 — Consolidated Enhancements](https://github.com/georgedias/route_planner/releases/tag/v1.2.0)

Released in December 2026 and deployed to Render on December 17. Adds checkpoint-driven route modification, occurrence-aware anchors, live HeiGIT cycling routing, comparative distances, preview, durable Apply/Undo, collapsible elevation profile, searchable Help and optional privacy-oriented Cloudflare Web Analytics. See [[Route-Modification]], [[Web-Analytics-and-Privacy]] and [[Deployment]].

Implementation history: [Issue #4](https://github.com/georgedias/route_planner/issues/4), [PR #7](https://github.com/georgedias/route_planner/pull/7), [Issue #8](https://github.com/georgedias/route_planner/issues/8), [PR #9](https://github.com/georgedias/route_planner/pull/9). The maintainer reported 284 automated tests passing before release; production integration acceptance is recorded separately. Test counts are not code coverage.

## Release management

Develop from `main`; promote approved application releases to `deployment/render`. Preserve existing stable tags, including v1.2.0. The v1.2.0 release tag identifies the main release commit; the deployment merge has identical source content. Documentation-only changes remain separate from production deployment.
