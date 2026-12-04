## Ride with GPS OAuth
<img width="747" height="776" alt="image" src="https://github.com/user-attachments/assets/14e4ee83-8226-4212-bb15-1d90256379de" />

### The backend implementation is organized into three primary files (apps/api/scr/ride-with-gps/):
|Source file | Responsibility
|-- | --
|ride-with-gps.module.ts | NestJS module registration
|ride-with-gps.controller.ts | REST endpoints and OAuth callback
|ride-with-gps.service.ts | Authorization, encryption, session handling and upstream API requests

### All integration endpoints use the base path /api/v1/integrations/ridewithgps
|Method | Endpoint | Purpose
|-- | -- | --
|GET | /connect | Generate OAuth authorization URL and state cookie
|GET | /callback | Validate state and exchange authorization code
|GET | /status | Determine whether a local integration session exists
|GET | /routes | List, search and paginate routes
|GET | /routes/:id | Retrieve route details
|POST | /disconnect | Attempt token revocation and clear session cookie


## OAuth Authorization Workflow

<img width="676" height="824" alt="image" src="https://github.com/user-attachments/assets/b71a596a-6223-49c9-81af-fb74c0884fbe" />



Ride with GPS functions in [apps/web/src/App.vue](https://github.com/georgedias/route_planner/blob/8926b9e472c30841282206650723c5f789ac8bee/apps/web/src/App.vue?utm_source=chatgpt.com)

|Function | Assessment
|-- | --
|rwgpsRequest() | Includes session cookies and parses API errors
|openRideWithGps() | Checks connection and loads routes
|connectRideWithGps() | Redirects to OAuth authorization
|disconnectRideWithGps() | Clears frontend connection state
|loadRideWithGpsRoutes() | Supports search and pagination
|importRideWithGpsRoute() | Converts provider data into GPX
|Route import persistence | Reuses existing route store
|Map fitting | Calls existing fitRoute()

### Route Import Architecture (from Ride with GPS)

<img width="672" height="655" alt="image" src="https://github.com/user-attachments/assets/4b52f6f4-66f7-4a3f-9933-f41ed1446c3d" />

<img width="718" height="427" alt="image" src="https://github.com/user-attachments/assets/5005b004-cece-4662-857b-65a4aa3a3dd7" />


