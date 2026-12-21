# Enhanced Points of Interest (POI) Discovery

> **Status:** Planned capability — requirements and conceptual architecture for ERP v1.3.0. ERP v1.2.0 is the accepted implementation baseline. The components and interfaces below are proposed, not a description of deployed functionality.

## Overview

Enhanced POI Discovery extends existing rest stop discovery into a configurable planning capability for endurance cyclists, bikepackers and self-supported riders. It helps riders locate food, water, medical facilities, accommodation, cycling services and transportation without automatically changing their ride plan.

The default Traditional Rest Stops preset shall preserve existing discovery behavior. Discovery and Auto Compute remain independently usable. No paid provider or additional infrastructure is authorized by this design.

## Entity catalog

| Category | Proposed entity types | Count |
| --- | --- | ---: |
| Food and Hydration | Restaurants, cafés, fast food, convenience stores, supermarkets, drinking water, bakeries | 7 |
| Medical and Emergency | Hospitals, clinics, urgent care facilities, pharmacies, police stations, fire stations | 6 |
| Accommodation and Rest | Campgrounds, hotels and motels, hostels, shelters, picnic areas, public restrooms | 6 |
| Cycling Services | Bicycle shops, bicycle repair stations, bicycle rental facilities, bicycle parking | 4 |
| Public Transportation | Bus stops, bus stations, train stations, ferry terminals, transit stations | 5 |
| General Services | Fuel stations, ATMs, public parks, visitor centers, public charging stations | 5 |
| **Total** | | **33** |

Catalog entries have stable identifiers, category identifiers, labels, icons and provider mappings. Labels and provider tags are not identity keys. Multiple provider tags may map to one entity type; one facility may have several types. Unsupported types must be identified rather than silently represented as supported.

### Discovery presets

| Preset | Intended purpose |
| --- | --- |
| Traditional Rest Stops | Existing default discovery behavior |
| Endurance Cycling | Food, hydration and ride support |
| Bikepacking | Overnight accommodation, supplies and cycling support |
| Emergency and Safety | Medical and emergency facilities |
| Public Transportation | Transportation facilities |
| All Entities | All supported catalog types, subject to query limits |
| Custom Selection | User-selected types and categories |

Preset membership is provisional until existing discovery behavior and provider coverage are assessed. Individual selection, category selection, Select All, Clear and Restore Defaults shall be supported. Persist preferences using existing settings mechanisms and respect configured units. Clear selection must not accidentally trigger an unrestricted query.

## Architect implement by ERP for POI discovery

<img width="739" height="625" alt="image" src="https://github.com/user-attachments/assets/bf06c5ae-8cdf-4e9d-96d5-15a229a303fd" />

## Conceptual architecture

```mermaid
flowchart TD
    UI[Discovery configuration and results UI] --> CFG[Discovery configuration]
    CAT[Entity catalog and presets] --> CFG
    PREF[Existing settings] <--> CFG
    ROUTE[Active route snapshot] --> SCOPE[Spatial scope builder]
    CFG --> SCOPE
    SCOPE --> COORD[Discovery coordinator]
    CAT --> COORD
    COORD <--> CACHE[Bounded query cache]
    COORD --> ADAPTER[Provider adapter]
    ADAPTER --> PROVIDER[Approved discovery provider]
    PROVIDER --> ADAPTER
    ADAPTER --> NORMAL[Normalize and deduplicate]
    NORMAL --> PROX[Route proximity and occurrence matching]
    ROUTE --> PROX
    PROX --> RESULT[Versioned discovery results]
    RESULT --> UI
    RESULT --> MAP[Map markers and details]
    MAP --> ACTION[Explicit user-selected planning action]
    ACTION --> PLAN[Existing checkpoint and route workflows]
    PLAN --> AC[Auto Compute planned-stop inputs]
```

The coordinator owns query lifecycle and bounded execution. The provider adapter isolates provider-specific query and response formats. Normalization, spatial calculations and catalog configuration should be independently testable. Existing map, route, checkpoint and settings services should be reused where practical. Physical placement of adapters, caching and orchestration in the web or API layers remains subject to source assessment and provider credential requirements.

## Automatic geographic provider selection
ERP automatically calculates the geographic extent of the requested search (for POIs), including the selected search radius, and compares it against a registry of approved provider coverage areas.

