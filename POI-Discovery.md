# Enhanced Points of Interest (POI) Discovery

> Describes Traditional Rest Stops and Enhanced POI Discovery in ERP v1.3.0. Diagrams illustrate logical responsibilities; actual provider coverage depends on deployment configuration.

## Overview

Enhanced POI Discovery extends existing rest stop discovery into a configurable planning capability for endurance cyclists, bikepackers and self-supported riders. It helps riders locate food, water, medical facilities, accommodation, cycling services and transportation without automatically changing their ride plan.

Traditional Rest Stops remains the default discovery mode. The Enhanced POI Discovery preset with the same name is a separate, expanded resupply selection. Discovery and Auto Compute remain independently usable.

## Entity catalog

| Category | Entity types | Count |
| --- | --- | ---: |
| Food and Hydration | Restaurants, cafés, fast food, convenience stores, supermarkets, discount and variety stores, general stores, grocery stores, drinking water, bakeries | 10 |
| Medical and Emergency | Hospitals, clinics, urgent care facilities, pharmacies, police stations, fire stations | 6 |
| Accommodation and Rest | Campgrounds, hotels and motels, hostels, shelters, picnic areas, public restrooms | 6 |
| Cycling Services | Bicycle shops, bicycle repair stations, bicycle rental facilities, bicycle parking | 4 |
| Public Transportation | Bus stops, bus stations, train stations, ferry terminals, transit stations | 5 |
| General Services | Fuel stations, ATMs, public parks, visitor centers, public charging stations | 5 |
| **Total** | | **36** |

Catalog entries have stable identifiers, category identifiers, labels, icons and provider mappings. Labels and provider tags are not identity keys. Multiple provider tags may map to one entity type; one facility may have several types. Unsupported types must be identified rather than silently represented as supported.

### Discovery presets

| Preset | Intended purpose |
| --- | --- |
| Traditional Rest Stops | Convenience stores, supermarkets, fuel, drinking water, discount and variety stores, general stores and grocery stores (7) |
| Endurance Cycling | Traditional selection plus restaurants, cafés, fast food, bakeries, restrooms, bicycle shops/repair, shelters and pharmacies (16) |
| Bikepacking | Traditional selection plus campgrounds, hotels/motels, hostels, shelters, picnic areas, restrooms, bicycle shops/repair, parks and charging (17) |
| Emergency and Safety | All six medical/emergency types |
| Public Transportation | All five transportation types |
| All Entities | All 36 supported catalog types, subject to query limits |
| Custom Selection | User-selected types and categories |

Select a preset, individual types or categories. Select all, Clear and Defaults support bulk selection. A cleared selection does not trigger an unrestricted query. Preferences respect distance units.

## ERP architecture for POI discovery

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

The browser configures and displays the scope; the NestJS API validates input, plans bounded queries, selects approved providers, normalizes and filters candidates, and returns coverage and provenance. Shared catalog identifiers are independent of provider-specific mappings. Route and checkpoint actions remain frontend responsibilities.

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


The important distinction is that ERP automatically calculates the search boundaries, while the coverage of each provider remains explicitly qualified.

ERP does not assume that a provider contains worldwide data simply because its endpoint is accessible.

## Geographic Provider Registry and Automatic Coverage Selection

ERP provides the following capabilities:

- Configurable registry of up to eight approved discovery providers.
- Automatic geographic provider selection based on the selected route, search scope and search radius.
- Geographic coverage validation before contacting a provider.
- Configurable provider priority and provider-specific cooldown.
- Compatibility with existing provider environment variables.
- Updated POI Discovery help dialog and coverage notifications.

### How automatic provider selection works

<img width="823" height="402" alt="image" src="https://github.com/user-attachments/assets/2b98ca59-e37c-458c-99f5-fe9a9e1380ae" />

The geographic coverage is configured once per provider, rather than manually adjusted for each imported route.

ERP automatically determines which configured provider covers the requested area. This remains independent of the map provider.

### Search discovery providers

ERP evaluates each planned section independently. A selected provider must cover the entire buffered section; ERP does not dynamically split sections at coverage boundaries. Uncovered sections produce a coverage gap.

<img width="744" height="327" alt="image" src="https://github.com/user-attachments/assets/2fc44cdf-99e2-4927-b14d-dc5c69c276d7" />

## How to search

| | Traditional Rest Stops (legacy mode) | Enhanced POI Discovery |
| --- | --- | --- |
| Types | Convenience stores/supermarkets, fuel, cafés/restaurants, public restrooms, drinking water | 36 types in six categories; seven presets or custom selection |
| Scope | Entire route, sampled up to 250 query coordinates | Entire route, Between checkpoints, Around selected checkpoints independently |
| Radius | 0.50, 1, 2, 5 km (0.31, 0.62, 1.24, 3.11 mi) | 0.25, 0.50, 1, 2, 5 mi (0.40, 0.80, 1.61, 3.22, 8.05 km); legacy 1 km default also available |
| Action | Find places along route | Search POIs |
| Provider | Separate legacy Overpass configuration | Coverage-qualified API provider registry |

