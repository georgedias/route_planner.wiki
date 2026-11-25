Welcome to the route_planner wiki!

Application modes: Local and Hosted

### Local mode
- No login or account required.
- No backend or PostgreSQL required.
- Routes automatically save in the browser using IndexedDB, with localStorage as a fallback.
- Imported GPX/TCX geometry and checkpoint changes persist after closing and reopening the application.
- Added a LOCAL MODE indicator.

### Shared domain model

Moved the route domain types into:

packages/shared/src/route.ts

The existing Vue route store continues to handle the calculations. Both local and hosted modes will use the same route model and calculation logic.

I preserved the canonical kilometre storage, original waypoint names, Finish checkpoint typing, and MapLibre attribution configuration.

### Hosted backend foundation (scaffolded)
Added a separate NestJS 11 backend under server/.
- REST API with /api/v1 prefix.
- PostgreSQL connection through TypeORM.
- PostGIS health check.
- Initial database schema for users, sessions, OAuth connections, routes, checkpoints and preferences.
- Route geometry stored as PostGIS LineString.
- Docker Compose configuration for local PostGIS development.
- Hosted route repository adapter contract.
Important: Authentication, account registration, ownership enforcement and actual hosted route endpoints are not implemented yet. The API should not be exposed publicly until those security controls are complete.

### Ride with GPS
The architecture now accounts for both:
- Hosted OAuth connections belonging to individual registered users.
- An optional local companion service for users who want Ride with GPS without creating a planner account.
The actual OAuth connection and route retrieval remain a subsequent milestone. The Ride with GPS button remains disabled until that integration is implemented and its local callback configuration is verified.