<img width="759" height="750" alt="image" src="https://github.com/user-attachments/assets/5e526c78-6906-4011-8ece-95a583b7d705" />

For example:

Imported route | Geographic region | Eligible providers
-- | -- | --
UNBOUND Gravel 350 | Kansas, USA | Global, North America
Coldwater Climbs | Alabama and Tennessee, USA | Global, North America
Paris–Brest–Paris | France | Global, Europe
London–Edinburgh–London | United Kingdom | Global, Europe
Transcontinental Race | Multiple European countries | Global, qualifying regional providers


The important distinction is that ERP automatically calculates the search boundaries, while the coverage of each provider would remain explicitly qualified.

ERP would never assume that a provider contains worldwide data simply because its endpoint is accessible.

## Geographic Provider Registry and Automatic Coverage Selection

ERP provides the following capabilities:

- Configurable registry of up to eight approved discovery providers.
- Automatic geographic provider selection based on the selected route, search scope and search radius.
- Geographic coverage validation before contacting a provider.
- Configurable provider priority and provider-specific cooldown.
- Compatibility with existing provider environment variables.
- Updated POI Discovery help dialog and coverage notifications.
- Eight additional automated provider tests.

### How automatic provider selection works

<img width="823" height="402" alt="image" src="https://github.com/user-attachments/assets/2b98ca59-e37c-458c-99f5-fe9a9e1380ae" />

The geographic coverage is configured once per provider, rather than manually adjusted for each imported route.

ERP automatically determines which configured provider covers the requested area. This remains independent of the map provider.

### Search discovery providers

ERP does not require a provider to cover the entire requested search area, it evaluates each search section independently and utilized the appropriate provider.

<img width="744" height="327" alt="image" src="https://github.com/user-attachments/assets/2fc44cdf-99e2-4927-b14d-dc5c69c276d7" />

## Discovery scope and spatial processing

Support the entire route, selected route segments and a radius around selected checkpoints, subject to provider capabilities. Convert configured distances into consistent internal units. Build a corridor or bounded query covering the selected geometry; partition long routes when required, then filter results against the actual selected scope. Bounding boxes alone are not sufficient to establish corridor membership.

```mermaid
flowchart TD
    A[Route snapshot and discovery distance] --> B{Selected scope}
    B -->|Entire route| C[Full route geometry]
    B -->|Selected segments| D[Occurrence-aware geometry subset]
    B -->|Checkpoint| E[Checkpoint-centered search area]
    C --> F[Build geographic search bounds]
    D --> F
    E --> F
    F --> G[Partition within provider limits]
    G --> H[Execute bounded queries]
    H --> I[Merge and normalize results]
    I --> J[Filter against actual selected scope]
    J --> K[Project onto route and retain occurrences]
    K --> L[Publish current result set]
```

For each POI, compute geometric proximity to the route and nearest cumulative route distance using the relevant route occurrence. Overlapping, out-and-back and loop routes may produce multiple equally relevant occurrences; retain enough information for explicit selection. Geographic distance from a POI to a route is not a cycling detour distance. Only a successful routing calculation can establish a proposed riding distance. Use appropriate geodesic or projected calculations and test boundary cases, including long routes and repeated coordinates.

## Provider abstraction and query lifecycle

Provider mappings must be validated against the selected service. Illustrative OpenStreetMap-style tags include `amenity=hospital`, `amenity=pharmacy`, `tourism=camp_site`, `shop=bicycle`, `amenity=bicycle_repair_station`, `highway=bus_stop`, `railway=station`, `amenity=drinking_water` and `amenity=toilets`. These are candidate mappings, not verified provider support or exhaustive definitions. Urgent care, transit stations and charging facilities require particular mapping and coverage review.

```mermaid
sequenceDiagram
    actor Rider
    participant UI as Discovery UI
    participant C as Coordinator
    participant K as Cache
    participant P as Provider adapter
    participant N as Normalization and spatial processing
    Rider->>UI: Select types, scope and distance
    UI->>C: Start request with route and configuration revision
    C->>K: Look up compatible query results
    alt Valid cache hit
        K-->>C: Cached provider data
    else Cache miss
        loop Bounded query partitions
            C->>P: Request approved entity types and bounds
            P-->>C: Results or classified failure
        end
        C->>K: Store eligible results with freshness metadata
    end
    C->>N: Normalize, deduplicate and filter
    N-->>C: Results and coverage status
    alt Request still current
        C-->>UI: Complete, partial, empty or failed status
    else Route or configuration changed
        C-->>UI: Discard stale response
    end
```

