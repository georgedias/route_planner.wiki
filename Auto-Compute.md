## Auto Compute — Requirements Decisions and Supplemental Requirements

### Accepted requirements decisions

| ID | Decision | Accepted configuration |
| - | - | - |
| RD-001 | Balanced optimization objective | Minimize deviations from preferred speed and rest values |
| RD-002 | Rest duration allocation | Proportional to preferred rest durations |
| RD-003 | Default target behavior | Meet target with desired buffer; preserve preferences |
| RD-004 | Intermediate checkpoint constraints | Support arrival deadlines and departure constraints |
| RD-005 | Elevation-aware pacing | Configurable terrain adjustment factors |
| RD-006 | Locked value persistence | Persist with individual saved route |
| RD-007 | Auto Compute Undo | Single-level, session-scoped Undo |
| RD-008 | Infeasible computation handling | Prevent Apply and provide recommendations |
| RD-009 | POI integration | Only explicitly designated planned stops |

All nine requirements decisions have been accepted.

### Supplemental capability — Night pacing constraints

Introduce an optional maximum night moving speed to accommodate rider-defined nighttime pacing limitations during endurance rides extending into nighttime or across multiple calendar days.

The computation engine shall account for applicable nighttime speed constraints when determining segment moving times, checkpoint arrival and departure times, ride completion duration and feasibility.

#### Night pacing constraints — AC-69 through AC-78

| ID | Requirement |
| - | - |
| AC-69 | Support an optional, configurable maximum night moving speed. |
| AC-70 | Support configurable nighttime start and end times, including periods spanning midnight. |
| AC-71 | Determine applicable nighttime periods using the configured departure date, time and applicable time-zone semantics. |
| AC-72 | Apply nighttime speed constraints to portions of route segments traversed during nighttime periods. |
| AC-73 | Support route segments that transition between daytime and nighttime without creating additional user-visible checkpoints. |
| AC-74 | Recalculate checkpoint arrival and departure times to account for nighttime pacing constraints and subsequent schedule changes. |
| AC-75 | Apply the most restrictive applicable maximum speed when combining nighttime, global, segment-specific and terrain-related constraints. |
| AC-76 | Identify infeasible nighttime pacing constraints, including conflicts with locked speeds, minimum speeds and checkpoint deadlines. |
| AC-77 | Present daytime and nighttime moving distances, moving durations and applicable speed constraints in comparative computation results. |
| AC-78 | Persist supported nighttime pacing preferences and preserve existing ride planning behavior when nighttime pacing is disabled. |

### Supplemental capability — Comparative time visualization

Improve comparative ride plan visualizations to clearly distinguish total ride duration from remaining completion time.

#### Comparative visualization — AC-79 through AC-81

| ID | Requirement |
| - | - |
| AC-79 | Clearly distinguish total ride duration, moving time, stopped time and remaining completion time in comparative visualizations. |
| AC-80 | Display daytime moving time, nighttime moving time, stopped time and remaining time using distinguishable visual representations and accessible labels. |
| AC-81 | Ensure that time distribution visualizations accurately represent the target completion duration, remaining time buffer and any target time exceedance without misleading label placement. |

### Proposed design considerations

- Provide user-configurable nighttime start and end times.

- Evaluate automatic sunset and sunrise calculations during architectural assessment.

- Support segments that transition between daytime and nighttime.

- Preserve locked values and identify conflicting constraints.

- Apply the most restrictive applicable maximum moving speed.

- Reevaluate downstream checkpoint schedules when nighttime pacing changes.

- Distinguish actual remaining completion time from the required completion buffer.

- Display total ride duration separately from the remaining time visualization.

- Preserve existing manual ride planning workflows.

- Avoid unnecessary external services or additional infrastructure.

### Additional acceptance objectives

- Maximum night moving speed can be enabled, disabled and configured.

- Nighttime pacing preferences persist correctly.

- Nighttime constraints are correctly applied across midnight and multiple calendar days.

- Segments spanning daytime and nighttime boundaries produce mathematically consistent moving times.

- Nighttime speed limits are respected without modifying locked values.

- Conflicting constraints are identified and prevent invalid computation results from being applied.

- Daytime and nighttime moving distances and durations reconcile with aggregate ride plan results.

- Comparative time distribution visualizations accurately represent moving time, stopped time and remaining time.

- Existing Auto Compute behavior remains operational when nighttime pacing is disabled.

### Revised proposed requirements baseline

- Functional requirements: 81 (AC-01 through AC-81).

- Reliability, security and performance requirements: 12 (REL-01 through REL-12).

- Total Auto Compute requirements: 93.

- Accepted requirements decisions: 9/9.

The supplemental requirements shall be incorporated into the consolidated ERP v1.3.0 requirements baseline following detailed requirements review and architectural assessment.
