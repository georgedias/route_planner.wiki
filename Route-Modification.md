# Route Modification

ERP relocates existing eligible checkpoints to discovered or custom destinations and supports inserting a new stop from a discovered POI without relocating an existing checkpoint. Finish is excluded from automatic relocation selection; delete checkpoints through the Checkpoints panel. See in-application Help.

## Strategies and traversal anchors

| Strategy | Anchor model | Distance reconciliation |
|---|---|---|
| Out-and-back | Same departure and return traversal occurrence | Original affected distance zero; added detour increases route length |
| Localized reroute | Departure and rejoin occurrences bracketing the affected portion | Replacement minus original affected distance; signed change |

Anchors identify traversal occurrences using cumulative distance and geometry point index, not just coordinates. This distinguishes repeated positions on loops and overlapping paths. Neighboring checkpoint boundaries constrain selection. Destination sources include discovered places, entered coordinates and map selection. Changing destination or anchors invalidates the previous calculation.

## Production routing architecture

```mermaid
flowchart LR
 D[Modification draft] --> P[Production routing adapter]
 P --> A[NestJS routing API]
 A --> H[HeiGIT road cycling]
 H --> A --> P --> C[Candidate reconciliation]
 C --> V[Map preview]
 V --> T[Apply or cancel]
```

The server uses `ORS_ROUTING_ENABLED=true` and `ORS_API_KEY` (or `HEIGIT_API_KEY`). The optional `ORS_BASE_URL` defaults to `https://api.heigit.org/openrouteservice`. Requests target the official HTTPS cycling-road GeoJSON endpoint. Credentials remain on the backend; route leg coordinates are sent to the provider for calculation. See [[ERP-API]] and [[Deployment]].

Production legs are validated and may include short off-network access links within 50 m endpoint tolerance. Provider warning 4 indicates detailed road access restriction information may be unavailable. Verify access and safety independently; cycling-road geometry is not a guarantee of gravel suitability. Missing elevation points are disclosed and gain may be partial. Test geometry is explicitly identified and cannot be applied; provider failure does not silently fall back to applicable test geometry.

## Reconciliation and preview

The candidate includes original and proposed checkpoint and target distances and signed changes. A synchronized target follows the candidate route length; an independent target is preserved. Checkpoint distance measures traversal to the destination, not necessarily the entire detour. Display rounding can cause small differences between displayed values and the signed change calculated from full precision.

The preview retains the original route in blue, proposed geometry in dashed green and affected original geometry in dashed amber, with anchor and destination markers and visibility controls. The active route is unchanged until Apply. Edit returns to the draft; Cancel discards the preview.

## Apply, Undo and persistence

Apply validates the current snapshot and candidate, persists before activation and reconciles route, checkpoint and elevation data. Stale drafts and invalid geometry are rejected. Undo restores the original snapshot if no intervening edits invalidate it; it is single-level and session-scoped. Applied route state survives reload, but Undo is not a persistent history. See [[Routes-Storage-Architecture]].

## Add a new planned stop from a discovered POI

1. Select a facility on the map or in the discovery results, then choose Add new stop.
2. Review the traversal occurrence if the route passes the location more than once.
3. Choose direct insertion when the location is within 1 metre of the route, or an out-and-back cycling detour returning to the same occurrence.
4. Set name, checkpoint type and stop duration, calculate and preview. Review riding distance change, target distance, incomplete elevation and routing warnings.
5. Apply only a valid current candidate. Off-route detours require production routing; cancel leaves the active route unchanged.

For relocation instead, choose Modify existing checkpoint. The clicked destination is preselected; choosing discovered places manually supports proximity filtering. Discovery alone does not create stops. A new Rest Stop or Aid Station is eligible for Auto Compute rest adjustment; Split and Finish stop durations are fixed. Applied geometry changes invalidate stale pacing results. See [[POI-Discovery]], [[Auto-Compute]] and [[Deployment]].
