# Routes Storage Architecture

ERP uses browser persistence in both Local and Hosted modes. The account ID identifies a storage namespace, not a server-side route owner.

```mermaid
flowchart TD
 I[Resolved identity] --> R[Scoped LocalRouteRepository]
 R --> G[Guest namespace]
 R --> A[Connected account namespace]
 G --> GA[Active route and My Routes]
 A --> AA[Active route and My Routes]
 GA --> S[(IndexedDB / localStorage fallback)]
 AA --> S
 GA -. Explicit copy .-> AA
```

## Guest and connected workspaces

The profile menu shows Guest or the authenticated Ride with GPS display name. Connect using your own provider login; developer credentials are shared server-side. Existing guest routes retain their original storage keys. Each connected account has a separate active route and My Routes library keyed by its authenticated numeric account ID. Connect/disconnect saves the current workspace and reloads the page to select the appropriate workspace. Copy guest routes explicitly from the profile menu; the guest active route and saved library are copied as new saved entries, and repeated copying may create duplicates. Disconnect does not delete local routes.

At startup ERP attempts to resolve account identity before restoring the workspace. If identity lookup fails, it loads Guest and displays a warning; reload to retry. Open tabs retain their original workspace until reload. Settings remain browser-wide. Storage is scoped to origin and browser profile, is not encrypted by ERP, and is not a security boundary. Use separate browser profiles on shared computers; export important routes before clearing site data. No cross-device synchronization or server route storage is implemented. The profile menu includes a privacy notice explaining cookies, browser storage and upstream map/discovery requests.

## Persistence lifecycle

`main.ts` restores before mounting. `activeRoutePersistence.ts` validates restored routes, coalesces changes and flushes on page hide or hidden visibility. `localRouteRepository.ts` uses IndexedDB, localStorage fallback and a pending active-route journal. The existing guest namespace is retained. My Routes entries are saved separately from the active route.

## Future server storage

`hostedRouteRepository.ts` is a placeholder. Database infrastructure and schema do not provide working route CRUD, server-enforced ownership or cross-device sync. These remain future enhancements; do not assume a cloud backup exists. Export GPX for portability.

The RWGPS library snapshot cache is transient server memory, not server-side saved route persistence or cross-device synchronization.

## Durable route modification transactions

Calculation and preview do not mutate the active route. Apply requires valid production geometry and a current snapshot/draft. The transaction persists the reconciled route before activating it; persistence failure must not silently replace the active route. Undo restores the original snapshot through the same persistence coordination and rejects stale or subsequently edited state. Undo is single-level and session-scoped, not a durable history across reloads. Applied route state survives reload through the active-route repository. No cross-tab transaction isolation or server synchronization is provided. See [[Route-Modification]].


## Auto Compute persistence

Versioned route-specific planning configuration and applied pacing results are saved with the active route through the same browser repository. Calculate and preview are read-only. Apply validates the current route snapshot and verified result, persists before activation and updates the route in individual segment speed mode when required. Undo restores the preceding plan once during the session, provided intervening edits have not invalidated it. Reload preserves the applied route but not its Undo history.

My Routes entries are separate from the active route; explicitly update the saved library copy. GPX preserves supported checkpoint speeds, rest durations and route settings, not all Auto Compute constraints or the verified applied schedule. Discovery results are informational until explicitly applied through checkpoint/route transactions. See [[Auto-Compute]] and [[POI-Discovery]].
