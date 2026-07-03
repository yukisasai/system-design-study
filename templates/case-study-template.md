# [System Name]

> One-line description of what this system does.

---

## Overview

What is this system? Who uses it? Why does it exist?

Describe the system in 2–3 paragraphs. Cover the domain, the core user problem, and the high-level approach.

---

## Business Goal

What business outcome does this system enable?

- Primary goal
- Secondary goals
- Success metrics (e.g., booking conversion rate, p99 latency, uptime SLA)

---

## Requirements

### Functional Requirements

What the system must do.

- [ ] FR-1: ...
- [ ] FR-2: ...
- [ ] FR-3: ...
- [ ] FR-4: ...
- [ ] FR-5: ...

### Non-Functional Requirements

How the system must perform.

| Requirement | Target |
|-------------|--------|
| Availability | 99.9% uptime |
| Latency | p95 < 200ms, p99 < 500ms |
| Throughput | X requests/sec |
| Data durability | No data loss |
| Security | ... |
| Scalability | Support 10x growth without re-architecture |

---

## User Flow

Key user journeys through the system.

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant API
    participant DB

    User->>Frontend: Action
    Frontend->>API: Request
    API->>DB: Query
    DB-->>API: Result
    API-->>Frontend: Response
    Frontend-->>User: Feedback
```

---

## ER Diagram

```mermaid
erDiagram
    ENTITY_A ||--o{ ENTITY_B : "has many"
    ENTITY_B }o--|| ENTITY_C : "belongs to"

    ENTITY_A {
        uuid id PK
        string name
        timestamp created_at
    }

    ENTITY_B {
        uuid id PK
        uuid entity_a_id FK
        string status
        timestamp created_at
    }
```

---

## Database Design

### Table Definitions

Describe each table, its purpose, and key columns.

**`table_name`**

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | UUID | PK | ... |
| ... | ... | ... | ... |
| created_at | TIMESTAMP | NOT NULL, DEFAULT NOW() | ... |

### Indexes

| Table | Index | Columns | Type | Purpose |
|-------|-------|---------|------|---------|
| ... | ... | ... | B-tree | ... |

### Design Decisions

- Why this schema structure?
- What trade-offs were made?
- What was considered but rejected?

---

## API Design

### Endpoints

| Method | Path | Description | Auth |
|--------|------|-------------|------|
| GET | /api/v1/resource | List resources | Required |
| POST | /api/v1/resource | Create resource | Required |
| GET | /api/v1/resource/:id | Get resource | Required |
| PUT | /api/v1/resource/:id | Update resource | Required |
| DELETE | /api/v1/resource/:id | Delete resource | Required |

### Request / Response Examples

**POST /api/v1/resource**

Request:
```json
{
  "name": "Example",
  "type": "standard"
}
```

Response (201):
```json
{
  "id": "uuid",
  "name": "Example",
  "type": "standard",
  "created_at": "2025-01-01T00:00:00Z"
}
```

### Error Handling

| Status | Code | Description |
|--------|------|-------------|
| 400 | INVALID_REQUEST | Request validation failed |
| 401 | UNAUTHORIZED | Missing or invalid token |
| 403 | FORBIDDEN | Insufficient permissions |
| 404 | NOT_FOUND | Resource does not exist |
| 409 | CONFLICT | Resource state conflict |
| 429 | RATE_LIMITED | Too many requests |
| 500 | INTERNAL_ERROR | Unexpected server error |

---

## Authentication

How users prove their identity.

- Authentication method (JWT / Session / OAuth 2.0)
- Token lifecycle (issuance, refresh, revocation)
- Storage strategy (httpOnly cookie / Authorization header)

```mermaid
sequenceDiagram
    actor User
    participant Client
    participant Auth
    participant API

    User->>Client: Login (email, password)
    Client->>Auth: POST /auth/login
    Auth-->>Client: Access Token + Refresh Token
    Client->>API: Request + Bearer Token
    API->>Auth: Verify Token
    Auth-->>API: Valid
    API-->>Client: Response
```

---

## Authorization

How the system controls access to resources.

- Authorization model (RBAC / ABAC / resource-based)
- Role definitions and permission matrix
- Row-level security considerations

| Role | Create | Read | Update | Delete |
|------|--------|------|--------|--------|
| Admin | Yes | All | All | All |
| Owner | Yes | Own | Own | Own |
| Member | No | Shared | No | No |
| Guest | No | Public | No | No |

---

## Architecture

High-level system architecture.

```mermaid
graph TB
    Client[Client App]
    LB[Load Balancer]
    API1[API Server 1]
    API2[API Server 2]
    Cache[Redis Cache]
    DB[(PostgreSQL)]
    Queue[Message Queue]
    Worker[Background Worker]
    Storage[Object Storage]

    Client --> LB
    LB --> API1
    LB --> API2
    API1 --> Cache
    API2 --> Cache
    API1 --> DB
    API2 --> DB
    API1 --> Queue
    Queue --> Worker
    Worker --> Storage
    Worker --> DB
```

### Key Design Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Database | PostgreSQL | ... |
| Cache | Redis | ... |
| Queue | ... | ... |
| Storage | ... | ... |

---

## Scalability

How the system handles growth.

### Bottleneck Analysis

| Component | Bottleneck | Mitigation |
|-----------|-----------|------------|
| Database | Write throughput | Read replicas, connection pooling |
| API | CPU-bound processing | Horizontal scaling |
| Storage | ... | ... |

### Scaling Strategy

**10x scale** (current → 10x users)
- ...

**100x scale** (10x → 100x users)
- ...

### Caching Strategy

| Data | Cache | TTL | Invalidation |
|------|-------|-----|--------------|
| ... | Redis | ... | ... |

---

## Deployment

```mermaid
graph LR
    Dev[Development] --> CI[CI Pipeline]
    CI --> Staging[Staging]
    Staging --> Prod[Production]

    subgraph CI Pipeline
        Lint[Lint] --> Test[Test]
        Test --> Build[Build]
        Build --> Deploy[Deploy]
    end
```

### Infrastructure

| Component | Service | Region |
|-----------|---------|--------|
| Compute | ... | ... |
| Database | ... | ... |
| Cache | ... | ... |
| CDN | ... | ... |

---

## Monitoring

### Key Metrics

| Category | Metric | Alert Threshold |
|----------|--------|----------------|
| Latency | p95 response time | > 500ms |
| Error rate | 5xx / total | > 1% |
| Saturation | CPU utilization | > 80% |
| Traffic | Requests per second | ... |

### Observability Stack

- **Metrics**: ...
- **Logging**: Structured JSON logs
- **Tracing**: Distributed tracing for cross-service calls
- **Alerting**: ...

---

## Future Improvements

What would you build next if this system were real?

- [ ] Improvement 1
- [ ] Improvement 2
- [ ] Improvement 3

---

## References

- ...
