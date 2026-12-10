# Phase V — Maintenance and enhancements

On December 10, 2026, v1.0.1 was accepted as the official production baseline by user report: all six regression/deployment checks, eight production smoke checks and eight release publication checks passed. Both npm audits reported zero vulnerabilities. This does not establish container vulnerability status. The verified production commit was tagged and the stable GitHub release published; v1.0.0 remains preserved. No independent live verification is claimed.

Phases I–IV remain closed. The initial v1.0.0 public release was accepted December 7, 2026. The earlier Phase III baseline passed 157 tests; this is not a v1.0.1 test count.

| Workstream | Status |
|---|---|
| V-A | Initial monitoring activities accepted; ongoing |
| V-B | Initial issue management accepted; ongoing |
| V-C | Security implementation and release accepted; documentation closeout pending |
| V-D | Next: performance assessment and consolidated v1.1.0 |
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

## Approved next release

| Identifier | Approved v1.1.0 scope |
|---|---|
| ERP-PERF-001 | Frontend bundle optimization; targets after baseline assessment |
| ERP-ENH-007 | About dialog, build metadata and API version endpoint |
| ERP-ENH-008 | Elevation units synchronized with distance units (mi/ft, km/m) |
| ERP-ENH-009 | Ride with GPS page sizes 10, 25, 50, 100; default 25 |

All 28 functional enhancement acceptance criteria remain approved. Implementation follows V-C documentation acceptance and V-D baseline assessment. Plan one consolidated implementation, regression cycle and production deployment, subject to defect correction. Provider pagination capabilities must be assessed before implementation. These features are not yet released.

## Release management

Develop from `main`, verify changes, merge accepted changes to `main` and promote application releases to `deployment/render`. Preserve v1.0.0 and v1.0.1 tags. Documentation-only changes need not trigger a Render deployment. Use semantic versioning and keep the three repository READMEs current.

[Official release](https://github.com/georgedias/route_planner/releases/tag/v1.0.1) · [Repository README](https://github.com/georgedias/route_planner/blob/main/README.md)