Cache keys should include provider identity, mapping version, selected types and normalized geographic bounds. Freshness, retention, cache size and permitted storage depend on provider policies. Never cache confidential credentials. Use bounded concurrency, timeouts and retry limits; honor provider throttling and cancel or reject obsolete requests. Partial results must identify incomplete coverage; an empty successful query is distinct from a failed query. Do not overwrite valid results with an obsolete response or corrupt active route state on failure.

## Normalized POI model

The following logical model is illustrative, not a finalized persistence schema.

```mermaid
classDiagram
    class EntityType {
        stableId
        categoryId
        label
        icon
        providerMappings
    }
    class DiscoveryConfiguration {
        selectedTypeIds
        presetId
        scope
        distance
        displayPreferences
    }
    class POI {
        stableIdentity
        nameOptional
        coordinates
        entityTypeIds
        addressOptional
        hoursOptional
        websiteOptional
        telephoneOptional
        provenance
    }
    class RouteOccurrence {
        routeRevision
        geometryPosition
        cumulativeDistance
        geometricProximity
    }
    class DiscoveryResult {
        requestRevision
        coverageStatus
        fetchedAt
        warnings
    }
    DiscoveryConfiguration --> EntityType : selects
    DiscoveryResult "1" --> "0..*" POI : contains
    POI --> EntityType : classified by
    POI "1" --> "0..*" RouteOccurrence : proximity matches
```

Prefer provider-qualified identifiers for deduplication. Cross-provider or node/area duplicates require conservative matching of coordinates, names and types; nearby distinct facilities must not be merged merely because they share a category. Retain provenance and available metadata. Missing values remain unknown; do not fabricate names, opening hours, addresses or contact details. Treat provider text and URLs as untrusted input and render safely.

## User interface and map presentation

Provide a responsive discovery panel with collapsible categories, presets, selection controls, scope and distance controls, progress, cancellation where supported, and clear empty/partial/error states. Separate discovery configuration from display-only filtering where practical. Use category-specific markers and accessible legends; optional labels and density management must not hide the distinction between informational facilities and planned stops. Marker clustering or equivalent techniques are candidates for long-route performance assessment.

POI details should expose available name, category, coordinates, address, opening hours, website and telephone, along with geometric proximity and route occurrence information. Clearly identify unavailable or potentially outdated data. Discovery does not guarantee facility access, opening hours, emergency availability or bicycle transportation eligibility. Users should independently verify critical facilities and transit policies.

## Route planning and Auto Compute integration

```mermaid
flowchart TD
    A[Discovered informational POI] --> B{Explicit rider action}
    B -->|View or center map| C[Informational display only]
    B -->|Create checkpoint| D[Existing checkpoint workflow]
    B -->|Out-and-back or localized reroute| E[Existing Modify Route workflow]
    E --> F[Occurrence-aware anchor selection]
    F --> G[Production routing and comparative preview]
    G --> H{Valid result and explicit Apply}
    H -->|No| C
    H -->|Yes| I[Atomic route update and session Undo]
    D --> J[Eligible checkpoint or planned stop]
    I --> J
    J --> K{Explicitly designated planned stop}
    K -->|No| L[Preserve manual planning]
    K -->|Yes| M[Auto Compute input snapshot]
    M --> N[Compute and review proposed pacing]
    N --> O[Explicit Auto Compute Apply]
```

Reuse the v1.2.0 route modification workflow, including eligible existing checkpoint selection, departure/rejoin occurrence anchors, comparative preview, production geometry validation, atomic Apply and session-scoped Undo. Test geometry must not be applied. Discovery must not implicitly create checkpoints, change route geometry, change target distance or adjust pacing. Existing checkpoint creation is a separate explicit action.

Only explicitly designated planned stops participate in Auto Compute rest allocation. An informational POI does not imply a stop, a detour, an arrival deadline or a rest duration. Opening hours are informational unless the rider explicitly establishes applicable scheduling constraints. Applied route modifications invalidate stale computation inputs; Auto Compute uses updated segment distances and the existing Ride Start Date and Time, including automatic nighttime determination. See [[Auto Compute|Auto-Compute]] and [[Route Modification|Route-Modification]].

## Reliability, security and performance

