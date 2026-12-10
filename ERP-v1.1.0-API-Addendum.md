# ERP v1.1.0 API addendum

See [[ERP-API]] for existing API documentation.

## v1.1.0 API additions

`GET /api/v1/version` returns HTTP 200 with `Cache-Control: no-store`. Fields: `name`, `version`, `buildDate` (UTC ISO timestamp or null), `commit` (Git revision or null), and `environment` (`hosted`, `production`, or `local`). The deployed v1.1.0 response identifies environment `hosted`, revision `998bd3c331150b655b8e2ecf099c52a9f0580c19` and build date `2026-12-10T20:03:05.027Z`. No secrets are included.

Route library requests may specify `pageSize=10|25|50|100` and `refresh=0|1`; invalid options return 400. Omitting pageSize retains legacy 100-route pages. The UI explicitly requests 25 by default. Example: `GET /api/v1/integrations/ridewithgps/routes?page=1&pageSize=25&source=all&visibility=all`. Authentication remains required; unauthenticated requests return 401. Eligible explicit-page-size requests use in-memory snapshots scoped to session, verified account and source, with 60-second TTL, up to 20 snapshots and 512 KiB serialized data per snapshot. Identity is validated before reuse. Refresh bypasses completed snapshots; identical in-flight retrievals may coalesce. Disconnect and authorization failures invalidate relevant snapshots; incomplete retrievals retain warnings and are not cached as complete. This is not durable route storage or a distributed cache.