Changing distance units changes the display, not the physical search area. Restore defaults retains the legacy 1 km (approximately 0.62 mi) radius.

Select mode, types, radius and scope, then search. Review returned places, filter results, show facility names or choose Show on map. The **?** next to Point of interest discovery opens a centered Help dialog covering both modes and their restrictions.

### Understanding search results

| Status | Meaning |
| --- | --- |
| Complete | All requested enhanced sections completed, not proof that every facility was found. |
| Complete — no mapped places found | No matching mapped facilities were returned; real-world facilities may exist. |
| Partial | Some sections/results could not be returned. Try a shorter interval, fewer checkpoints/types or smaller radius. |
| Unavailable / failed | Coverage, freshness, availability or response verification prevented the search. Try a smaller area or retry later. |

The reported route sections searched are geographic subdivisions, not numbers of search engines. Retrieval and OSM data timestamps and alternate-provider or failure notices appear when available.

## Discovery scope and spatial processing

Enhanced discovery uses the actual selected geometry and physical radius, with a conservative simplification margin. Long routes are partitioned within service limits, then results are filtered against the original scope. Bounding rectangles alone do not establish corridor proximity.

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

ERP calculates geographic proximity and cumulative route distance. Overlapping, out-and-back and loop routes may produce multiple relevant traversal occurrences. Geographic proximity is not riding distance; only a successful routing calculation establishes the added riding distance.

## Provider abstraction and query lifecycle

The backend maps curated catalog entries to OpenStreetMap predicates. The expanded resupply selection includes discount/variety, general and grocery stores as well as convenience stores, supermarkets, fuel and drinking water. A facility must have matching mapped tags to be returned. Arbitrary user-defined provider queries are not supported.

| Resupply type | OSM mapping |
| --- | --- |
| Convenience stores | shop=convenience |
| Supermarkets | shop=supermarket |
| Fuel stations | amenity=fuel |
| Drinking water | amenity=drinking_water |
| Discount and variety stores | shop=variety_store |
| General stores | shop=general |
| Grocery stores | shop=grocery |

Urgent care and transit station mappings are candidate-limited; their classification alone does not establish access, operating hours or suitability.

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

The service uses bounded attempts, deadlines, rate limits, provider cooldown and freshness checks. Only complete results are cached. Deadline expiry can retain verified partial results, whereas explicit cancellation discards results. Obsolete responses cannot update the current search. Enhanced limits include 20,000 route points, 5,000 km, four upstream attempts including retries and alternates, and 500 returned candidates. Polar and date-line-crossing enhanced scopes are unsupported.

## Normalized POI model

The following logical model illustrates the provider-neutral catalog and result structure, not a database schema.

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

Results use source identities to deduplicate overlapping queries without merging distinct facilities simply because they share a category. Available metadata and provenance are retained; missing names, hours, addresses and contact details remain unknown. Provider text and links are untrusted data.

## User interface and map presentation

The panel includes presets, category and type selections, scope, radius, status and results. Map markers identify facilities; selection displays details and explicit planning actions without creating a checkpoint. Result filtering and display preferences do not modify route geometry.

Facility details show available metadata and proximity/occurrence information. A facility visible in another mapping application may not be mapped or correctly classified in OSM. Alternate Overpass endpoints may use the same data. Verify opening hours, supplies, access and transit policies independently; use custom coordinates or map-selected destinations for known missing facilities.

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

Choose **Add new stop** without relocating an existing checkpoint. Review the traversal occurrence; use a direct checkpoint within 1 metre of the route, or a cycling out-and-back returning to that occurrence. Set name, type and duration, calculate and preview, then Apply. For relocation choose **Modify existing checkpoint**; the clicked POI is preselected. Manual selection supports proximity filtering. Off-route Apply requires production routing; test geometry is preview-only. Discovering or selecting a place alone never changes the route.

Only explicitly designated planned stops participate in Auto Compute rest allocation. An informational POI does not imply a stop, a detour, an arrival deadline or a rest duration. Opening hours are informational unless the rider explicitly establishes applicable scheduling constraints. Applied route modifications invalidate stale computation inputs; Auto Compute uses updated segment distances and the existing Ride Start Date and Time, including automatic nighttime determination. See [[Auto Compute|Auto-Compute]] and [[Route Modification|Route-Modification]].

## Reliability, security and performance

Provider coverage is configured by the ERP operator, not the rider. ERP automatically selects providers based on ride geography, independently of device location or map tile provider. Worldwide planning is possible, but discovery requires an approved provider with sufficient coverage, acceptable freshness and available capacity. See [[Deployment]] and [[ERP-API]].

Only the applicable geometry and search criteria are transmitted to discovery services. Keep OSM attribution visible; provider usage and privacy policies apply. Do not rely on discovery as a sole source for emergency planning. Cancellation, provider failure and incomplete results leave the active route unchanged.

## Related documentation

- [[Architecture]] · [[Auto Compute|Auto-Compute]] · [[Route Modification|Route-Modification]] · [[Routes Storage Architecture|Routes-Storage-Architecture]] · [[ERP Workflows|ERP-Workflows]].
