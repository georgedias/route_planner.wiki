# Auto Compute

> Describes Auto Compute in ERP v1.3.0. Diagrams illustrate logical responsibilities rather than a literal source-file hierarchy.

## Overview

Auto Compute assists endurance riders in developing feasible ride plans by calculating checkpoint segment moving speeds and planned rest durations within a prescribed completion time. It preserves rider preferences, respects hard constraints and provides comparative results for explicit review before applying changes.

## Functional scope

| Strategy | Adjustable values |
| --- | --- |
| Speed only | Unlocked segment speeds; preserve rest durations |
| Rest only | Unlocked planned rest durations; preserve speeds |
| Balanced speed and rest | Both unlocked speeds and rest durations |
| Assess existing plan | None; evaluate existing plan |

Auto Compute reuses the active route's Ride Start Date and Time, geometry, total and checkpoint segment distances, elevation data where available, target completion duration and current checkpoint schedule. Users configure preferences and constraints rather than reenter existing route information. Only explicitly designated planned stops participate; discovered POIs do not automatically become stops.

## How it works
Auto Compute executes its computationally intensive schedule optimization in a dedicated Web Worker, separate from the browser's main user-interface thread. It evaluates candidate pacing and stop-duration plans against the captured route, time limit, desired finish buffer and configured rider constraints, including nighttime pacing, terrain adjustments and checkpoint time constraints.

This allows the interface to remain responsive and the rider to cancel a calculation. Search limits and a watchdog bound the amount of work; a result may be a verified feasible plan without a proof that it is the global optimum.

Computation does not alter the active route until the rider explicitly applies a verified, current result. No remote optimization service or server-side route storage is required.

### Architecture relationship

<img width="755" height="556" alt="image" src="https://github.com/user-attachments/assets/a6f19d71-2398-48aa-89ed-e4c6cdde262f" />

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

The computation core runs locally in a dedicated Web Worker, independently of presentation and persistence. The coordinator validates snapshots, bounds execution and rejects stale or malformed results.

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

Validation checks finite values, units, ordering, bounds, missing data and conflicting locks. Hard constraints are not silently relaxed. Auto Compute traverses the full actual GPS geometry, including applied detours, not an independent target distance.

## Automatic nighttime pacing

Nighttime exposure is derived from the candidate schedule and route position. Automatic sunset/sunrise is the default. Fixed local nighttime hours (for example 22:00–06:00) or disabling the separate nighttime limit are alternatives.

Elapsed time uses absolute instants. The default start zone is the device zone; select the ride start zone or use route-start lookup when riding elsewhere. Ambiguous DST times require an explicit earlier/later choice; nonexistent local times must be corrected. Pinned IANA clock rules (2026f, 2000–2099) and independent Timezone Boundary Builder 2026f polygons support geography independently of the displayed map. Fixed local intervals follow route position; solar evaluation follows location and elapsed time. Polar daylight/darkness and uncertain boundaries are handled explicitly. Result clock times use the ride start zone.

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

Internal traversal portions cross day/night boundaries without adding checkpoints. Each candidate uses its own schedule; changing speed or rest changes later nighttime exposure. Uncertain intervals cannot be assumed daylight when verifying hard limits.

### Constraint precedence

```mermaid
flowchart LR
    G[Global maximum] --> M[Minimum of applicable caps]
    S[Segment maximum] --> M
    T[Applicable hard terrain cap] --> M
    N[Night maximum when applicable] --> M
    M --> V[Effective maximum speed]
    V --> C{Compatible with minimum and locks?}
    C -->|Yes| P[Evaluate candidate pacing]
    C -->|No| X[Constraint conflict]
```

Example: a 36-mile segment begins at 19:00, with an illustrative night boundary at 20:00. At 14 mph before night and 10 mph afterward, the rider covers 14 miles in one hour and 22 miles in 2 hours 12 minutes. Total moving time is 3 hours 12 minutes and effective segment speed is 11.25 mph. Actual boundaries are derived from the ride schedule, not this illustrative clock time.

## Computation model

For each traversal portion, moving time equals distance divided by its effective moving speed. Sum portion times to obtain segment moving time; sum segment times for total moving time. Total elapsed duration includes moving time, planned rest and any separately modeled waiting time (without double counting). Remaining time equals target duration minus elapsed duration. Required buffer is a separate constraint: elapsed duration must not exceed target duration minus desired buffer.

