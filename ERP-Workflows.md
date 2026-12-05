## Application Data Flow

### Application Start Behavior
<img width="684" height="793" alt="image" src="https://github.com/user-attachments/assets/1869fced-4947-453e-b9d5-eef1b3fde253" />
---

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
    Store->>Repo: Persist route changes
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

<img width="800" height="748" alt="image" src="https://github.com/user-attachments/assets/a842748e-9af5-4cf2-99d7-66b76c119849" />

---