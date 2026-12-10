# Endurance Route Planner – User Guide

**v1.1.0 — Consolidated Performance and Functional Enhancements (December 10, 2026).** Stable production release; Phase V-D documentation closeout underway.

[Open ERP](https://endurance-route-planner.onrender.com/) · [Release v1.1.0](https://github.com/georgedias/route_planner/releases/tag/v1.1.0) · [[Deployment]] · [[Phase-V-Maintenance]]

## 1. Introduction

The **Endurance Route Planner** is a planning tool for long-distance endurance cycling. It helps cyclists plan routes, divide them into manageable segments, schedule checkpoints and rest stops, estimate arrival and departure times, and produce printable checkpoint cue sheets.

It is intended for activities such as:

- Randonneuring and brevet events
- Long-distance road cycling
- Gravel and ultra-distance cycling
- Endurance rides and personal cycling challenges

The application combines route distances, planned average speeds, checkpoint locations, and rest durations to help riders develop and evaluate a realistic ride schedule.

### What the application is designed to do

- Organize a route into segments and checkpoints.
- Plan using an overall average speed or individual segment speeds.
- Add and manage checkpoints, including aid stations and rest stops.
- Calculate estimated checkpoint arrival and departure times.
- Calculate accumulated distance and projected finish time.
- Recalculate the schedule automatically when relevant route, speed, or stop-duration values change.
- Import GPX and TCX route files and export GPX.
- Generate printable checkpoint cue sheets.

### What the application is not

The Endurance Route Planner is a planning tool, not a navigation or live-tracking application.

It does **not**:

- Provide turn-by-turn navigation or live riding directions.
- Track the rider's live GPS position, speed, or progress.
- Automatically generate road routes or calculate new roads between points.
- Guarantee that estimated checkpoint or finish times will be achieved.

The planner works with route geometry that has been created or imported. Changing a target distance does not automatically generate or reroute the track.

All schedule calculations are estimates based on the route distances, planned speeds, start time, and stop durations entered by the user. Actual riding times can vary due to terrain, weather, traffic, mechanical problems, and rider condition.

**Important:** Use a dedicated navigation device or navigation application while riding. Always verify your route and event requirements before departure.

---

## 2. Getting Started

### Opening the application

Open the Endurance Route Planner in your browser.

The main Route Planner screen provides access to the route map, route information, checkpoint details, and planning controls.

The main navigation provides access to:

- **Route Planner** – Create and edit your route plan.
- **My Routes** – Intended for managing saved routes; availability depends on implementation.
- **Ride with GPS** – Connect and import routes from your authorized account.
- **Settings** – Configure application preferences.
- **Help** – Open this user guide.

### Basic planning workflow

A typical planning session follows these steps:

1. Create or import a route.
2. Review the route geometry and total distance.
3. Configure the target distance and distance units.
4. Set the ride start time.
5. Choose an overall average speed or configure individual segment speeds.
6. Add checkpoints and aid stations.
7. Enter planned rest or stop durations.
8. Review the calculated arrival and departure times.
9. Adjust speeds and stop durations to evaluate different pacing strategies.
10. Print a checkpoint cue sheet for use during the ride.

---

## 3. Route Planning and Map

The map provides a visual representation of the route and its checkpoints.

The planner uses the route geometry available in the application. This geometry can come from an imported GPX or TCX file or from a route created using the application's available route-planning functionality.

### Route distance

The application supports distance display in:

- Kilometres (km)
- Miles (mi)

The preferred default distance unit can be configured in Settings.

Changing the display unit changes how distances are presented. It does not change the underlying physical route or its actual length.

### Target distance

The target distance is used as a planning reference.

It does not automatically create additional route geometry or modify the existing track. If the target distance differs from the imported or created route distance, the route geometry remains the basis for route and segment calculations.

### Map interaction

Use the map to inspect the route and its checkpoints. Where supported, route and checkpoint changes are reflected in the planner's calculations.

The map is intended for route visualization and planning rather than live navigation.

---

## 4. Checkpoints

Checkpoints divide the route into sections and provide reference points for scheduling.

They can be used to represent important locations along the route, including:

- Start
- Intermediate checkpoints
- Aid stations
- Finish

### Checkpoint information

Depending on checkpoint type and the available data, checkpoint information can include:

- Checkpoint name
- Checkpoint type
- Accumulated distance
- Distance travelled
- Segment speed
- Estimated arrival time
- Estimated departure time
- Stop duration

### Checkpoint types

**Start**

The starting point of the ride. The ride start time provides the reference for subsequent schedule calculations.

**Intermediate checkpoint**

A point along the route used to divide the route into segments and review progress and estimated timing.

**Aid Station**

A planned stop for supplies, food, water, or other support. A stop duration can be included in the schedule.

**Finish**

The endpoint of the planned route. The planner calculates an estimated arrival time. A finish checkpoint does not require a planned departure time.

### Editing checkpoints

When checkpoint information changes, the planner recalculates the affected schedule.

For example:

- Changing a checkpoint's distance can affect subsequent segment distances and estimated times.
- Changing a segment speed affects the estimated travel time for that segment.
- Changing a stop duration affects subsequent checkpoint arrival times and the projected finish time.
- Moving a split changes the distance allocation between adjacent segments.

Review the resulting schedule after making changes.

---

## 5. Speed and Timing

The planner uses average speeds and planned stop durations to estimate the ride schedule.

### Overall Average Speed

The Overall Average Speed option allows the user to plan using one average speed for the route.

This is useful when a single average speed is sufficient for an initial estimate.

The overall speed is a planning input, not a prediction of the rider's instantaneous speed.

### Individual Segment Speeds

The planner also supports entering an average speed for individual route segments.

This allows different speeds to be used for different parts of the route. For example, a rider may plan for slower progress over difficult terrain and faster progress over easier sections.

When individual segment speeds are used, the overall average speed can be calculated from the planned travel and stop schedule.

### Rest and stop durations

Planned stops can be included in the schedule.

Stop durations affect subsequent estimated arrival times and the projected finish time.

Consider including time for:

- Food and hydration
- Rest breaks
- Aid station visits
- Equipment checks
- Other planned stops

### Estimated times

The planner calculates estimated checkpoint arrival and departure times using the information entered.

These estimates are planning references. They should not be treated as guaranteed event times.

Actual results will depend on conditions during the ride.

---

## 6. GPX and TCX Files

Both modes support GPX and TCX import and GPX export.

These formats allow route information to be transferred between compatible cycling applications and devices.

### Importing a route

1. Obtain a GPX or TCX file containing the route.
2. Use the application's route import functionality.
3. Select the file.
4. Review the imported route on the map.
5. Check the route distance and waypoint information.
6. Review the checkpoints and schedule before using the plan.

Imported waypoint names should be retained where available.

### Exporting a route

Use the application's export functionality to produce a GPX file.

The exported file can then be used with compatible applications and devices.

### Important notes

- Review imported routes before relying on them.
- Confirm that the route geometry and distance are correct.
- Check that important waypoints and checkpoint names have been retained.
- Exported route files should be tested in the intended receiving application or device.

---

## 7. Printing a Checkpoint Cue Sheet

The Print functionality produces a checkpoint reference sheet that can be used during ride preparation or while riding.

### Selecting checkpoints

The Print panel includes checkpoint selection controls.

- All checkpoints are selected by default.
- Individual checkpoints can be included or excluded.
- Use **Select All** to select all available checkpoints.

Only selected checkpoints are included in the printed output.

### Sheet name

The sheet name is optional.

- The option is unchecked by default.
- When enabled, the route name is used as the initial value.
- The name can be customized.
- The maximum length is 80 characters.

### Checkpoint name

The **Include checkpoint name** option controls whether checkpoint names appear in the printed output.

It is unchecked by default. Enable it when checkpoint names are useful for identifying locations on the cue sheet.

### Information to print

The Print panel allows the user to choose which checkpoint information is included.

Available information can include:

- Accumulated distance
- Estimated arrival
- Estimated departure
- Weekday
- Checkpoint type
- Segment speed
- Distance travelled
- Stop time

The printed field labels use abbreviated wording where appropriate to keep the cue sheet compact.

### Finish checkpoint

The Finish checkpoint displays its estimated arrival time. An estimated departure time is not included for the Finish.

### Before printing

1. Select the checkpoints to include.
2. Choose whether to include checkpoint names.
3. Choose the information fields to print.
4. Optionally enable and customize the sheet name.
5. Review the print preview.
6. Print or save the resulting document as a PDF using the browser's print dialog.

---

## 8. Application Settings

The Settings page allows users to configure application defaults.

### Distance units

Choose the preferred distance display:

- Kilometres
- Miles

The default distance unit is Miles.

### Default speed

Set the default average speed used when planning.

The default speed is **20 km/h**, equivalent to approximately **12.43 mph**.

The application uses km/h internally for speed calculations. Displaying speed in another unit does not change the underlying physical speed.

### Speed planning mode

Choose the preferred speed-planning approach:

- **Overall Average Speed** – Use one average speed for the route.
- **Individual Segment Speeds** – Set average speeds for individual route segments.

### Clock format

Choose the preferred time display:

- 12-hour clock
- 24-hour clock

### Resetting settings

Use the available reset option to restore the application settings to their defaults.

Changing settings affects application preferences and display behaviour; it does not alter the actual route geometry.

---

## 9. Local Mode and Hosted Mode

Core planning works without an API or database. Hosted mode enables the API-backed integrations; the public Render service serves both frontend and API. Both modes use browser storage for routes. See [[App-Modes]].

### Account profile and My Routes

The profile menu displays Guest or the connected Ride with GPS name and initials. Connect using your own provider account, then browse or import authorized routes. My Routes saves routes in the current workspace. Disconnect restores Guest; reconnect restores the account workspace. Copy Guest Routes opens an ERP-themed confirmation dialog and copies the guest active route and saved library as new saved entries, leaving originals intact. Cancel makes no copies. Repeated copying may create duplicates.

Browser data is scoped to origin and browser profile, not synchronized across devices. Settings are browser-wide. Use separate browser profiles on shared computers and export important routes as GPX backups. See [[Routes-Storage-Architecture]] and [[Ride-with-GPS]].

### Rest stop discovery

With the API running, search mapped places near the route using supported categories and radius. Results are estimates from OpenStreetMap/Overpass, not verified opening hours or road detours. Route coordinates are sent to the discovery service.

## 10. Future development

Server-side route storage, cross-device synchronization, configurable map providers are proposed Phase V work. See [[Phase-V-Maintenance]].

## 11. Planning Recommendations

For a more useful and realistic ride plan:

1. Start with an accurate route file.
2. Verify the route distance and important waypoints.
3. Use realistic average speeds rather than relying on maximum riding speed.
4. Account for terrain and expected riding conditions when setting segment speeds.
5. Include realistic rest and aid station durations.
6. Review the estimated finish time after changing speeds or stops.
7. Export and retain a copy of important route data.
8. Print a cue sheet for reference.
9. Use a dedicated navigation device or application while riding.
10. Reassess the plan if route conditions or event requirements change.

---

## 12. Troubleshooting

### The map disappears after opening Settings or Help

The Route Planner is designed to remain mounted while navigating to other application pages. If the map does not display correctly when returning, try returning to Route Planner and allowing the map to resize.

If the issue persists, reload the application.

### Imported route information looks incorrect

Check the original GPX or TCX file and verify that it contains the expected route geometry and waypoint information.

Try importing the file again and review the result before making further changes.

### Estimated times are unexpected

Check the following:

- Ride start time.
- Route and segment distances.
- Overall average speed or individual segment speeds.
- Stop durations.
- Checkpoint positions and accumulated distances.

Remember that estimated times are calculated from the entered planning values.

### A route is not available after reopening the application

In both modes, confirm the same browser profile, origin and account workspace. If identity lookup fails, ERP loads Guest with a warning; reload to retry. Clearing site data may remove routes.

Hosted database-backed route persistence is not currently available.

---

## 13. Important Disclaimer

The Endurance Route Planner is intended to assist with route preparation, pacing, checkpoint scheduling, and cue sheet creation.

It is not a substitute for navigation equipment, official event information, route verification, or the rider's own judgement.

Always verify route details, checkpoint locations, event cut-off times, road conditions, and safety requirements before starting a ride.

## v1.1.0 enhancements

- ERP-ENH-007: Select the application branding to open About; the footer displays the version. About provides build date, revision, operating mode and project links; close with the close button or Escape.
- ERP-ENH-008: Miles use feet for elevation; kilometers use meters. Elevation statistics and interactive profile labels update immediately without changing canonical meter data or route geometry. Gradient remains a percentage.
- ERP-ENH-009: Ride with GPS supports 10, 25, 50 or 100 routes per page (default 25), saved preference, search and Source/Visibility filters. Changing filters or page size resets pagination. Refresh retrieves a fresh library; eligible requests reuse bounded snapshots.
- ERP-PERF-001: Separate framework and mapping bundles and defer Help and About loading.