The balanced objective minimizes normalized deviations from preferred speeds and rest durations subject to hard bounds, locks, time-dependent pacing and checkpoint constraints. Speed deviations are distance-weighted; proportional rest allocation redistributes available time within unlocked bounds. A simple average speed or fixed nighttime distance is not sufficient.

<img width="695" height="802" alt="image" src="https://github.com/user-attachments/assets/7bc950eb-e15f-4c70-b099-6ad2bdc09f32" />

## Mathematical model

<img width="705" height="482" alt="image" src="https://github.com/user-attachments/assets/d6c8abc2-2025-43e3-a92c-b1873c081446" />

## Optimization objective
The optimizer minimizes deviations from the rider's preferences rather than simply producing the fastest possible ride.
<img width="766" height="201" alt="image" src="https://github.com/user-attachments/assets/3be0d926-f8d0-45b8-a9ff-6a4a87ab7e11" />

Speed error is the distance-weighted mean squared deviation from preferred nominal speed, normalized by the greater of 1 km/h or the speed-bound width. Rest error is the mean squared deviation from preferred rest, normalized by the greater of 60 seconds or the rest-bound width. Locked and strategy-frozen values are excluded. The score is the mean of active group errors; equal scores are ranked by absolute deviation and then traversal-order speed/rest vector. When only one group is adjustable, that group receives the full objective weight.

Strategy | Speed deviation weight | Rest deviation weight
-- | -- | --
Speed-only | 100% | 0%
Rest-only | 0% | 100%
Balanced — both groups adjustable | 50% | 50%
Assess-only | Not optimized | Not optimized

A lower objective score represents a candidate closer to the rider's preferred values. However, a candidate must first satisfy all evaluated hard constraints, the target duration and desired buffer before qualifying as a best-verified candidate.


## Proportional rest allocation
The allocator uses a bounded water-filling algorithm, with computational complexity \(O(n\log n)\).

The available rest time is first reduced by fixed rests and mandatory minimum durations. The remaining time is distributed proportionally among adjustable rest checkpoints. A stop receives its minimum plus the smaller of its remaining capacity or its weight multiplied by the shared allocation multiplier. Saturated stops release remaining time to other positive-weight stops. Zero-weight stops receive no extra allocation; insufficient positive-weight capacity is reported, not silently redistributed.

<img width="839" height="290" alt="image" src="https://github.com/user-attachments/assets/342fbd02-a434-4fb6-830f-d17368981f6d" />

## Static Optimization and Minimum-Duration Bounds
Auto Compute generates, evaluates and ranks candidate schedules for time-independent ride conditions.
The implementation distinguishes between minimizing ride duration and minimizing deviations from rider preferences. These are separate mathematical objectives.

The relaxed minimum-duration bound is calculated as:

<img width="769" height="130" alt="image" src="https://github.com/user-attachments/assets/0e669ad1-fcb1-41c7-9def-557deb101432" />

All calculations use canonical kilometers, kilometers per hour and seconds. Locked values replace the corresponding minimum or maximum values.

A minimum-duration certificate is issued only when an independently verified schedule attains the calculated lower bound within the declared 1-millisecond tolerance.

Speed refinement and balanced optimization use bounded, deterministic candidate searches. Except when zero preference deviation is attained, the selected candidate is identified as best verified, not a proven global preference optimum.


### Time-Dependent Optimization and Candidate Refinement
Auto Compute searches for optimized ride schedules that account for changing riding conditions throughout the route, rather than assuming constant conditions from start to finish.

#### Time-dependent optimization approach
The optimizer considers how changing the speed or rest duration at one point affects riding conditions throughout the remaining route.

<img width="796" height="554" alt="image" src="https://github.com/user-attachments/assets/4c7b49a7-96b7-4f57-9937-27db1258c84f" />

For example, a faster candidate may reach a locked-speed segment before sunrise and violate the night cap. A slower candidate may reach it after sunrise and satisfy the constraint.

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

Preview leaves the active route unchanged. Apply requires a current, verified candidate meeting both time objectives; Assess existing plan cannot apply. Route or draft changes invalidate stale results. Apply persists before publishing the new state. Undo is single-level and session-scoped; incompatible edits invalidate it. Use My Routes to update a saved library copy.

