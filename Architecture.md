# Endurance Route Planner – Architecture

## 2. High-Level Architecture

```mermaid
flowchart TB
    User[User]

    subgraph Frontend["apps/web – Vue 3 Frontend"]
        UI[Application UI]
        Store[Pinia Route Store]
        Services[Application Services]
        Map[MapLibre Map]
        Calculations[Turf / Route Calculations]
        Settings[Application Settings]
    end

    subgraph Shared["packages/shared"]
        Models[Shared Route Models]
    end

    subgraph Local["Local Mode"]
        Repository[Route Repository]
        IndexedDB[(IndexedDB)]
        LocalStorage[(localStorage Fallback)]
        Files[GPX / TCX Import and Export]
    end

    subgraph Hosted["Hosted Mode – Foundation"]
        API[NestJS REST API]
        Health[Health Endpoint]
        ORM[TypeORM]
        DB[(PostgreSQL / PostGIS)]
    end

    User --> UI
    UI --> Store
    UI --> Map
    Store --> Calculations
    Store --> Services
    Store --> Settings

    Models --> Store
    Models --> API

    Services --> Repository
    Services --> Files
    Repository --> IndexedDB
    Repository --> LocalStorage

    Services -. Future hosted operations .-> API
    API --> Health
    API --> ORM
    ORM --> DB
```

### Architecture principles

1. **Separation of concerns:** User interface, route state, persistence, and shared domain models are separated.
2. **Shared models:** The frontend and backend consume common TypeScript route definitions.
3. **Local-first operation:** Core route planning does not depend on a running API or database.
4. **Repository abstraction:** Route persistence is separated from the route store so different storage implementations can be used.
5. **Canonical units:** Route distances and speed calculations use kilometres and kilometres per hour internally, with user-facing unit conversion handled separately.
6. **Incremental hosted development:** Backend infrastructure is established separately from the currently functional local planning workflow.

---

## Development and Production

<img width="717" height="513" alt="image" src="https://github.com/user-attachments/assets/8437398b-24a6-481c-b893-47b19b39f2ba" />

### Hosted 
<img width="740" height="668" alt="image" src="https://github.com/user-attachments/assets/289eba39-7fb6-46f4-93d6-c87cae65948e" />




