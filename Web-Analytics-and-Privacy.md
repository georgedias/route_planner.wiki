# Web Analytics and Privacy

ERP optionally integrates Cloudflare Web Analytics for aggregate hosted application traffic and real-user performance measurements. It is not required for route planning, authentication or persistence. The project website is a separate static documentation surface; this integration does not add analytics to it.

## Configuration and lifecycle

| Frontend build variable | Default | Enabled deployment |
|---|---|---|
| `VITE_WEB_ANALYTICS_ENABLED` | `false` | `true` |
| `VITE_CLOUDFLARE_ANALYTICS_TOKEN` | empty | Cloudflare-issued 32-character hexadecimal site token |

The token is a public frontend identifier, not a server credential. Do not commit deployment-specific values. The initializer in `apps/web/src/services/webAnalytics.ts` runs after application mount, requires a production build and explicit enablement, validates the token, and avoids duplicate insertion. It adds an asynchronous module script with ID `erp-cloudflare-web-analytics` from `https://static.cloudflareinsights.com/beacon.min.js`. Synchronous initialization failures are caught. The script sends measurements to `https://cloudflareinsights.com/cdn-cgi/rum`. The Docker build arguments must be set before frontend compilation; changes require a rebuild. See [[Deployment]].

## Data and privacy boundaries

The observed production payload included page URL, page-load identifier, site token, browser information, timing and memory measurements. The dashboard reports aggregate visits, page views, referrers, country, browser, operating system, device and performance metrics. The provider can observe network metadata such as IP addresses during requests; this is not a claim of complete anonymity.

ERP does not explicitly send route geometry, GPX/TCX contents, checkpoint names, OAuth credentials or account details to the analytics initializer. No analytics-specific cookies were observed in the maintainer's production checks; page-load identifiers changed between full reloads. This is a bounded observation, not a guarantee about all future third-party script behavior. Keep sensitive data out of page URLs. Browser storage and OAuth cookies are separate from analytics. See [[Routes-Storage-Architecture]] and [[Ride-with-GPS]].

## Reporting limitations and failure isolation

Visits and page views are not exact counts of unique people or concurrent users. Browser privacy controls and blockers may prevent collection. Internal SPA navigation generated additional analytics measurements in the maintainer's test; not every internal view or action is necessarily a distinct page view. No custom feature-event tracking or presence heartbeat is implemented.

Analytics blockers and browser privacy controls may prevent reporting. Planning remains available if analytics fails; use the provider dashboard to review aggregate trends.

See [Cloudflare Web Analytics documentation](https://developers.cloudflare.com/web-analytics/) for measurement and privacy guidance. Monitor trends rather than treating small samples as benchmarks.