## Comparative results and visualization

The comparison displays original and proposed speeds, rests, arrival/departure times, moving, stopped and waiting time, elapsed duration, completion, remaining time and desired buffer. Daylight, nighttime and uncertain distance/time are shown for the result; original day/night totals are not available from the saved schedule. Nominal speed is the setting; effective speed includes modeled terrain and nighttime effects.

```mermaid
flowchart LR
    A[Day moving time] --> B[Night moving time]
    B --> C[Stopped time including modeled waits]
    C --> D[Remaining time to target]
```

This diagram illustrates composition, not a chronological timeline or scaled chart. Comparison bars use a common scale, distinguish elapsed time from remaining time and overruns, and show the time limit. Green indicates objectives met, amber a buffer shortfall within the time limit, and red a missed time limit; labels supplement color.

## Reliability, security and performance

The worker uses bounded candidate and work limits, a watchdog and cancellation through termination. Superseded, timed-out, cancelled or malformed results cannot enable Apply. The core computation is local in both modes; no optimization or discovery API is required. Geographic assets are served with the application.

## Using Auto Compute

1. Open or import a route. Review actual track distance, target distance, ride start date/time and time limit.
2. Select **Auto Compute** and choose a strategy. Set the **Desired finish buffer**: 30 minutes means finishing at least 30 minutes before the limit.
3. Configure rider pacing. New configurations default to 10/12/15 mph (minimum/preferred/maximum), 15/30/60 minutes rest, and a 12.5 mph night maximum. The selected distance unit determines displayed speeds. Previously applied route-specific settings are restored.
4. Review nighttime definition and start zone. Optionally enable terrain-aware pacing and review coverage.
5. Select each checkpoint in turn. Configure only needed constraints: incoming segment speed lock, eligible stop rest lock, latest arrival, earliest departure or latest departure. Set dates, local times and zones. Finish uses overall time objectives instead of intermediate time windows.
6. Select **Validate configuration** and review warnings. Correct conflicts such as minimum greater than preferred or a locked value outside hard bounds.
7. Select **Calculate**. Review the result, timing changes and checkpoint comparison. Cancellation does not change the route.
8. Select **Apply** only for a verified plan meeting both time objectives. Confirm individual segment speeds if prompted. **Undo Auto Compute** above Checkpoint details restores the previous plan once during the session.

### Rider pacing and elevation

Moving speed bounds apply to every riding segment. Rest bounds apply individually to each eligible Rest Stop or Aid Station; Split and Finish stop durations remain fixed. Extra waiting is separate from configured rest and allowed only at eligible stops under modeled constraints.

Elevation-aware pacing classifies local grades using uphill and downhill thresholds, not the average grade of the entire route. A factor of 0.8 reduces preferred speed by 20%, 1.0 leaves it unchanged, and 1.2 increases it by 20%. The terrain mix is weighted by leg distance. Hard speed limits still apply.

Minimum elevation coverage is the fraction of each riding leg with usable elevation data (0.9 means 90%). ERP does not interpolate across missing spans; gain and loss cover known sections only. With sufficient coverage, unknown portions use neutral factor 1.0, not an assumption of flat terrain. No usable data or insufficient coverage blocks terrain-aware validation; hard terrain-specific speed limits require complete coverage.

### Understanding the result

| Result or evidence | Meaning |
| --- | --- |
| Verified feasible plan | A candidate meets modeled constraints, time limit and desired buffer; not a guarantee of real-world performance. |
| Lower bound | A time no modeled schedule can beat; it may be optimistic because some constraints are relaxed. |
| Verified upper bound | A valid schedule ERP found, not necessarily the fastest possible. |
| Exact minimum established | A verified schedule meets a valid lower bound within the declared numerical tolerance. |
| Feasibility not established | No candidate meeting both objectives was verified; impossibility has not been proven. |
| Proven infeasibility | A modeled contradiction or valid bound rules out the objective. |
| Timed out, cancelled or stale | No applicable result; review or recalculate. |

A plan can finish within the ride time limit yet miss the desired buffer. Use contextual **?** Help for each configuration section.

## Related documentation

- [[POI-Discovery]]
- [[Architecture]]
- [[ERP-Workflows]]
- [[Route-Modification]]
- [[Routes-Storage-Architecture]]
- [[ERP-Evolutionary-Progress]]
