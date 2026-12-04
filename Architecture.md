## Project Structure

```text
endurance-route-planner/
│
├── apps/
│   ├── web/                 # Existing Vue 3 application
│   │   ├── src/
│   │   └── package.json
│   │
│   └── api/                 # NestJS REST API
│       ├── src/
│       ├── database/
│       └── package.json
│
├── packages/
│   └── shared/              # Shared route domain model
│       ├── src/
│       └── package.json
│
├── docker-compose.yml
├── package.json             # npm workspace root
└── README.md
```
## Architecture Diagrams

### Development and Production

<img width="717" height="513" alt="image" src="https://github.com/user-attachments/assets/8437398b-24a6-481c-b893-47b19b39f2ba" />

### Hosted 
<img width="740" height="668" alt="image" src="https://github.com/user-attachments/assets/289eba39-7fb6-46f4-93d6-c87cae65948e" />

### Repo
<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/84bade1d-5ad3-4127-9737-26e6c51e04ce" />


<img width="3112" height="2212" alt="mermaid-diagram" src="https://github.com/user-attachments/assets/676565c9-2b55-4887-af57-db3671c59ec4" />

### Checkpoint Creation Workflow

<img width="800" height="748" alt="image" src="https://github.com/user-attachments/assets/a842748e-9af5-4cf2-99d7-66b76c119849" />

### Ride with GPS OAuth
<img width="747" height="776" alt="image" src="https://github.com/user-attachments/assets/14e4ee83-8226-4212-bb15-1d90256379de" />

The backend implementation is organized into three primary files (apps/api/scr/ride-with-gps/):
|Source file | Responsibility
|-- | --
|ride-with-gps.module.ts | NestJS module registration
|ride-with-gps.controller.ts | REST endpoints and OAuth callback
|ride-with-gps.service.ts | Authorization, encryption, session handling and upstream API requests

All integration endpoints use the base path /api/v1/integrations/ridewithgps
|Method | Endpoint | Purpose
|-- | -- | --
|GET | /connect | Generate OAuth authorization URL and state cookie
|GET | /callback | Validate state and exchange authorization code
|GET | /status | Determine whether a local integration session exists
|GET | /routes | List, search and paginate routes
|GET | /routes/:id | Retrieve route details
|POST | /disconnect | Attempt token revocation and clear session cookie


OAuth Autorization Workflow

<img width="676" height="824" alt="image" src="https://github.com/user-attachments/assets/b71a596a-6223-49c9-81af-fb74c0884fbe" />

