# Auto Compute

> **Status:** Requirements and conceptual architecture — planned for ERP v1.3.0. Not implemented or verified in production. Component names and algorithms below are proposed logical designs, not established source-code structures.

## Overview

Auto Compute assists endurance riders in developing feasible ride plans by calculating checkpoint segment moving speeds and planned rest durations within a prescribed completion time. It preserves rider preferences, respects hard constraints and provides comparative results for explicit review before applying changes.

- Primary: [Issue #6 — Auto Compute](https://github.com/georgedias/route_planner/issues/6)
- [Accepted decisions and supplemental requirements](https://github.com/georgedias/route_planner/issues/6#issuecomment-7847985768)
- Related: [Issue #10 — Enhanced POI Discovery](https://github.com/georgedias/route_planner/issues/10), [Issue #4 — Route Modification](https://github.com/georgedias/route_planner/issues/4)

## Functional scope

| Strategy | Adjustable values |
| --- | --- |
| Segment speed computation | Unlocked segment speeds; preserve rest durations |
| Rest duration computation | Unlocked planned rest durations; preserve speeds |
| Balanced optimization | Both unlocked speeds and rest durations |
| Feasibility assessment | None; evaluate existing plan |

Auto Compute reuses the active route's Ride Start Date and Time, geometry, total and checkpoint segment distances, elevation data where available, target completion duration and current checkpoint schedule. Users configure preferences and constraints rather than reenter existing route information. Only explicitly designated planned stops participate; discovered POIs do not automatically become stops.

## Accepted design decisions

| ID | Decision |
| --- | --- |
| RD-001 | Minimize deviations from preferred speed and rest values |
| RD-002 | Allocate rest adjustments proportionally to preferred rest durations, subject to bounds and locks |
| RD-003 | Meet target with desired buffer while preserving preferences |
| RD-004 | Support intermediate arrival deadlines and departure constraints |
| RD-005 | Configurable elevation-aware terrain adjustments |
| RD-006 | Persist locked values with individual saved routes |
| RD-007 | Single-level, session-scoped Undo |
| RD-008 | Prevent Apply for infeasible results; provide recommendations |
| RD-009 | Include only explicitly designated planned stops |

## Conceptual system architecture

```mermaid
flowchart TD
    UI[Auto Compute dialog] --> C[Computation coordinator]
    R[Active route and checkpoint state] --> S[Immutable input snapshot]
    UI --> S
    S --> C
    C --> V[Input and constraint validation]
    V --> O[Optimization engine]
    O --> E[Schedule evaluator]
    E --> N[Day and night boundary calculation]
    E --> T[Terrain and pacing constraints]
    N --> E
    T --> E
    E --> O
    O --> F[Feasibility and result validation]
    F --> P[Comparative preview]
    P --> A[Apply transaction]
    A --> D[Route persistence and active state]
    D --> U[Session Undo]
    U --> D
    POI[Explicitly designated POI stops] --> R
```

The computation core should be deterministic, independently testable and separated from presentation and persistence. Prefer local computation without unnecessary external services; exact integration points, dependencies and execution placement require source assessment.

## Inputs and constraints

| Input | Source or purpose |
| --- | --- |
| Ride start date/time and zone | Existing route schedule; resolve ambiguity explicitly |
| Geometry and distances | Existing route and occurrence-aware checkpoint order |
| Target completion duration | Existing ride objective |
| Desired completion buffer | User preference treated as a feasibility constraint |
| Preferred/minimum/maximum speed | Rider and segment pacing settings |
| Maximum night moving speed | Optional hard cap during nighttime traversal |
| Rest preferences and bounds | Planned checkpoint stops |
| Locked speeds and rests | Immutable during computation |
| Arrival/departure constraints | Intermediate checkpoint scheduling requirements |
| Terrain factors | Configurable adjustments using available elevation data |

Validate units, finite values, ordering, bounds, missing data and conflicting locks. Do not silently relax hard constraints. A missing elevation profile must not be represented as measured flat terrain; define explicit fallback behavior during design.

## Automatic nighttime pacing

Nighttime exposure is a derived scheduling result, not a manually entered percentage. The intended default is automatic sunrise/sunset calculation using scheduled date/time and route coordinates; fixed nighttime hours may be an optional override. The exact solar convention and time-zone resolution remain open architecture decisions. The automatic-default clarification is accepted in discussion but not yet present in the published issue comment.

The evaluator must account for changes in location, midnight, multiple days, time-zone transitions and daylight saving time. Use unambiguous instants for elapsed time and local civil time for display and applicable local constraints. Missing or ambiguous inputs must produce explicit diagnostics. Polar day/night and unavailable solar events require defined handling rather than fabricated boundaries.

```mermaid
flowchart TD
    A[Existing ride start and route geometry] --> B[Candidate speeds and rest durations]
    B --> C[Traverse next route portion]
    C --> D[Determine local day or night boundary]
    D --> E[Evaluate effective speed bounds]
    E --> F[Advance time and distance to next event]
    F --> G{Checkpoint reached?}
    G -->|Yes| H[Evaluate arrival and departure constraints and rest]
    G -->|No| I{Route complete?}
    H --> I
    I -->|No| C
    I -->|Yes| J[Return schedule and constraint residuals]
    J --> K{Candidate accepted?}
    K -->|No, budget remains| B
    K -->|Yes| L[Validated candidate]
    K -->|No, budget exhausted| M[Report unresolved or infeasible result]
```

Internal traversal portions can cross day/night boundaries without adding user-visible checkpoints. Each candidate must be evaluated using its own schedule; changing speed or rest changes subsequent exposure. Use bounded computation and distinguish proven infeasibility from failure to find a feasible candidate.

### Constraint precedence

```mermaid
flowchart LR
    G[Global maximum] --> M[Minimum of applicable caps]
    S[Segment maximum] --> M
    T[Terrain-adjusted maximum] --> M
    N[Night maximum when applicable] --> M
    M --> V[Effective maximum speed]
    V --> C{Compatible with minimum and locks?}
    C -->|Yes| P[Evaluate candidate pacing]
    C -->|No| X[Constraint conflict]
```

Example: a 36-mile segment begins at 19:00, with an illustrative night boundary at 20:00. At 14 mph before night and 10 mph afterward, the rider covers 14 miles in one hour and 22 miles in 2 hours 12 minutes. Total moving time is 3 hours 12 minutes and effective segment speed is 11.25 mph. Actual boundaries are derived from the ride schedule, not this illustrative clock time.

## Computation model

For each traversal portion, moving time equals distance divided by its effective moving speed. Sum portion times to obtain segment moving time; sum segment times for total moving time. Total elapsed duration includes moving time, planned rest and any separately modeled waiting time (without double counting). Remaining time equals target duration minus elapsed duration. Required buffer is a separate constraint: elapsed duration must not exceed target duration minus desired buffer.

The proposed balanced objective minimizes normalized deviations from preferred speeds and rest durations subject to hard bounds, locked values, time-dependent pacing and checkpoint constraints. Distance weighting, objective weights, zero-preference rest allocation, rounding tolerances and solver selection require architecture review. Proportional rest allocation must redistribute only within available unlocked bounds. Do not assume a simple average speed or a fixed nighttime distance is sufficient.

<img width="695" height="802" alt="image" src="https://github.com/user-attachments/assets/7bc950eb-e15f-4c70-b099-6ad2bdc09f32" />

## Mathematical model

<img width="705" height="482" alt="image" src="https://github.com/user-attachments/assets/d6c8abc2-2025-43e3-a92c-b1873c081446" />

## Optimization objective
The optimizer minimizes deviations from the rider's preferences rather than simply producing the fastest possible ride.
<img width="766" height="201" alt="image" src="https://github.com/user-attachments/assets/3be0d926-f8d0-45b8-a9ff-6a4a87ab7e11" />

When only one group is adjustable, that group receives the full objective weight.

Strategy | Speed deviation weight | Rest deviation weight
-- | -- | --
Speed-only | 100% | 0%
Rest-only | 0% | 100%
Balanced — both groups adjustable | 50% | 50%
Assess-only | Not optimized | Not optimized

A lower objective score represents a candidate closer to the rider's preferred values. However, a candidate must first satisfy all evaluated hard constraints, the target duration and desired buffer before qualifying as a best-verified candidate.


## Proportional rest allocation
The allocator uses a bounded water-filling algorithm, with computational complexity \(O(n\log n)\).

The available rest time is first reduced by fixed rests and mandatory minimum durations. The remaining time is distributed proportionally among adjustable rest checkpoints.

<img width="839" height="290" alt="image" src="https://github.com/user-attachments/assets/342fbd02-a434-4fb6-830f-d17368981f6d" />

## Static Optimization and Minimum-Duration Bounds
The Auto Compute automatically generate, evaluate, and rank candidate schedules for time-independent ride conditions.
The implementation distinguishes between minimizing ride duration and minimizing deviations from rider preferences. These are separate mathematical objectives.

The relaxed minimum-duration bound is calculated as:

<img width="769" height="130" alt="image" src="https://github.com/user-attachments/assets/0e669ad1-fcb1-41c7-9def-557deb101432" />

All calculations use canonical kilometers, kilometers per hour and seconds. Locked values replace the corresponding minimum or maximum values.

A minimum-duration certificate is issued only when an independently verified schedule attains the calculated lower bound within the declared 1-millisecond tolerance.

Speed refinement and balanced optimization use bounded, deterministic candidate searches. Except when zero preference deviation is attained, the selected candidate is identified as best verified, not a proven global preference optimum.


### Time-Dependent Optimization and Candidate Refinement
The Auto Compute searches for optimized ride schedules that account for changing riding conditions throughout the route, rather than assuming constant conditions from start to finish.

#### Time-dependent optimization approach
The optimizer considers how changing the speed or rest duration at one point affects riding conditions throughout the remaining route.

<img width="796" height="554" alt="image" src="https://github.com/user-attachments/assets/4c7b49a7-96b7-4f57-9937-27db1258c84f" />

This behavior has been demonstrated through automated testing. A faster candidate reaches a subsequent locked-speed segment before sunrise and violates the nighttime speed constraint. A slower candidate reaches that segment after sunrise and successfully completes the ride.

The optimization engine consequently does not assume that increasing speed or decreasing rest always produces a feasible result.

#### Constraint-aware rest redistribution
When a checkpoint arrival or departure constraint is violated, Auto Compute can now generate candidates that redistribute rest between eligible checkpoints.

For example:

Checkpoint | Preferred rest | Redistributed rest
-- | -- | --
Earlier checkpoint | 10 min | 5 min
Later checkpoint | 20 min | 25 min
Total rest | 30 min | 30 min

The redistribution preserves total rest, respects configured bounds and locked values, and records why the adjustment was introduced. Every resulting candidate is independently evaluated.

### Optimization workflow
<img width="983" height="814" alt="image" src="https://github.com/user-attachments/assets/e82daeea-9097-4957-a900-fdc6850d2ff9" />

## User interaction and transaction lifecycle

```mermaid
sequenceDiagram
    actor Rider
    participant UI as Auto Compute UI
    participant Engine as Computation engine
    participant State as Route state and persistence
    Rider->>UI: Open Auto Compute
    UI->>State: Capture current route snapshot
    State-->>UI: Route and revision
    Rider->>UI: Configure strategy and constraints
    UI->>Engine: Evaluate snapshot and settings
    Engine-->>UI: Candidate or diagnostics
    UI-->>Rider: Original versus proposed results
    alt Feasible and explicitly approved
        Rider->>UI: Apply
        UI->>State: Validate revision and persist atomically
        State-->>UI: Commit success or failure
        opt Successful apply and valid undo snapshot
            Rider->>UI: Undo
            UI->>State: Validate and restore original plan
        end
    else Infeasible or cancelled
        UI-->>Rider: No active route changes
    end
```

Preview must not mutate the active route. Apply is enabled only for a valid, feasible and current candidate. Changes to route geometry, checkpoint settings, start date/time, constraints or relevant preferences invalidate stale results. Persistence failure must leave the original plan intact. Undo is single-level and session-scoped; subsequent incompatible edits invalidate it. Preserve existing manual planning and route modification workflows.

## Comparative results and visualization

Present original and proposed checkpoint speeds, rests, arrival/departure times, moving time, stopped time, total elapsed duration, completion time, remaining time and required buffer. Show day/night distances and moving durations when applicable. Identify changed and locked values, warnings and infeasibility reasons.

```mermaid
flowchart LR
    A[Day moving time] --> B[Night moving time]
    B --> C[Stopped time including modeled waits]
    C --> D[Remaining time to target]
```

This is a conceptual composition, not a chronological timeline or scaled chart. The actual comparative bars must use a common scale, distinguish day moving, night moving, stopped and remaining time, and show overruns explicitly. Total ride duration must be displayed separately from the green remaining-time segment. Use accessible labels in addition to color. Day/night distances and moving times must reconcile with route totals.

## Reliability, security and performance

Keep computations bounded and cancellable where practical. Validate all inputs and candidate outputs, prevent stale Apply, avoid silent fallback or partial state updates, and preserve route-specific preferences. Avoid transmitting route data to unnecessary external services. Assess responsiveness on long routes and multi-day schedules; define performance thresholds after inspecting representative workloads. Preserve existing local and hosted behavior and unit preferences.

## Verification strategy

| Area | Acceptance focus |
| --- | --- |
| Computation | All four strategies, bounds, locks, buffer, deadlines and proportional rest allocation |
| Night pacing | Start-time changes, day/night transitions, midnight, multi-day rides, DST and zone changes, missing data |
| Terrain | Configured factors, incomplete elevation, constraint conflicts |
| Feasibility | Proven infeasibility versus solver failure; no invalid Apply |
| Visualization | Reconciled totals, accurate buffer and overrun labels, accessibility |
| Transactions | Preview isolation, stale results, atomic Apply, persistence failure, Undo |
| Integration | Explicit POI stops, route modification, existing manual planning, local/hosted regression |

## Requirements traceability

| Group | Count |
| --- | ---: |
| AC-01–AC-68: original functional requirements | 68 |
| AC-69–AC-78: night pacing | 10 |
| AC-79–AC-81: comparative visualization | 3 |
| REL-01–REL-12: reliability, security and performance | 12 |
| Total Auto Compute requirements | 93 |

Issue #6 remains the requirements authority. Issue #10 contributes 23 separate requirements to the proposed v1.3.0 scope (116 combined). The detailed requirement-to-test matrix will be established during baselining.

## Proposed implementation sequence

1. Inspect existing route state, checkpoint computations, time handling, persistence and UI architecture; finalize requirements and interfaces.
2. Implement and test schedule evaluation, constraint validation and optimization, including night pacing and terrain adjustments.
3. Implement Auto Compute configuration, comparative preview, Apply and Undo.
4. Integrate explicitly designated POI stops with Issue #10 without implicit route changes.
5. Complete regression, performance, documentation and release acceptance.

## Open architectural decisions

Solar boundary convention and polar conditions; time-zone lookup and existing date/time semantics; solver and convergence limits; terrain adjustment model; handling of zero preferred rest durations; storage schema migration; numerical precision; performance targets and exact component integration. These are not yet implementation commitments.

## Related documentation

- [[Architecture]]
- [[ERP-Workflows]]
- [[Route-Modification]]
- [[Routes-Storage-Architecture]]
- [[ERP-Evolutionary-Progress]]