- Preserve local and hosted modes, saved routes, RWGPS integration, route modification, checkpoint management and elevation workflows.
- Reuse existing discovery infrastructure where practical. No paid service or new infrastructure is authorized without separate approval.
- Review provider licensing, attribution, query limits, cache permissions and acceptable-use policies before selecting or expanding a provider.
- Keep confidential credentials outside browser bundles and logs; use server-side mediation when required. Send only necessary query bounds and entity types, not account identifiers or unrelated route data.
- Evaluate representative routes of 350 miles or greater, dense urban areas, sparse rural areas and overlapping geometry. Measure request count, latency, memory, result count and map responsiveness; establish thresholds during assessment.
- Preserve active route and ride plan on cancellation, empty results, partial coverage, provider failure or stale responses.

## Requirements traceability and verification

Identifiers below retain the underscore notation used in Issue #10. All 23 requirements remain proposed for the consolidated baseline; the verification column identifies planned evidence, not completed tests.

| ID | Requirement summary | Planned verification |
| --- | --- | --- |
| POI_01 | Preserve default rest stop behavior | Baseline comparison and regression |
| POI_02 | Extensible catalog and mappings | Catalog schema and mapping tests |
| POI_03 | Individual/category selection and bulk controls | UI selection tests |
| POI_04 | Presets and custom selections | Preset composition and transitions |
| POI_05 | Settings persistence and units | Reload and unit conversion tests |
| POI_06 | Configurable geographic scopes | Corridor, segment and checkpoint boundary tests |
| POI_07 | Normalize and deduplicate | Duplicate and distinct-facility fixtures |
| POI_08 | Proximity and route occurrences | Loop, overlap and detour distinction tests |
| POI_09 | Markers, legend, filters, labels and density | Accessible map and dense-result tests |
| POI_10 | Available facility details without fabrication | Missing metadata and safe rendering tests |
| POI_11 | Map navigation and checkpoint creation | Explicit action integration tests |
| POI_12 | Existing reroute workflows | Anchor, preview, Apply and Undo regression |
| POI_13 | Planned-stop Auto Compute integration | Explicit designation and input reconciliation |
| POI_14 | No automatic ride plan mutation | State and persistence invariance tests |
| POI_15 | Empty, partial and failed results | Failure, cancellation and stale response tests |
| REL_01 | Existing architecture reuse | Source assessment and design review |
| REL_02 | Provider policy compliance | Licensing and attribution review |
| REL_03 | Bounded queries, caching and lifecycle | Timeout, throttling, retry and cache tests |
| REL_04 | Long-route performance | Representative 350+ mile benchmarks |
| REL_05 | Credential and data protection | Bundle, network and log inspection |
| REL_06 | Facility data limitations | Warning and unknown-data acceptance |
| REL_07 | Existing ERP compatibility | Local and hosted regression suite |
| REL_08 | Tests and documentation | Incremental acceptance and documentation review |

## Proposed implementation sequence

1. Requirements definition and existing architecture assessment.
2. Entity catalog, provider mappings and discovery configuration.
3. Discovery service, spatial processing and provider integration.
4. Discovery UI, map visualization and facility details.
5. Checkpoint and route modification integration.
6. Auto Compute planned-stop integration.
7. Consolidated regression testing and documentation.
8. Release publication and production acceptance.

## Outstanding architectural decisions

Finalize provider selection and supported mappings; exact default preset parity; preset membership; geographic scope limits; query partitioning and caching policies; deduplication tolerances; occurrence selection semantics; marker density strategy; planned-stop persistence; measurable performance thresholds; and component placement after source assessment. Arbitrary user-defined provider queries are deferred. Issue #3 is not a prerequisite. Core POI Discovery does not depend on completion of Auto Compute.

## Related documentation

- [Issue #10 — Enhanced POI Discovery](https://github.com/georgedias/route_planner/issues/10) — authoritative proposed requirements.
- [Issue #6 — Auto Compute](https://github.com/georgedias/route_planner/issues/6).
- [Issue #4 — Route Modification](https://github.com/georgedias/route_planner/issues/4).
- [Issue #3 — Map Capabilities](https://github.com/georgedias/route_planner/issues/3).
- [[Architecture]] · [[Auto Compute|Auto-Compute]] · [[Route Modification|Route-Modification]] · [[Routes Storage Architecture|Routes-Storage-Architecture]] · [[ERP Workflows|ERP-Workflows]].
