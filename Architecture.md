### Project Structure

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
### Architecture Diagram
<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/84bade1d-5ad3-4127-9737-26e6c51e04ce" />
