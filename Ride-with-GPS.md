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
