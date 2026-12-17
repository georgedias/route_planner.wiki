## Application Data Flow

### Application Start Behavior

```mermaid
flowchart TD
 A[Start application] --> B[Resolve provider identity]
 B -->|Connected| C[Account workspace]
 B -->|Disconnected| D[Guest workspace]
 B -->|Lookup failure| E[Guest with warning]
 C --> F[Restore active route if available]
 D --> F
 E --> F
 F --> G[Install autosave and mount UI]
```

Connect and disconnect flush the current workspace before reload. Copy Guest Routes explicitly copies guest entries into the connected library without deleting originals.

### Local Route Planning

The normal Local Mode data flow is:

```mermaid
sequenceDiagram
    actor User
    participant UI as Vue Interface
    participant Store as Pinia Route Store
    participant Calc as Route Calculations
    participant Repo as Local Repository
    participant DB as Browser Storage

    User->>UI: Edit route or checkpoint
    UI->>Store: Update route state
    Store->>Calc: Recalculate schedule
    Calc-->>Store: Updated distances and times
    Store-->>UI: Updated reactive state
    Store->>Repo: Schedule active route autosave
    Repo->>DB: Save route data
    DB-->>Repo: Storage result
```
---
### Route Import

```mermaid
flowchart TD
    A[User selects GPX or TCX file]
    B[Route file service]
    C[Parse route data]
    D[Build route model]
    E[Update route store]
    F[Calculate route and checkpoint schedule]
    G[Display route on map]
    H[Persist route locally]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    E --> G
    E --> H
```
---
### Schedule Recalculation

The schedule is recalculated when relevant planning inputs change.

Examples include:

- Changing a segment speed.
- Moving a checkpoint.
- Changing a checkpoint distance.
- Modifying a stop duration.
- Changing the ride start time.

The updated calculations are reflected in the route planner and checkpoint information.

---

### Checkpoint Creation Workflow

Open the editor from a sidebar action, route click or discovered rest stop. Enter name, distance, segment speed and stop duration. Map-created checkpoints can change type except to Finish. Validate distance and proximity; on conflict choose Cancel, Edit Location or Replace Existing Checkpoint. Finish is protected and replacement is blocked for multiple conflicts. Confirm to update the schedule and autosave. See [[Home]] and the [frontend README](https://github.com/georgedias/route_planner/blob/v1.2.0/apps/web/README.md).

### Route modification transaction

```mermaid
flowchart TD
 A[Select existing checkpoint and destination] --> B[Select traversal anchors]
 B --> C[Calculate and reconcile candidate]
 C --> D[Preview without changing active route]
 D --> E{Valid production geometry and current draft?}
 E -->|Yes| F[Persist candidate and activate]
 E -->|No| G[Edit or cancel]
 F --> H[Session Undo available]
 H --> I[Persist and restore original route]
```

Out-and-back uses one traversal occurrence; localized reroute uses departure and rejoin occurrences. Changes to the draft invalidate previous calculations. Test geometry is preview-only. See [[Route-Modification]] for engineering constraints and in-app Help for user instructions.

### Optional analytics lifecycle

After mounting, the production initializer may insert one asynchronous beacon. Blocking or failing analytics does not prevent planning. See [[Web-Analytics-and-Privacy]].
