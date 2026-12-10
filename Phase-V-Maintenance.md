# Phase V — Maintenance and enhancements

On December 10, 2026, v1.0.1 was accepted as the then-current production baseline by user report: all six regression/deployment checks, eight production smoke checks and eight release publication checks passed. Both npm audits reported zero vulnerabilities. This does not establish container vulnerability status. The verified production commit was tagged and the stable GitHub release published; v1.0.0 remains preserved. No independent live verification is claimed.

Phases I–IV remain closed. The initial v1.0.0 public release was accepted December 7, 2026. The earlier Phase III baseline passed 157 tests; this is not a v1.0.1 test count.

| Workstream | Status |
|---|---|
| V-A | Initial monitoring activities accepted; ongoing |
| V-B | Initial issue management accepted; ongoing |
| V-C | Closed; ongoing security maintenance |
| V-D | v1.1.0 published; documentation and formal closeout underway |
| V-E | Configurable map providers (ERP-ENH-001) |
| V-F | Server persistence and cross-device sync (ERP-ENH-002/003) |
| V-G | UX and duplicate prevention (ERP-ENH-004) |
| V-H | Ongoing release management |

## Security disposition

| Identifier | Activity | Disposition |
|---|---|---|
| ERP-SEC-001 | OAuth PKCE support | Open |
| ERP-SEC-002 | Stateless session revocation | Accepted residual risk |
| ERP-SEC-003 | Disconnect and session cleanup | Resolved |
| ERP-SEC-004 | HTTP headers | Partial; CSP and HSTS ownership remain |
| ERP-SEC-005 | Trusted origins | Resolved |
| ERP-SEC-006 | Overpass response safeguards | Resolved |
| ERP-SEC-007 | Log sanitization | Resolved |
| ERP-SEC-008 | Container vulnerability scanning | Open |
| ERP-SEC-009 | Database TLS verification | Deferred to V-F before activation |
| ERP-SEC-010 | Request body limits | Resolved |
| ERP-ENH-005 | Rate limiting and proxy trust | Partial; topology validation remains |

Five resolved, two partial, two open, one accepted residual risk and one deferred. Security maintenance continues. Keep the database disabled until approved.

## Operations

[System Status](https://stats.uptimerobot.com/Jokvybmb5b): three five-minute availability monitors accepted December 8, 2026. Review resources, logs and issues weekly, OAuth monthly and after changes, and credential security quarterly. Availability monitors do not exercise authenticated workflows. ERP-ENH-006 is closed.

## v1.1.0 enhancements

- ERP-ENH-007: Select the application branding to open About; the footer displays the version. About provides build date, revision, operating mode and project links; close with the close button or Escape.
- ERP-ENH-008: Miles use feet for elevation; kilometers use meters. Elevation statistics and interactive profile labels update immediately without changing canonical meter data or route geometry. Gradient remains a percentage.
- ERP-ENH-009: Ride with GPS supports 10, 25, 50 or 100 routes per page (default 25), saved preference, search and Source/Visibility filters. Changing filters or page size resets pagination. Refresh retrieves a fresh library; eligible requests reuse bounded snapshots.
- ERP-PERF-001: Separate framework and mapping bundles and defer Help and About loading.

## v1.1.0 release verification

The stable release was published on December 10, 2026. Production commit: `998bd3c331150b655b8e2ecf099c52a9f0580c19`; build timestamp: `2026-12-10T20:03:05.027Z`; API environment: `hosted`. The production health and version endpoints returned HTTP 200 with the expected revision. The release tag identifies the deployed commit, not the main merge commit. The previous v1.0.0 and v1.0.1 tags remain preserved by acceptance.

Verification: 175/175 automated tests passed; 38/38 release requirements passed or accepted by disposition; 16/16 UI checks and 28/28 production smoke checks accepted. Dependency audits and the single Render deployment were accepted by the maintainer. No new database or infrastructure was introduced. Browser workflows and release publication are maintainer-confirmed.

### Performance dispositions

| Metric | v1.0.1 | v1.1.0 |
|---|---:|---:|
| Main application JS (kB) | 1157.37 | 113.38 |
| Comparable eager JS gzip (kB) | 317.95 | 315.40 |
| Observed frontend build (s) | 6.08 | 3.02 |

Framework and MapLibre bundles are separated; Help and About are deferred. The main chunk reduction of 90.20% is not a total download reduction. The 0.80% compressed eager JS reduction falls short of the 15% objective; total generated assets increased approximately 0.58% using rounded build output. Both deviations are accepted. The MapLibre chunk warning remains. Startup median was 100 ms in both small samples; no controlled startup or map-rendering benchmark is claimed.

[Official v1.1.0 release](https://github.com/georgedias/route_planner/releases/tag/v1.1.0)

## Release management

Develop from `main`; promote approved application releases to `deployment/render`. Preserve all three stable tags. Documentation-only changes remain separate from production deployment.
