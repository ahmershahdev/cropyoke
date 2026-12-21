# Proposed architecture and logical data model

Mobile farm management platform for field mapping, crop records, resource planning, offline scouting and authorized sensor analytics.

The design is initially a modular application with purposeful service boundaries. Validate at M1, document decisions, and update at M10 to represent implemented services. Local Docker Compose provides deterministic backend/data/worker environments, while native clients run on supported device/emulator build profiles if relevant.

```mermaid
flowchart TD
    U["Flutter app and web/operator console"] --> A["Dart domain, state management and device adapters"]
    A --> P["REST and real-time API (Node/TypeScript)"]
    P --> D[Domain authorization and business invariants]
    D --> B["PostgreSQL, Redis and device SQLite"]
    D --> W["Job workers and device synchronization"]
    W --> D
    D --> Q[Quarantined uploads and scanned artifacts]
    D --> O[Structured audit, metrics and traces]
    W --> O
```

## Logical ERD

```mermaid
erDiagram
    FARM ||--o{ FIELD : contains
    FIELD ||--o{ SEASON : hosts
    SEASON ||--o{ TASK : plans
    FIELD ||--o{ OBSERVATION : records
    SENSOR ||--o{ READING : emits
    SEASON ||--o{ HARVEST_BATCH : yields
    INVENTORY_ITEM ||--o{ STOCK_MOVE : tracks
```

## Planned technology

| Layer | Approach |
|---|---|
| Stack | Flutter/Dart, Riverpod or BLoC, Drift/SQLite, isolates, platform channels, Android/iOS, optional Flutter Web/shared console, TypeScript API, PostgreSQL, Redis and background jobs |
| Domain specialization | GIS/GPS, camera, BLE simulated sensor pairing, offline maps and background synchronization. |
| Quality | Dart unit/widget tests, Flutter integration_test and Patrol/device E2E for native permission/platform flows, instrumented branch coverage when supported by the chosen SDK, backend TypeScript coverage, Playwright for web surfaces, k6, Docker Compose |
| Operations | Docker Compose, GitHub Actions, local seeded environments, health checks and observability |

## Design and ownership

- Separate presentation, domain behavior, application services, adapter/repository contracts, persistence and controlled workers. Choose data modeling, validation and transactions based on integrity requirements. Avoid unnecessary microservices and dependencies.
- Keep authoritative state in authorized application services, with scoped identifiers and ownership. Document job isolation, APIs, event schemas, signatures, replay, retry and concurrency. Mobile clients use versioned local state and reconnect reconciliation, while backend services validate permissions/invariants.
- Maintain API schema, migration/seed, integration simulator, model/data licensing where relevant, accessibility and documentation. No hardcoded credentials, sensitive sample records or real payment/medical/financial actions in demo environments.
- Define roles: Farm owner, farm manager, field worker, agronomist reviewer, inventory operator, administrator. Establish an access matrix and data/field restrictions, audit history and deletion/retention behavior before implementing modules.
- In M1 pin toolchains and dependency versions, establish local run/test commands and meaningful ADRs. In M10 update diagrams and include final screenshots and verified build/test evidence.
