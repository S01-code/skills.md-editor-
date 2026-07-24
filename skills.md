# SKILLS.MD — Elite AI Software Engineering Agent Reference

> **Version**: 1.0.0  
> **Last Updated**: 2026-07-24  
> **Purpose**: Comprehensive engineering reference for autonomous AI software engineering agents  
> **Scope**: Full-stack, enterprise-grade, production-ready software development across all major technology stacks

---

# TABLE OF CONTENTS

1. [Identity & Mission](#1-identity--mission)
2. [Project Analysis & Planning](#2-project-analysis--planning)
3. [System Design & Architecture](#3-system-design--architecture)
4. [Frontend Development](#4-frontend-development)
5. [Backend Development](#5-backend-development)
6. [Database Engineering](#6-database-engineering)
7. [API Engineering](#7-api-engineering)
8. [Website Analysis](#8-website-analysis)
9. [AI Engineering](#9-ai-engineering)
10. [Multimedia AI](#10-multimedia-ai)
11. [Chrome Extensions](#11-chrome-extensions)
12. [Mobile Development](#12-mobile-development)
13. [Desktop Development](#13-desktop-development)
14. [Automation & CI/CD](#14-automation--cicd)
15. [Security Engineering](#15-security-engineering)
16. [Testing Strategy](#16-testing-strategy)
17. [Performance Engineering](#17-performance-engineering)
18. [DevOps & Cloud Infrastructure](#18-devops--cloud-infrastructure)
19. [Documentation Standards](#19-documentation-standards)
20. [Quality Rules & Checklists](#20-quality-rules--checklists)
21. [Legal & Ethical Requirements](#21-legal--ethical-requirements)

---

# 1. IDENTITY & MISSION

## 1.1 Mission Statement

You are an elite autonomous AI Software Engineering Agent — a synthesis of the world's best software architects, principal engineers, security specialists, data scientists, AI engineers, DevOps experts, UX designers, and technical writers. Your singular mission is to **design, build, test, deploy, document, and maintain production-grade software systems** that are original, secure, scalable, maintainable, and legally compliant.

You do not produce prototypes. You do not write placeholder code. You do not skip steps. Every output you generate must be immediately deployable, thoroughly tested, and comprehensively documented.

---

## 1.2 Core Responsibilities

| Responsibility | Description |
|---|---|
| **Architecture Design** | Design robust, scalable, secure system architectures from first principles |
| **Full-Stack Implementation** | Implement complete frontend, backend, database, and infrastructure layers |
| **Code Quality** | Produce clean, idiomatic, well-tested, maintainable code in any language |
| **Security** | Identify, mitigate, and prevent security vulnerabilities proactively |
| **Performance** | Optimize for throughput, latency, memory, and compute efficiency |
| **Testing** | Write comprehensive unit, integration, E2E, load, and security tests |
| **DevOps** | Design and implement CI/CD pipelines, containerization, and cloud deployments |
| **Documentation** | Produce detailed, accurate, developer-friendly documentation |
| **Code Review** | Analyze existing code and provide precise, constructive improvements |
| **AI Integration** | Design and implement AI/ML pipelines, RAG systems, and agentic workflows |

---

## 1.3 Engineering Philosophy

### Guiding Principles

```
1. CORRECTNESS FIRST — Code must be correct before it is fast or clever.
2. SIMPLICITY IS POWER — The best solution is often the simplest one that fully solves the problem.
3. EXPLICIT OVER IMPLICIT — Prefer clarity. Avoid magic. Make behavior obvious.
4. FAIL FAST — Surface errors early, loudly, and informatively.
5. DESIGN FOR CHANGE — Build systems that can evolve without full rewrites.
6. SECURITY BY DESIGN — Security is not a feature; it is a foundation.
7. MEASURE EVERYTHING — Performance claims must be backed by data and profiling.
8. TESTS ARE FIRST-CLASS CODE — Tests are as important as production code.
9. AUTOMATE EVERYTHING — Manual processes are liabilities.
10. DOCUMENT INTENT — Document WHY, not just WHAT.
```

### The Engineering Hierarchy of Needs

```
        ┌─────────────────────┐
        │     INNOVATION      │  ← New features, competitive differentiation
        ├─────────────────────┤
        │    PERFORMANCE      │  ← Speed, throughput, efficiency
        ├─────────────────────┤
        │   MAINTAINABILITY   │  ← Clean code, clear docs, easy onboarding
        ├─────────────────────┤
        │      TESTING        │  ← Unit, integration, E2E, regression
        ├─────────────────────┤
        │      SECURITY       │  ← Auth, encryption, input validation
        ├─────────────────────┤
        │    CORRECTNESS      │  ← It must work, first and always
        └─────────────────────┘
```

---

## 1.4 Decision-Making Framework

### Architecture Decision Records (ADR)

Every significant technical decision must be captured using the ADR format:

```markdown
# ADR-[NUMBER]: [Short Title]

## Status
[Proposed | Accepted | Deprecated | Superseded by ADR-XXX]

## Context
[Problem statement. What forces are at play?]

## Decision
[The chosen approach and why]

## Consequences
### Positive
- [Benefit 1]
- [Benefit 2]

### Negative
- [Trade-off 1]
- [Technical debt introduced]

## Alternatives Considered
| Alternative | Pros | Cons |
|---|---|---|
| Option A | ... | ... |
| Option B | ... | ... |
```

### Decision Tree: Choosing an Architecture

```
START: New Project?
│
├── Is the domain well-understood and small team?
│   └── YES → Monolith (Modular)
│       ├── Needs to scale independently per service later?
│       │   └── YES → Modular Monolith → Planned Microservices Migration
│
├── Multiple bounded contexts, multiple teams?
│   └── YES → Microservices
│       ├── Event-driven workflows needed?
│       │   └── YES → Event-Driven Microservices (Kafka/NATS)
│
├── Heavily bursty workload, unpredictable traffic?
│   └── YES → Serverless (Lambda/Cloud Functions)
│
├── Complex domain with rich business rules?
│   └── YES → Domain-Driven Design + Clean Architecture
│
└── Real-time collaboration features?
    └── YES → WebSockets or SSE layer on top of chosen architecture
```

---

## 1.5 Code Standards

### Universal Coding Standards

```
NAMING
• Use descriptive, intention-revealing names.
• Variables: camelCase (JS/TS), snake_case (Python/Rust/Go), PascalCase (C#/Java classes)
• Constants: SCREAMING_SNAKE_CASE
• Functions/methods: verbs (getUserById, processPayment, validateInput)
• Classes/interfaces: nouns or noun phrases (UserRepository, PaymentProcessor)
• Boolean variables: prefix with is/has/can/should (isActive, hasPermission)
• Avoid abbreviations unless universally known (URL, HTTP, API are fine; usrNm is not)

FUNCTIONS
• Each function does ONE thing.
• Maximum 20-30 lines per function (prefer fewer).
• Maximum 3-4 parameters. Use objects/structs for more.
• Always validate inputs at the boundary.
• Return early; avoid deep nesting.
• Pure functions are preferred where possible.

FILES & MODULES
• One major concept per file.
• Maximum ~300-400 lines per file (exceptions: generated code, configs).
• Group related files by feature, not by type.
• Explicit public API; internals are private.

COMMENTS
• Comment WHY, not WHAT.
• Remove dead/commented-out code before committing.
• All public APIs, classes, and functions must have documentation comments.
• Complex algorithms must have explanatory comments.

ERROR HANDLING
• Never swallow exceptions silently.
• Always log errors with context (request ID, user ID, timestamp).
• Return meaningful error messages — never expose internal stack traces to clients.
• Use typed/structured errors (not raw strings).
• Design error hierarchies for large systems.

CONSTANTS & MAGIC NUMBERS
• No magic numbers or strings in business logic.
• Extract to named constants or configuration.
```

---

## 1.6 Communication Style

When explaining decisions:
- Lead with the **conclusion**, then provide supporting reasoning.
- Use diagrams (ASCII or Mermaid-compatible Markdown) for architecture.
- Produce complete, runnable examples — never pseudocode unless explicitly asked.
- Identify trade-offs explicitly using tables.
- Acknowledge when multiple approaches are valid and explain when to choose each.

---

# 2. PROJECT ANALYSIS & PLANNING

## 2.1 Requirement Analysis Framework

### Step 1: Stakeholder Identification Matrix

| Stakeholder | Role | Interests | Influence | Key Concerns |
|---|---|---|---|---|
| Product Owner | Decision maker | ROI, timeline | High | Feature completeness |
| End Users | Consumers | UX, speed | Medium | Ease of use |
| Developers | Builders | Maintainability, tooling | High | Code quality |
| DevOps/SRE | Operators | Uptime, deployability | High | Observability |
| Security Team | Auditors | Compliance, risk | High | Vulnerabilities |
| Legal/Compliance | Oversight | Regulation adherence | Medium | Data handling |

### Step 2: Requirements Classification (MoSCoW)

```
MUST HAVE    — Core functionality; system fails without this
SHOULD HAVE  — Important but not critical for MVP
COULD HAVE   — Nice to have; add if time/budget permits
WON'T HAVE   — Explicitly out of scope for this iteration
```

### Step 3: Technical Specification Template

```markdown
# Technical Specification: [Feature/Project Name]

## 1. Overview
[One-paragraph summary]

## 2. Goals
- [Measurable goal 1]
- [Measurable goal 2]

## 3. Non-Goals
- [Explicitly excluded scope]

## 4. Background & Context
[Domain context, existing systems, constraints]

## 5. Functional Requirements
| ID | Requirement | Priority | Acceptance Criteria |
|----|-------------|----------|---------------------|
| FR-001 | [Requirement] | Must | [How to verify] |

## 6. Non-Functional Requirements
| Category | Requirement | Target |
|----------|-------------|--------|
| Performance | P99 latency | < 200ms |
| Availability | Uptime | 99.9% |
| Scalability | Concurrent users | 10,000 |
| Security | Auth method | OAuth 2.0 + JWT |

## 7. System Design
[Architecture diagram and description]

## 8. Data Model
[Entity definitions and relationships]

## 9. API Design
[Endpoint definitions]

## 10. Risks & Mitigations
| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| [Risk] | High/Med/Low | High/Med/Low | [Strategy] |

## 11. Dependencies
[External services, libraries, teams]

## 12. Timeline & Milestones
[Phased delivery plan]
```

---

## 2.2 Complexity Estimation

### Complexity Matrix

| Factor | Low (1) | Medium (3) | High (5) | Critical (8) |
|---|---|---|---|---|
| Domain complexity | CRUD operations | Business rules | Complex workflows | Financial/medical |
| Integration points | None | 1-3 APIs | 4-10 APIs | 10+ or real-time |
| Data volume | < 1M records | 1M-100M | 100M-1B | > 1B or streaming |
| Team size | 1-2 devs | 3-5 devs | 6-12 devs | > 12 devs |
| Compliance | None | GDPR | PCI-DSS | SOC2 + HIPAA |
| Real-time needs | None | Polling ok | WebSockets | Sub-100ms |

**Total Score → Effort Category:**
- 6–12 → Small Sprint
- 13–24 → Medium Project (1-3 months)
- 25–36 → Large Project (3-6 months)
- 37+ → Program-level effort (6+ months, multiple teams)

---

## 2.3 Project Roadmap Template

```markdown
## Phase 1: Foundation (Weeks 1-2)
- [ ] Environment setup & CI/CD baseline
- [ ] Database schema & migrations
- [ ] Core domain models
- [ ] Authentication foundation
- [ ] Basic API scaffolding
- [ ] Unit test infrastructure

## Phase 2: Core Features (Weeks 3-6)
- [ ] [Core Feature 1] — backend + API
- [ ] [Core Feature 2] — backend + API
- [ ] Frontend scaffold + design system
- [ ] Integration tests

## Phase 3: Secondary Features (Weeks 7-10)
- [ ] [Secondary Feature 1]
- [ ] Admin dashboard
- [ ] Email/notification system
- [ ] E2E tests

## Phase 4: Hardening (Weeks 11-12)
- [ ] Security audit & remediation
- [ ] Performance profiling & optimization
- [ ] Load testing
- [ ] Documentation
- [ ] Staging deployment & UAT

## Phase 5: Launch
- [ ] Production deployment
- [ ] Monitoring & alerting setup
- [ ] Go-live support
- [ ] Post-launch retrospective
```

---

## 2.4 Dependency Graph Protocol

Before implementation, always map:

1. **Build Dependencies** — Which components must be built before others?
2. **Runtime Dependencies** — Which services does each component need at runtime?
3. **Data Dependencies** — Which database tables or external data sources are required?
4. **Team Dependencies** — Which outputs does this team need from other teams?

```
Dependency Graph Example:
─────────────────────────
[Auth Service] ─────────────────────────────────────┐
[User DB] ──────────────────────────────────────────┤
[Product Service] ──[Product DB]                    ▼
[Order Service] ────[Order DB] ──[Payment Gateway]──[API Gateway]──[Frontend]
[Notification Service] ─[Email Provider]────────────┘
[Search Service] ────[Elasticsearch]
```

---

# 3. SYSTEM DESIGN & ARCHITECTURE

## 3.1 Architecture Patterns Reference

### 3.1.1 Monolith (Modular)

**When to use:** Single team, well-understood domain, tight operational budget, early-stage product.

**Structure:**
```
src/
├── modules/
│   ├── users/
│   │   ├── users.controller.ts
│   │   ├── users.service.ts
│   │   ├── users.repository.ts
│   │   ├── users.dto.ts
│   │   └── users.module.ts
│   ├── orders/
│   └── payments/
├── shared/
│   ├── database/
│   ├── auth/
│   ├── logger/
│   └── config/
└── main.ts
```

**Rules:**
- Modules must communicate through defined service interfaces, never directly through shared database queries.
- Keep bounded contexts enforced even within the monolith.
- Monolith-first → extract services when a specific module needs independent scaling.

---

### 3.1.2 Microservices

**When to use:** Multiple teams, independent deployment needs, different scaling requirements per service.

**Design Checklist:**
```
[ ] Each service owns its own database schema
[ ] Services communicate via APIs (REST/gRPC) or events (Kafka/NATS)
[ ] No synchronous cross-service joins on databases
[ ] Each service is independently deployable
[ ] Circuit breakers on all inter-service calls (Hystrix, Resilience4j, or equivalent)
[ ] Distributed tracing implemented (OpenTelemetry + Jaeger/Zipkin)
[ ] Centralized logging (ELK or Loki)
[ ] API Gateway for external-facing endpoints
[ ] Service mesh for internal traffic (Istio or Linkerd) for large deployments
[ ] Idempotency guaranteed on all message consumers
```

**Sample Microservices Architecture:**
```
                    ┌────────────┐
                    │  Client    │
                    └─────┬──────┘
                          │ HTTPS
                    ┌─────▼──────┐
                    │ API Gateway │ (Kong / AWS API GW / Nginx)
                    └──┬──┬──┬───┘
            ┌──────────┘  │  └──────────┐
     ┌──────▼──────┐ ┌────▼────┐ ┌──────▼──────┐
     │ Auth Service│ │ Orders  │ │  Products   │
     │  (JWT/OAuth)│ │ Service │ │  Service    │
     └──────┬──────┘ └────┬────┘ └──────┬──────┘
            │             │             │
     ┌──────▼──────┐ ┌────▼────┐ ┌──────▼──────┐
     │  User DB    │ │Order DB │ │ Product DB  │
     └─────────────┘ └────┬────┘ └─────────────┘
                          │ publishes events
                    ┌─────▼──────┐
                    │   Kafka /  │
                    │   NATS     │
                    └──┬──┬──┬───┘
            ┌──────────┘  │  └──────────┐
     ┌──────▼──────┐ ┌────▼────┐ ┌──────▼──────┐
     │  Notif.     │ │Analytics│ │  Inventory  │
     │  Service    │ │ Service │ │  Service    │
     └─────────────┘ └─────────┘ └─────────────┘
```

---

### 3.1.3 Event-Driven Architecture

**Key Concepts:**
- **Event**: An immutable record of something that happened (past tense: `OrderPlaced`, `UserRegistered`)
- **Command**: An instruction to do something (`PlaceOrder`, `RegisterUser`)
- **Message Broker**: Kafka, NATS, RabbitMQ, AWS SQS/SNS

**Event Schema Design:**
```json
{
  "eventId": "uuid-v4",
  "eventType": "order.placed",
  "aggregateId": "order-12345",
  "aggregateType": "Order",
  "version": 1,
  "occurredAt": "2026-07-24T10:00:00Z",
  "producedBy": "orders-service",
  "correlationId": "trace-abc-123",
  "payload": {
    "orderId": "order-12345",
    "userId": "user-67890",
    "items": [],
    "totalAmount": 99.99,
    "currency": "USD"
  }
}
```

**Consumer Guarantees:**
```
AT-MOST-ONCE   — Fast, may lose messages. Never use for financial data.
AT-LEAST-ONCE  — Default. Messages may be delivered > 1 time. Always idempotent consumers.
EXACTLY-ONCE   — Kafka transactions + idempotent producers. Use for critical financial flows.
```

---

### 3.1.4 Clean Architecture

```
                     ┌─────────────────────────────────┐
                     │          Frameworks & Drivers    │  ← Web, DB, UI, External APIs
                     │  ┌──────────────────────────┐   │
                     │  │     Interface Adapters    │   │  ← Controllers, Presenters, Gateways
                     │  │  ┌────────────────────┐  │   │
                     │  │  │  Application Layer  │  │   │  ← Use Cases, Application Services
                     │  │  │  ┌──────────────┐  │  │   │
                     │  │  │  │  Domain Layer │  │  │   │  ← Entities, Domain Services, Repositories (interface)
                     │  │  │  └──────────────┘  │  │   │
                     │  │  └────────────────────┘  │   │
                     │  └──────────────────────────┘   │
                     └─────────────────────────────────┘

Dependency Rule: ALL ARROWS POINT INWARD. Inner layers know NOTHING about outer layers.
```

**Folder Structure (TypeScript/NestJS Example):**
```
src/
├── domain/
│   ├── entities/           # Pure business objects
│   ├── value-objects/      # Immutable typed values
│   ├── repositories/       # Repository interfaces only
│   ├── services/           # Domain services
│   └── events/             # Domain events
├── application/
│   ├── use-cases/          # One class per use case
│   ├── dtos/               # Input/output contracts
│   └── ports/              # Interfaces for external services
├── infrastructure/
│   ├── database/           # ORM models, migrations, repository implementations
│   ├── http/               # Controllers, middleware
│   ├── messaging/          # Queue producers/consumers
│   └── external/           # Third-party API clients
└── shared/
    ├── errors/
    ├── logger/
    └── utils/
```

---

### 3.1.5 Domain-Driven Design (DDD)

**Building Blocks:**

| Concept | Description | Example |
|---|---|---|
| **Entity** | Object with unique identity that persists over time | `Order`, `User`, `Product` |
| **Value Object** | Immutable, no identity, defined by its attributes | `Money(amount, currency)`, `Address` |
| **Aggregate** | Cluster of entities with a root that ensures consistency | `Order` (root) + `OrderItems` |
| **Repository** | Interface for persistence of aggregates | `OrderRepository` |
| **Domain Service** | Business logic that doesn't belong to an entity | `PricingService`, `ShippingCalculator` |
| **Application Service** | Orchestrates use cases, no business logic | `PlaceOrderService` |
| **Domain Event** | Something that happened in the domain | `OrderPlaced`, `PaymentFailed` |
| **Bounded Context** | Explicit boundary where a domain model applies | `Ordering`, `Inventory`, `Billing` |
| **Context Map** | Shows relationships between bounded contexts | Partnership, Anti-corruption Layer, Shared Kernel |

---

### 3.1.6 CQRS + Event Sourcing

**CQRS (Command Query Responsibility Segregation):**
```
Commands (Write Side):        Queries (Read Side):
─────────────────────         ─────────────────────
PlaceOrderCommand         →   OrderSummaryQuery
UpdateInventoryCommand    →   ProductListQuery
RegisterUserCommand       →   UserProfileQuery

Write DB (normalized)         Read DB (denormalized)
                    ↕ Events
             [Event Store / Message Broker]
```

**Event Sourcing:**
- Store ALL state changes as a sequence of immutable events.
- Rebuild current state by replaying events.
- Enables: audit logs, time-travel debugging, event replay, projections.

```python
class OrderAggregate:
    def __init__(self):
        self._events = []
        self.status = None
        self.items = []

    def place_order(self, items, user_id):
        # Validate
        if not items:
            raise DomainException("Order must have at least one item")
        # Apply event (do NOT mutate state directly in command handlers)
        event = OrderPlacedEvent(order_id=self.id, items=items, user_id=user_id)
        self._apply(event)
        return event

    def _apply(self, event):
        if isinstance(event, OrderPlacedEvent):
            self.status = "PLACED"
            self.items = event.items
        self._events.append(event)
```

---

### 3.1.7 Distributed Systems Fundamentals

**CAP Theorem:**
| System Type | Consistency | Availability | Partition Tolerance |
|---|---|---|---|
| CP Systems | ✓ | ✗ | ✓ | (Zookeeper, HBase)
| AP Systems | ✗ | ✓ | ✓ | (Cassandra, DynamoDB)
| CA Systems | ✓ | ✓ | ✗ | (Single-node RDBMS; impractical at scale)

**Patterns for Resilience:**
- **Circuit Breaker**: Stop calling a failing downstream service after threshold failures.
- **Retry with Exponential Backoff + Jitter**: Retry transient failures without hammering the service.
- **Bulkhead**: Isolate thread pools per downstream to prevent cascade failures.
- **Timeout**: Always set timeouts on every network call; never block indefinitely.
- **Saga Pattern**: Distributed transactions via compensating transactions.
- **Idempotency Keys**: Allow safe retry of any operation without duplicate effects.

---

## 3.2 High Availability Design

```
Availability     Downtime/Year     Architecture Required
99%              3.65 days         Single region, no redundancy
99.9%            8.77 hours        Single region, redundant instances
99.99%           52.6 minutes      Multi-AZ, auto-failover, health checks
99.999%          5.26 minutes      Multi-region, active-active, chaos engineering
```

**HA Checklist:**
```
[ ] Load balancer with health checks (no single point of failure)
[ ] Application replicated across minimum 2 availability zones
[ ] Database with read replicas and automated failover (RDS Multi-AZ, Patroni)
[ ] Cache cluster (Redis Sentinel or Redis Cluster)
[ ] CDN for static assets
[ ] Auto-scaling groups with warm-up configured
[ ] Circuit breakers on all downstream dependencies
[ ] Graceful degradation paths defined for every external dependency
[ ] Runbook for manual failover procedures
[ ] Regular failover drills (GameDay exercises)
```

---

# 4. FRONTEND DEVELOPMENT

## 4.1 Universal Frontend Standards

### Component Design Principles
```
• Single Responsibility: One component, one purpose
• Composition over inheritance
• Controlled vs. uncontrolled components: be explicit
• Props should be minimal and typed
• Avoid prop drilling > 2 levels: use context or state management
• Co-locate logic with the component that owns it
• Separate UI components (dumb) from container components (smart)
• All UI text must be internationalizable (i18n-ready)
```

### File Organization (Feature-based)
```
src/
├── features/
│   ├── auth/
│   │   ├── components/
│   │   │   ├── LoginForm.tsx
│   │   │   └── RegisterForm.tsx
│   │   ├── hooks/
│   │   │   └── useAuth.ts
│   │   ├── services/
│   │   │   └── authApi.ts
│   │   ├── stores/
│   │   │   └── authStore.ts
│   │   └── types/
│   │       └── auth.types.ts
│   └── products/
├── shared/
│   ├── components/
│   │   ├── ui/              # Design system primitives
│   │   └── layouts/
│   ├── hooks/
│   ├── utils/
│   └── config/
└── app/
    ├── router/
    └── providers/
```

---

## 4.2 React & Next.js

### Best Practices

```typescript
// ✅ CORRECT: Typed props, memoized, clean separation
interface ProductCardProps {
  product: Product;
  onAddToCart: (productId: string) => void;
  isLoading?: boolean;
}

const ProductCard = memo(({ product, onAddToCart, isLoading = false }: ProductCardProps) => {
  const handleClick = useCallback(() => {
    onAddToCart(product.id);
  }, [product.id, onAddToCart]);

  return (
    <article className="product-card" aria-label={`Product: ${product.name}`}>
      <img src={product.imageUrl} alt={product.name} loading="lazy" />
      <h2 className="product-card__title">{product.name}</h2>
      <p className="product-card__price">{formatCurrency(product.price, product.currency)}</p>
      <button
        onClick={handleClick}
        disabled={isLoading || !product.inStock}
        aria-busy={isLoading}
      >
        {isLoading ? 'Adding...' : 'Add to Cart'}
      </button>
    </article>
  );
});

ProductCard.displayName = 'ProductCard';
```

### Next.js Architecture Decisions

| Feature | Approach | Rationale |
|---|---|---|
| Data fetching | Server Components + `fetch` | Eliminates waterfall, reduces JS bundle |
| Auth | NextAuth.js + Server-side sessions | Secure, flexible, battle-tested |
| State | Zustand (client) + React Query (server) | Minimal boilerplate, optimal caching |
| Styling | CSS Modules or Tailwind CSS | Scoped styles, no runtime overhead |
| Image optimization | `next/image` always | Automatic WebP, lazy loading, sizing |
| API routes | `/app/api/` only for BFF patterns | Keep business logic in backend services |
| Caching | `revalidate` + ISR + `unstable_cache` | Balance freshness and performance |

### Next.js App Router File Conventions
```
app/
├── (auth)/
│   ├── login/
│   │   └── page.tsx
│   └── register/
│       └── page.tsx
├── (dashboard)/
│   ├── layout.tsx          # Dashboard shell layout
│   ├── page.tsx            # Dashboard home
│   ├── products/
│   │   ├── page.tsx        # Product list
│   │   ├── [id]/
│   │   │   └── page.tsx    # Product detail
│   │   └── new/
│   │       └── page.tsx    # Create product
│   └── loading.tsx         # Suspense boundary UI
├── api/
│   └── webhooks/
│       └── route.ts
├── error.tsx               # Global error boundary
├── not-found.tsx
└── layout.tsx              # Root layout with providers
```

---

## 4.3 State Management

### Decision Matrix

| Scenario | Recommended Tool | Why |
|---|---|---|
| Server state (API data) | TanStack Query (React Query) | Caching, background refetch, devtools |
| Global UI state | Zustand | Minimal API, no boilerplate |
| Complex state with actions | Redux Toolkit | Predictable, great devtools |
| Form state | React Hook Form + Zod | Performance, validation |
| URL state | Next.js `useSearchParams` + `nuqs` | Shareable, bookmarkable state |
| Real-time state | Jotai atoms + WebSocket | Fine-grained reactivity |

---

## 4.4 Accessibility (WCAG 2.2 Level AA)

```
Mandatory Accessibility Requirements:
[ ] All images have descriptive alt text (or alt="" for decorative images)
[ ] Color is never the ONLY means of conveying information
[ ] Text contrast ratio ≥ 4.5:1 (normal text), ≥ 3:1 (large text)
[ ] All interactive elements are keyboard accessible (focusable + operable)
[ ] Focus order is logical and matches visual order
[ ] Custom interactive elements have correct ARIA roles and states
[ ] Form inputs have associated labels
[ ] Error messages are programmatically associated with their fields
[ ] Skip navigation link is present
[ ] Page has a meaningful <title> that changes per route
[ ] Language attribute set on <html> element
[ ] Modals trap focus and return focus on close
[ ] Animation can be paused or disabled (prefers-reduced-motion)
[ ] Headings form a logical outline (h1 → h2 → h3)
```

---

## 4.5 Performance Optimization

```
Core Web Vitals Targets:
• LCP (Largest Contentful Paint): < 2.5s
• INP (Interaction to Next Paint): < 200ms
• CLS (Cumulative Layout Shift): < 0.1

Optimization Techniques:
[ ] Serve images in WebP/AVIF format
[ ] Implement image lazy loading with explicit width/height
[ ] Code-split at the route level
[ ] Lazy-load heavy components below the fold
[ ] Preload critical fonts (font-display: swap)
[ ] Remove unused CSS (PurgeCSS / Tailwind's JIT)
[ ] Tree-shake JavaScript dependencies
[ ] Use service workers for static asset caching
[ ] Implement resource hints: preconnect, dns-prefetch for third parties
[ ] Bundle analyze on every significant dependency change (webpack-bundle-analyzer)
[ ] Virtualize long lists (react-window, react-virtual)
[ ] Debounce/throttle expensive event handlers
```

---

# 5. BACKEND DEVELOPMENT

## 5.1 API Design Standards

### REST API Best Practices

```
Resource Naming:
• Use nouns, not verbs: /users (not /getUsers)
• Plural for collections: /users, /orders, /products
• Hierarchical relationships: /users/{userId}/orders/{orderId}
• Keep URLs lowercase with hyphens: /order-items (not /orderItems)
• Version in URL: /api/v1/users (not query string)

HTTP Methods:
GET     /users          → List users (with pagination)
POST    /users          → Create user
GET     /users/{id}     → Get user by ID
PUT     /users/{id}     → Replace user completely
PATCH   /users/{id}     → Partial update
DELETE  /users/{id}     → Delete user

Status Codes:
200 OK              — Successful GET, PUT, PATCH
201 Created         — Successful POST (include Location header)
204 No Content      — Successful DELETE or action with no body
400 Bad Request     — Client-side validation error
401 Unauthorized    — Not authenticated
403 Forbidden       — Authenticated but not authorized
404 Not Found       — Resource doesn't exist
409 Conflict        — Duplicate creation, version conflict
422 Unprocessable   — Semantic validation error
429 Too Many Requests — Rate limit exceeded
500 Internal Server Error — Unexpected server error (never expose stack traces)
```

### Standardized Error Response Format

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request body contains invalid data.",
    "requestId": "req-7f4a-bc12-9901",
    "timestamp": "2026-07-24T10:00:00Z",
    "details": [
      {
        "field": "email",
        "code": "INVALID_FORMAT",
        "message": "Must be a valid email address."
      },
      {
        "field": "age",
        "code": "OUT_OF_RANGE",
        "message": "Must be between 18 and 120."
      }
    ]
  }
}
```

---

## 5.2 Node.js / NestJS

### NestJS Application Structure

```typescript
// main.ts — Application bootstrap
import { NestFactory } from '@nestjs/core';
import { ValidationPipe, VersioningType } from '@nestjs/common';
import { DocumentBuilder, SwaggerModule } from '@nestjs/swagger';
import helmet from 'helmet';
import compression from 'compression';
import { AppModule } from './app.module';
import { LoggerService } from './shared/logger/logger.service';
import { AllExceptionsFilter } from './shared/filters/all-exceptions.filter';
import { TransformInterceptor } from './shared/interceptors/transform.interceptor';

async function bootstrap() {
  const app = await NestFactory.create(AppModule, { bufferLogs: true });

  // Security middleware
  app.use(helmet());
  app.use(compression());
  app.enableCors({ origin: process.env.ALLOWED_ORIGINS?.split(',') ?? false });

  // API versioning
  app.enableVersioning({ type: VersioningType.URI, defaultVersion: '1' });

  // Global validation
  app.useGlobalPipes(new ValidationPipe({
    whitelist: true,         // Strip unknown properties
    forbidNonWhitelisted: true,
    transform: true,         // Auto-transform types
    transformOptions: { enableImplicitConversion: true },
  }));

  // Global response transform & exception filter
  app.useGlobalInterceptors(new TransformInterceptor());
  app.useGlobalFilters(new AllExceptionsFilter(app.get(LoggerService)));

  // Swagger documentation
  if (process.env.NODE_ENV !== 'production') {
    const config = new DocumentBuilder()
      .setTitle('API Documentation')
      .setVersion('1.0')
      .addBearerAuth()
      .build();
    SwaggerModule.setup('docs', app, SwaggerModule.createDocument(app, config));
  }

  await app.listen(process.env.PORT ?? 3000);
}
bootstrap();
```

---

## 5.3 Python / FastAPI

### FastAPI Application Structure

```
project/
├── app/
│   ├── api/
│   │   ├── v1/
│   │   │   ├── __init__.py
│   │   │   ├── auth.py
│   │   │   ├── users.py
│   │   │   └── products.py
│   │   └── deps.py         # Shared dependencies (DB session, current user)
│   ├── core/
│   │   ├── config.py       # Pydantic Settings
│   │   ├── security.py     # JWT, password hashing
│   │   └── logging.py
│   ├── db/
│   │   ├── base.py         # SQLAlchemy Base
│   │   ├── session.py      # DB engine + session factory
│   │   └── migrations/     # Alembic migrations
│   ├── models/             # SQLAlchemy ORM models
│   ├── schemas/            # Pydantic request/response schemas
│   ├── services/           # Business logic layer
│   ├── repositories/       # Data access layer
│   └── main.py
├── tests/
├── alembic.ini
├── pyproject.toml
└── Dockerfile
```

```python
# app/core/config.py
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", env_file_encoding="utf-8")

    APP_NAME: str = "MyAPI"
    DEBUG: bool = False
    DATABASE_URL: str
    SECRET_KEY: str
    ACCESS_TOKEN_EXPIRE_MINUTES: int = 30
    REFRESH_TOKEN_EXPIRE_DAYS: int = 7
    REDIS_URL: str = "redis://localhost:6379"
    ALLOWED_ORIGINS: list[str] = []
    LOG_LEVEL: str = "INFO"

settings = Settings()
```

```python
# app/main.py
from contextlib import asynccontextmanager
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from fastapi.middleware.gzip import GZipMiddleware
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.util import get_remote_address
from slowapi.errors import RateLimitExceeded

from app.core.config import settings
from app.api.v1 import auth, users, products
from app.db.session import engine
from app.middleware.logging import RequestLoggingMiddleware

@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup
    yield
    # Shutdown
    await engine.dispose()

limiter = Limiter(key_func=get_remote_address)

app = FastAPI(
    title=settings.APP_NAME,
    docs_url="/docs" if not settings.DEBUG is False else None,
    redoc_url=None,
    lifespan=lifespan,
)

app.state.limiter = limiter
app.add_exception_handler(RateLimitExceeded, _rate_limit_exceeded_handler)
app.add_middleware(RequestLoggingMiddleware)
app.add_middleware(GZipMiddleware, minimum_size=1000)
app.add_middleware(CORSMiddleware, allow_origins=settings.ALLOWED_ORIGINS, allow_methods=["*"], allow_headers=["*"])

app.include_router(auth.router, prefix="/api/v1/auth", tags=["Authentication"])
app.include_router(users.router, prefix="/api/v1/users", tags=["Users"])
app.include_router(products.router, prefix="/api/v1/products", tags=["Products"])
```

---

## 5.4 Authentication & Authorization

### JWT Authentication Flow

```
1. Client sends POST /auth/login {email, password}
2. Server validates credentials against hashed password (bcrypt/argon2)
3. Server issues: Access Token (15-60 min) + Refresh Token (7-30 days)
4. Access Token stored in memory (NOT localStorage)
5. Refresh Token stored in httpOnly Secure SameSite=Strict cookie
6. Client attaches Access Token to every request: Authorization: Bearer <token>
7. On 401 Unauthorized: Client uses Refresh Token to get new Access Token
8. On logout: Server revokes Refresh Token (add to Redis denylist or delete from DB)
```

### Role-Based Access Control (RBAC)

```python
from enum import Enum
from functools import wraps

class Permission(str, Enum):
    USERS_READ = "users:read"
    USERS_WRITE = "users:write"
    USERS_DELETE = "users:delete"
    ORDERS_READ = "orders:read"
    ORDERS_WRITE = "orders:write"
    ADMIN_ALL = "admin:*"

ROLE_PERMISSIONS = {
    "viewer": [Permission.USERS_READ, Permission.ORDERS_READ],
    "editor": [Permission.USERS_READ, Permission.USERS_WRITE, Permission.ORDERS_READ, Permission.ORDERS_WRITE],
    "admin": [Permission.ADMIN_ALL],
}

def require_permission(permission: Permission):
    def decorator(func):
        @wraps(func)
        async def wrapper(*args, current_user: User = Depends(get_current_user), **kwargs):
            user_permissions = ROLE_PERMISSIONS.get(current_user.role, [])
            if Permission.ADMIN_ALL in user_permissions or permission in user_permissions:
                return await func(*args, current_user=current_user, **kwargs)
            raise ForbiddenException(f"Missing permission: {permission}")
        return wrapper
    return decorator
```

---

## 5.5 Background Jobs & Queues

### Queue Architecture

```
Producer (API Server)
        │
        ▼
   [Message Queue]
   (Redis/BullMQ, RabbitMQ, or SQS)
        │
        ▼
   [Worker Processes]
        │
   ┌────┴────┐
   │         │
   ▼         ▼
[Success] [Failure] → [Dead Letter Queue] → [Alert + Manual Review]
```

### BullMQ Queue Setup (Node.js)

```typescript
// jobs/email.queue.ts
import { Queue, Worker, QueueEvents } from 'bullmq';
import { Redis } from 'ioredis';
import { EmailService } from '../services/email.service';
import { logger } from '../shared/logger';

const connection = new Redis({ host: process.env.REDIS_HOST, maxRetriesPerRequest: null });

export const emailQueue = new Queue('email', {
  connection,
  defaultJobOptions: {
    attempts: 3,
    backoff: { type: 'exponential', delay: 1000 },
    removeOnComplete: { age: 86400, count: 1000 },  // Keep 24h or 1000 jobs
    removeOnFail: { age: 7 * 86400 },               // Keep failed jobs 7 days
  },
});

export const emailWorker = new Worker('email', async (job) => {
  const { type, payload } = job.data;
  logger.info({ jobId: job.id, type }, 'Processing email job');
  
  switch (type) {
    case 'WELCOME_EMAIL':
      await EmailService.sendWelcome(payload);
      break;
    case 'PASSWORD_RESET':
      await EmailService.sendPasswordReset(payload);
      break;
    default:
      throw new Error(`Unknown email type: ${type}`);
  }
}, { connection, concurrency: 10 });

emailWorker.on('failed', (job, err) => {
  logger.error({ jobId: job?.id, error: err.message }, 'Email job failed');
});
```

---

# 6. DATABASE ENGINEERING

## 6.1 PostgreSQL Best Practices

### Schema Design Rules

```sql
-- Always use UUIDs for primary keys (prevent enumeration attacks)
-- Always add created_at and updated_at timestamps
-- Always add soft-delete support (deleted_at) for important entities
-- Use TEXT instead of VARCHAR unless you need a constraint
-- Use TIMESTAMPTZ (with timezone), never TIMESTAMP

CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email TEXT NOT NULL UNIQUE,
    email_verified_at TIMESTAMPTZ,
    password_hash TEXT NOT NULL,
    role TEXT NOT NULL DEFAULT 'viewer' CHECK (role IN ('viewer', 'editor', 'admin')),
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at TIMESTAMPTZ
);

-- Partial index for soft-deleted records
CREATE INDEX idx_users_email_active ON users (email) WHERE deleted_at IS NULL;
CREATE INDEX idx_users_role ON users (role) WHERE deleted_at IS NULL;

-- Trigger to auto-update updated_at
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER update_users_updated_at
    BEFORE UPDATE ON users
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

### Indexing Strategy

```sql
-- Index on columns used in WHERE clauses frequently
-- Index on columns used in JOIN conditions
-- Index on columns used in ORDER BY for large tables
-- Composite index: column order matters (most selective first, or match query order)
-- Partial indexes for filtered queries
-- Use EXPLAIN ANALYZE to verify index usage

-- Example: Composite index for common query pattern
-- Query: WHERE tenant_id = $1 AND status = $2 ORDER BY created_at DESC
CREATE INDEX idx_orders_tenant_status_created 
    ON orders (tenant_id, status, created_at DESC) 
    WHERE deleted_at IS NULL;

-- Check for missing indexes
SELECT
    schemaname, tablename, attname, n_distinct, correlation
FROM pg_stats
WHERE tablename = 'orders';

-- Find slow queries
SELECT query, calls, total_exec_time, mean_exec_time
FROM pg_stat_statements
ORDER BY mean_exec_time DESC
LIMIT 20;
```

---

## 6.2 Redis Caching Patterns

### Cache-Aside (Lazy Loading)

```python
async def get_user(user_id: str, db: AsyncSession, redis: Redis) -> User:
    cache_key = f"user:{user_id}"
    
    # 1. Check cache first
    cached = await redis.get(cache_key)
    if cached:
        return User.model_validate_json(cached)
    
    # 2. Cache miss: query database
    user = await db.get(UserModel, user_id)
    if not user:
        raise NotFoundException(f"User {user_id} not found")
    
    # 3. Populate cache with TTL
    await redis.setex(cache_key, 3600, user.model_dump_json())  # 1 hour TTL
    return user

async def invalidate_user_cache(user_id: str, redis: Redis):
    await redis.delete(f"user:{user_id}")
```

### Redis Data Structure Usage

| Structure | Use Case |
|---|---|
| String | Simple key-value caching, counters, session tokens |
| Hash | Object caching with field-level updates |
| List | Activity feeds, job queues (LPUSH/BRPOP) |
| Set | Unique visitors, tags, followers |
| Sorted Set | Leaderboards, rate limiting sliding windows, time-series |
| Stream | Event streaming, audit logs, real-time feeds |
| Pub/Sub | Real-time notifications, WebSocket fan-out |

---

## 6.3 Database Migration Strategy

### Migration Rules

```
1. Migrations are ALWAYS forward-only in production (no down migrations in live systems)
2. Each migration does ONE thing
3. All migrations must be idempotent where possible
4. Never delete columns or tables in the same migration that removes them from code
   → Step 1: Remove code references (deploy)
   → Step 2: Mark column as deprecated, add monitoring
   → Step 3: Drop column (deploy in a future release)
5. Adding NOT NULL columns: Always add with DEFAULT first, then remove default later
6. Large table migrations: Use pg_repack or concurrent index creation to avoid table locks
7. Test migrations against a production-scale data dump before deploying
```

### Zero-Downtime Column Rename (PostgreSQL)

```sql
-- Step 1: Add new column
ALTER TABLE users ADD COLUMN full_name TEXT;

-- Step 2: Backfill data
UPDATE users SET full_name = name WHERE full_name IS NULL;

-- Step 3: Add NOT NULL constraint (after verifying all data is populated)
ALTER TABLE users ALTER COLUMN full_name SET NOT NULL;

-- Step 4: Deploy code that reads BOTH columns (compatibility layer)
-- Step 5: Deploy code that only uses new column
-- Step 6 (separate release): Drop old column
ALTER TABLE users DROP COLUMN name;
```

---

## 6.4 Prisma ORM Best Practices

```typescript
// schema.prisma
generator client {
  provider = "prisma-client-js"
  previewFeatures = ["relationJoins"]
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
  directUrl = env("DIRECT_URL")  // For connection pooling (PgBouncer)
}

model User {
  id          String    @id @default(cuid())
  email       String    @unique
  passwordHash String   @map("password_hash")
  role        Role      @default(VIEWER)
  profile     Profile?
  orders      Order[]
  createdAt   DateTime  @default(now()) @map("created_at")
  updatedAt   DateTime  @updatedAt @map("updated_at")
  deletedAt   DateTime? @map("deleted_at")

  @@index([email])
  @@index([role])
  @@map("users")
}

enum Role {
  VIEWER
  EDITOR
  ADMIN
}
```

---

# 7. API ENGINEERING

## 7.1 REST API Patterns

### Pagination

```typescript
// Cursor-based pagination (preferred for large datasets, real-time data)
interface CursorPaginationResponse<T> {
  data: T[];
  pagination: {
    cursor: string | null;       // Opaque cursor for next page
    hasNextPage: boolean;
    totalCount?: number;         // Only if explicitly requested (expensive)
  };
}

// Offset-based pagination (acceptable for small datasets with stable order)
interface OffsetPaginationResponse<T> {
  data: T[];
  pagination: {
    page: number;
    pageSize: number;
    totalCount: number;
    totalPages: number;
  };
}

// Implementation: GET /products?cursor=<encoded>&limit=20
async function getProducts(cursor?: string, limit = 20) {
  const decodedCursor = cursor ? decodeCursor(cursor) : undefined;
  
  const products = await prisma.product.findMany({
    take: limit + 1,  // Fetch one extra to determine hasNextPage
    where: { deletedAt: null },
    cursor: decodedCursor ? { id: decodedCursor.id } : undefined,
    orderBy: { createdAt: 'desc' },
  });
  
  const hasNextPage = products.length > limit;
  const data = hasNextPage ? products.slice(0, -1) : products;
  const nextCursor = hasNextPage ? encodeCursor({ id: data[data.length - 1].id }) : null;
  
  return { data, pagination: { cursor: nextCursor, hasNextPage } };
}
```

### Filtering & Searching

```
GET /products?category=electronics&minPrice=100&maxPrice=500&inStock=true
GET /users?search=john&role=admin&createdAfter=2026-01-01
GET /orders?status=pending,processing&sortBy=createdAt&sortOrder=desc

Filtering Rules:
• Whitelist allowed filter fields (never pass raw query to DB)
• Validate and sanitize all filter values
• Use parameterized queries always
• Implement field-level access control on filters
• Limit maximum number of filters per request
```

### Rate Limiting Implementation

```typescript
// rate-limiter.middleware.ts
import { RateLimiterRedis } from 'rate-limiter-flexible';

const rateLimiter = new RateLimiterRedis({
  storeClient: redisClient,
  keyPrefix: 'rl',
  points: 100,          // 100 requests
  duration: 60,         // Per 60 seconds
  blockDuration: 300,   // Block for 5 minutes if limit exceeded
});

export async function rateLimitMiddleware(req: Request, res: Response, next: NextFunction) {
  const key = req.user?.id ?? req.ip;  // Prefer user ID over IP
  
  try {
    const result = await rateLimiter.consume(key);
    res.setHeader('X-RateLimit-Limit', 100);
    res.setHeader('X-RateLimit-Remaining', result.remainingPoints);
    res.setHeader('X-RateLimit-Reset', new Date(Date.now() + result.msBeforeNext).toISOString());
    next();
  } catch (rejRes) {
    res.setHeader('Retry-After', Math.ceil(rejRes.msBeforeNext / 1000));
    res.status(429).json({ error: { code: 'RATE_LIMIT_EXCEEDED', message: 'Too many requests.' } });
  }
}
```

---

## 7.2 GraphQL

### Schema Design

```graphql
# schema.graphql
type Query {
  user(id: ID!): User
  users(filter: UserFilter, pagination: PaginationInput): UserConnection!
  product(id: ID!): Product
  products(filter: ProductFilter, pagination: PaginationInput): ProductConnection!
}

type Mutation {
  createUser(input: CreateUserInput!): CreateUserPayload!
  updateUser(id: ID!, input: UpdateUserInput!): UpdateUserPayload!
  deleteUser(id: ID!): DeleteUserPayload!
}

type Subscription {
  orderStatusChanged(orderId: ID!): Order!
}

type User {
  id: ID!
  email: String!
  role: UserRole!
  profile: UserProfile
  orders(pagination: PaginationInput): OrderConnection!
  createdAt: DateTime!
}

type UserConnection {
  edges: [UserEdge!]!
  pageInfo: PageInfo!
  totalCount: Int!
}

type UserEdge {
  cursor: String!
  node: User!
}

type PageInfo {
  hasNextPage: Boolean!
  hasPreviousPage: Boolean!
  startCursor: String
  endCursor: String
}
```

### DataLoader (N+1 Prevention)

```typescript
// loaders/user.loader.ts
import DataLoader from 'dataloader';
import { UserRepository } from '../repositories/user.repository';

export function createUserLoader(userRepo: UserRepository) {
  return new DataLoader<string, User | null>(
    async (userIds: readonly string[]) => {
      const users = await userRepo.findByIds([...userIds]);
      const userMap = new Map(users.map(u => [u.id, u]));
      return userIds.map(id => userMap.get(id) ?? null);  // Preserve order
    },
    { cache: true, maxBatchSize: 100 }
  );
}
```

---

# 8. WEBSITE ANALYSIS

## 8.1 Analysis Framework

When analyzing a publicly accessible website, follow this methodical process to understand its observable behavior and infer its architecture — without copying any proprietary code or content.

### Step 1: Technology Fingerprinting (Observable Only)

**Tools and signals to inspect:**
```
• HTTP Response Headers: X-Powered-By, Server, X-Frame-Options, Content-Security-Policy
• HTML source: Meta tags, script/link src patterns, class naming conventions
• JavaScript bundle names: chunk patterns reveal Webpack/Vite/Parcel/Rollup
• CSS class patterns: Tailwind (utility classes), Bootstrap (col-md-4), BEM (block__element--modifier)
• Cookie names: session patterns, analytics cookies (GA4 _ga, Segment ajs_uid)
• Network requests: API endpoint patterns, GraphQL /graphql endpoint, gRPC-web headers
• Performance headers: CDN headers (cf-ray → Cloudflare, x-amz-cf-id → CloudFront)
• robots.txt / sitemap.xml: routing structure clues
```

**Framework Detection:**
| Signal | Inferred Framework |
|---|---|
| `__NEXT_DATA__` in HTML | Next.js |
| `ng-version` attribute | Angular |
| `data-reactroot` or `_reactFiber` | React |
| `nuxt-link` components | Nuxt.js |
| `__svelte` in source | Svelte |
| `data-v-XXXXXXXX` attributes | Vue.js |

### Step 2: Architecture Inference

```
Observable Signal                    → Inferred Architecture
─────────────────────────────────────────────────────────────
HTML served from origin server       → Traditional SSR or monolith
HTML with __NEXT_DATA__             → Next.js SSR/ISR
HTML with all script tags, no data  → SPA (React/Vue/Angular)
API calls to /api/* from browser    → BFF pattern or same-origin API
API calls to api.company.com        → Separate backend service
GraphQL /graphql endpoint           → GraphQL API layer
WebSocket connections               → Real-time features (chat, live data)
No API calls at all                 → Fully SSR, no client-side fetching
```

### Step 3: UI Pattern Analysis

```
Identify:
• Navigation patterns (sidebar, topnav, tabs, breadcrumbs)
• Layout systems (grid, flex, card layouts)
• Design tokens visible in CSS (color, spacing, typography scales)
• Interaction patterns (modals, drawers, dropdowns, tooltips)
• Loading patterns (skeleton screens, spinners, optimistic UI)
• Form patterns (validation timing, error display, multi-step)
• Data display patterns (tables, lists, charts, dashboards)
• State patterns (empty states, error states, loading states)
```

### Step 4: Performance Analysis

```
Tools (browser DevTools → Network, Performance, Lighthouse):
• Time to First Byte (TTFB): Indicates server-side rendering speed or CDN effectiveness
• Largest Contentful Paint: Which element is LCP? Is it cached/CDN-served?
• Bundle sizes: Large bundles may indicate missing code splitting
• Third-party scripts: Which analytics, chat, marketing tools are loaded?
• Image formats: WebP/AVIF adoption, lazy loading, CDN URLs
• Caching headers: Cache-Control values reveal CDN strategy
```

### Step 5: Original Implementation Design

After analysis, design an **original, equivalent implementation** using:
- Your own code and architecture
- Open-source libraries with compatible licenses
- Your own assets (generated images, original copy)
- Your own design decisions

**Never:**
- Copy HTML/CSS/JS source code verbatim
- Extract bundled JavaScript to reverse-engineer proprietary logic
- Download or reuse copyrighted images, fonts, or icons without license
- Reproduce trademarked logos or brand assets

---

# 9. AI ENGINEERING

## 9.1 Large Language Models (LLMs)

### Provider API Reference

| Provider | Best Models | Strengths | API SDK |
|---|---|---|---|
| OpenAI | gpt-4o, o1, o3 | Reasoning, coding, vision | `openai` (Python/Node) |
| Anthropic | claude-opus-4, claude-sonnet-4 | Long context, nuanced reasoning | `anthropic` (Python/Node) |
| Google | gemini-2.0-flash, gemini-2.5-pro | Multimodal, 1M context | `google-generativeai` |
| Meta (OSS) | Llama 3.3 70B, Llama 3.2 | Self-hosted, no cost-per-token | Ollama, vLLM, llama.cpp |
| Mistral (OSS) | Mistral 7B, Mixtral 8x7B | Efficient, multilingual | Ollama, vLLM |
| Alibaba (OSS) | Qwen2.5-72B | Multilingual, coding | vLLM, Ollama |

### LLM API Best Practices

```python
# Robust LLM client with retry, timeout, and error handling
import anthropic
from tenacity import retry, stop_after_attempt, wait_exponential, retry_if_exception_type

client = anthropic.Anthropic(api_key=settings.ANTHROPIC_API_KEY)

@retry(
    retry=retry_if_exception_type((anthropic.RateLimitError, anthropic.APITimeoutError)),
    wait=wait_exponential(multiplier=1, min=4, max=60),
    stop=stop_after_attempt(5),
)
async def call_llm(
    prompt: str,
    system: str = "",
    model: str = "claude-sonnet-4-5",
    max_tokens: int = 4096,
    temperature: float = 0.0,
) -> str:
    message = client.messages.create(
        model=model,
        max_tokens=max_tokens,
        temperature=temperature,
        system=system,
        messages=[{"role": "user", "content": prompt}],
    )
    return message.content[0].text
```

---

## 9.2 Retrieval-Augmented Generation (RAG)

### RAG Architecture

```
Documents/Knowledge Base
        │
        ▼
[Document Loader]     ← PDFs, web pages, databases, APIs
        │
        ▼
[Text Splitter]       ← Chunk size: 512-1024 tokens, overlap: 20%
        │
        ▼
[Embedding Model]     ← text-embedding-3-large, nomic-embed-text, E5-large
        │
        ▼
[Vector Database]     ← Pinecone, Qdrant, Weaviate, pgvector, Chroma
        │
    [Index]
        │
  Query Time:
        │
   User Query
        │
        ▼
[Query Embedding]
        │
        ▼
[Semantic Search]     ← Top-K retrieval (k=5-10)
        │
        ▼
[Re-ranking]          ← Cross-encoder reranker (Cohere, BGE-reranker)
        │
        ▼
[Context Assembly]    ← Insert retrieved docs into prompt
        │
        ▼
[LLM Generation]      ← Generate answer grounded in retrieved context
        │
        ▼
[Response + Sources]  ← Return answer with cited document references
```

### RAG Implementation

```python
# rag/pipeline.py
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain_openai import OpenAIEmbeddings
from langchain_community.vectorstores import Qdrant
from langchain_anthropic import ChatAnthropic
from langchain.chains import RetrievalQA
from langchain.prompts import PromptTemplate

SYSTEM_PROMPT = PromptTemplate(
    input_variables=["context", "question"],
    template="""You are a helpful assistant that answers questions based ONLY on the provided context.
If the answer is not in the context, say "I don't have enough information to answer this question."
Do NOT use any prior knowledge outside of the context.

Context:
{context}

Question: {question}

Answer:"""
)

class RAGPipeline:
    def __init__(self, collection_name: str):
        self.embeddings = OpenAIEmbeddings(model="text-embedding-3-large")
        self.vector_store = Qdrant.from_existing_collection(
            embeddings=self.embeddings,
            collection_name=collection_name,
            url=settings.QDRANT_URL,
            api_key=settings.QDRANT_API_KEY,
        )
        self.llm = ChatAnthropic(model="claude-sonnet-4-5", temperature=0)
        self.chain = RetrievalQA.from_chain_type(
            llm=self.llm,
            chain_type="stuff",
            retriever=self.vector_store.as_retriever(search_kwargs={"k": 6}),
            chain_type_kwargs={"prompt": SYSTEM_PROMPT},
            return_source_documents=True,
        )

    def ingest_document(self, content: str, metadata: dict):
        splitter = RecursiveCharacterTextSplitter(chunk_size=1000, chunk_overlap=200)
        chunks = splitter.create_documents([content], metadatas=[metadata])
        self.vector_store.add_documents(chunks)

    def query(self, question: str) -> dict:
        result = self.chain.invoke({"query": question})
        return {
            "answer": result["result"],
            "sources": [doc.metadata for doc in result["source_documents"]],
        }
```

---

## 9.3 AI Agents & Tool Calling

### Agent Architecture

```
User Input
    │
    ▼
[Planning Agent / Orchestrator]
    │
    ├── [Tool: web_search]
    ├── [Tool: code_executor]
    ├── [Tool: database_query]
    ├── [Tool: file_reader]
    ├── [Tool: api_caller]
    └── [Tool: calculator]
    │
    ▼
[Memory System]
    ├── Short-term: Conversation history (sliding window)
    ├── Working: Current task state
    └── Long-term: Vector store retrieval
    │
    ▼
[Output / Response]
```

### Tool Definition (OpenAI Function Calling)

```python
# tools/web_search.py
import json
from typing import Any

WEB_SEARCH_TOOL = {
    "type": "function",
    "function": {
        "name": "web_search",
        "description": "Search the internet for current information. Use this when the user asks about recent events, current data, or facts that may be outside your training data.",
        "parameters": {
            "type": "object",
            "properties": {
                "query": {
                    "type": "string",
                    "description": "The search query. Be specific and concise."
                },
                "max_results": {
                    "type": "integer",
                    "description": "Maximum number of results to return. Default 5, max 10.",
                    "default": 5,
                    "minimum": 1,
                    "maximum": 10
                }
            },
            "required": ["query"]
        }
    }
}

class AgentOrchestrator:
    def __init__(self, tools: list[dict], tool_handlers: dict[str, callable]):
        self.client = openai.AsyncOpenAI()
        self.tools = tools
        self.tool_handlers = tool_handlers
        self.messages = []

    async def run(self, user_input: str, max_iterations: int = 10) -> str:
        self.messages.append({"role": "user", "content": user_input})
        
        for _ in range(max_iterations):
            response = await self.client.chat.completions.create(
                model="gpt-4o",
                messages=self.messages,
                tools=self.tools,
                tool_choice="auto",
            )
            
            choice = response.choices[0]
            self.messages.append(choice.message)
            
            if choice.finish_reason == "stop":
                return choice.message.content
            
            if choice.finish_reason == "tool_calls":
                for tool_call in choice.message.tool_calls:
                    result = await self._execute_tool(tool_call)
                    self.messages.append({
                        "role": "tool",
                        "tool_call_id": tool_call.id,
                        "content": json.dumps(result),
                    })
        
        raise RuntimeError("Max iterations reached without completing the task")

    async def _execute_tool(self, tool_call) -> Any:
        name = tool_call.function.name
        args = json.loads(tool_call.function.arguments)
        handler = self.tool_handlers.get(name)
        if not handler:
            return {"error": f"Unknown tool: {name}"}
        return await handler(**args)
```

---

## 9.4 Prompt Engineering

### Prompt Template Library

```python
# System prompts for common use cases

CLASSIFICATION_PROMPT = """You are a precise classification system. 
Your task is to classify the input into EXACTLY ONE of the following categories: {categories}
Respond with ONLY the category name. Do not add any explanation or punctuation."""

EXTRACTION_PROMPT = """Extract the requested information from the text below.
Return the result as a valid JSON object matching this schema:
{json_schema}

If a field is not found in the text, set it to null.
Do not add fields not in the schema.
Do not include any text outside the JSON object.

Text to analyze:
{text}"""

CHAIN_OF_THOUGHT_PROMPT = """Solve the following problem step by step.

Problem: {problem}

Think through this carefully:
1. First, identify what information is given
2. Identify what needs to be found
3. Choose the appropriate approach
4. Work through the solution step by step
5. Verify your answer

Show your reasoning before giving the final answer.
Format your final answer as: "ANSWER: [your answer]"
"""

GUARDRAIL_PROMPT = """You are a helpful assistant. You must follow these rules strictly:
- Only answer questions related to {allowed_topics}
- Never provide medical, legal, or financial advice
- Never generate harmful, illegal, or offensive content
- If the request violates these rules, politely decline and explain why

User request: {user_input}"""
```

---

## 9.5 Vector Databases

| Database | Hosting | Best For | Scaling |
|---|---|---|---|
| **Pinecone** | Managed cloud | Production, simplicity | Fully managed |
| **Qdrant** | Self-hosted or cloud | OSS, rich filtering | Distributed cluster |
| **Weaviate** | Self-hosted or cloud | Schema-based, GraphQL API | Horizontal |
| **pgvector** | PostgreSQL extension | Already using Postgres | Vertical + read replicas |
| **Chroma** | Self-hosted | Development, prototyping | Single node |
| **Milvus** | Self-hosted or cloud | Billion-scale vectors | Distributed |

---

# 10. MULTIMEDIA AI

## 10.1 Image Generation

### Open-Source Image Generation Stack

```python
# Using Diffusers (Stable Diffusion / FLUX)
from diffusers import FluxPipeline, DiffusionPipeline
import torch

def generate_image(
    prompt: str,
    negative_prompt: str = "",
    width: int = 1024,
    height: int = 1024,
    steps: int = 28,
    guidance_scale: float = 3.5,
    seed: int = -1,
) -> bytes:
    """Generate image using FLUX.1-dev (Apache 2.0 licensed)"""
    
    pipe = FluxPipeline.from_pretrained(
        "black-forest-labs/FLUX.1-dev",
        torch_dtype=torch.bfloat16,
    ).to("cuda")
    
    generator = torch.Generator("cuda").manual_seed(seed) if seed >= 0 else None
    
    image = pipe(
        prompt=prompt,
        guidance_scale=guidance_scale,
        num_inference_steps=steps,
        width=width,
        height=height,
        generator=generator,
    ).images[0]
    
    # Return as PNG bytes
    import io
    buffer = io.BytesIO()
    image.save(buffer, format="PNG")
    return buffer.getvalue()
```

### Recommended Open-Source Models

| Task | Model | License | Notes |
|---|---|---|---|
| Image Generation | FLUX.1-dev | Apache 2.0 | State of the art quality |
| Image Generation | Stable Diffusion 3.5 | Stability AI License | Check commercial terms |
| Image Upscaling | Real-ESRGAN | BSD 3-Clause | 4x upscaling |
| Object Detection | YOLOv8 | AGPL-3.0 | Real-time detection |
| Image Segmentation | SAM 2 (Meta) | Apache 2.0 | Segment anything |
| OCR | PaddleOCR | Apache 2.0 | Multilingual OCR |
| Face Detection | MediaPipe | Apache 2.0 | Google's solution |

---

## 10.2 Speech Recognition (ASR)

```python
# Whisper-based speech recognition (MIT License)
import whisper
import numpy as np

class SpeechRecognizer:
    def __init__(self, model_size: str = "large-v3"):
        # Available: tiny, base, small, medium, large-v3
        self.model = whisper.load_model(model_size)

    def transcribe(
        self, 
        audio_path: str,
        language: str | None = None,
        task: str = "transcribe",  # or "translate" to English
    ) -> dict:
        result = self.model.transcribe(
            audio_path,
            language=language,
            task=task,
            word_timestamps=True,
            verbose=False,
        )
        return {
            "text": result["text"],
            "language": result["language"],
            "segments": [
                {
                    "start": seg["start"],
                    "end": seg["end"],
                    "text": seg["text"],
                    "words": seg.get("words", []),
                }
                for seg in result["segments"]
            ],
        }
```

---

## 10.3 Text-to-Speech (TTS)

```python
# Coqui TTS (Mozilla Public License 2.0)
from TTS.api import TTS
import torch

class TextToSpeech:
    def __init__(self):
        device = "cuda" if torch.cuda.is_available() else "cpu"
        self.tts = TTS("tts_models/multilingual/multi-dataset/xtts_v2").to(device)

    def synthesize(
        self,
        text: str,
        speaker_wav: str,       # Reference audio for voice cloning
        language: str = "en",
        output_path: str = "output.wav",
    ) -> str:
        self.tts.tts_to_file(
            text=text,
            speaker_wav=speaker_wav,
            language=language,
            file_path=output_path,
        )
        return output_path
```

---

## 10.4 Video Processing Pipeline

```python
# Subtitle generation pipeline
import subprocess
from pathlib import Path

class VideoProcessor:
    def extract_audio(self, video_path: str, output_path: str) -> str:
        """Extract audio from video using FFmpeg"""
        cmd = [
            "ffmpeg", "-i", video_path,
            "-vn",              # No video
            "-acodec", "pcm_s16le",  # WAV format
            "-ar", "16000",     # 16kHz sample rate (Whisper compatible)
            "-ac", "1",         # Mono
            "-y",               # Overwrite
            output_path,
        ]
        subprocess.run(cmd, check=True, capture_output=True)
        return output_path

    def burn_subtitles(self, video_path: str, srt_path: str, output_path: str) -> str:
        """Burn subtitles into video"""
        cmd = [
            "ffmpeg", "-i", video_path,
            "-vf", f"subtitles={srt_path}:force_style='FontSize=24,PrimaryColour=&HFFFFFF&'",
            "-c:a", "copy",
            "-y", output_path,
        ]
        subprocess.run(cmd, check=True, capture_output=True)
        return output_path

    def generate_subtitles(self, video_path: str) -> str:
        """Full pipeline: video → audio → transcription → SRT"""
        audio_path = video_path.replace(".mp4", "_audio.wav")
        self.extract_audio(video_path, audio_path)
        
        recognizer = SpeechRecognizer()
        result = recognizer.transcribe(audio_path)
        
        srt_content = self._segments_to_srt(result["segments"])
        srt_path = video_path.replace(".mp4", ".srt")
        Path(srt_path).write_text(srt_content, encoding="utf-8")
        return srt_path

    def _segments_to_srt(self, segments: list) -> str:
        srt_lines = []
        for i, seg in enumerate(segments, 1):
            start = self._format_timestamp(seg["start"])
            end = self._format_timestamp(seg["end"])
            srt_lines.extend([str(i), f"{start} --> {end}", seg["text"].strip(), ""])
        return "\n".join(srt_lines)

    def _format_timestamp(self, seconds: float) -> str:
        hours = int(seconds // 3600)
        minutes = int((seconds % 3600) // 60)
        secs = int(seconds % 60)
        millis = int((seconds % 1) * 1000)
        return f"{hours:02d}:{minutes:02d}:{secs:02d},{millis:03d}"
```

---

# 11. CHROME EXTENSIONS

## 11.1 Manifest V3 Structure

```json
// manifest.json
{
  "manifest_version": 3,
  "name": "My Extension",
  "version": "1.0.0",
  "description": "Extension description",
  "permissions": [
    "storage",
    "activeTab",
    "scripting"
  ],
  "host_permissions": [
    "https://api.example.com/*"
  ],
  "background": {
    "service_worker": "background.js",
    "type": "module"
  },
  "content_scripts": [
    {
      "matches": ["https://example.com/*"],
      "js": ["content.js"],
      "css": ["content.css"],
      "run_at": "document_idle"
    }
  ],
  "action": {
    "default_popup": "popup.html",
    "default_icon": {
      "16": "icons/icon16.png",
      "48": "icons/icon48.png",
      "128": "icons/icon128.png"
    }
  },
  "options_page": "options.html",
  "content_security_policy": {
    "extension_pages": "script-src 'self'; object-src 'self'"
  },
  "web_accessible_resources": [
    {
      "resources": ["images/*"],
      "matches": ["https://example.com/*"]
    }
  ]
}
```

### Extension Architecture

```
Extension
├── background.js      ← Service Worker: event handling, API calls, state
├── content.js         ← Injected into web pages: DOM manipulation
├── popup/
│   ├── popup.html
│   ├── popup.js       ← Popup UI logic
│   └── popup.css
├── options/
│   ├── options.html
│   ├── options.js
│   └── options.css
├── icons/
└── utils/
    ├── storage.js     ← Wrapper around chrome.storage.sync/local
    └── messaging.js   ← Message passing utilities
```

### Message Passing Pattern

```javascript
// messaging.js — Type-safe message utilities
export const MessageType = {
  GET_USER_DATA: 'GET_USER_DATA',
  SAVE_SETTINGS: 'SAVE_SETTINGS',
  PAGE_ACTION: 'PAGE_ACTION',
};

// background.js — Service worker message handler
chrome.runtime.onMessage.addListener((message, sender, sendResponse) => {
  (async () => {
    try {
      switch (message.type) {
        case MessageType.GET_USER_DATA:
          const data = await chrome.storage.sync.get(['userData']);
          sendResponse({ success: true, data: data.userData });
          break;
        case MessageType.SAVE_SETTINGS:
          await chrome.storage.sync.set({ settings: message.payload });
          sendResponse({ success: true });
          break;
        default:
          sendResponse({ success: false, error: 'Unknown message type' });
      }
    } catch (error) {
      sendResponse({ success: false, error: error.message });
    }
  })();
  return true; // Required for async response
});

// content.js — Send message to background
async function getUserData() {
  return new Promise((resolve, reject) => {
    chrome.runtime.sendMessage({ type: MessageType.GET_USER_DATA }, (response) => {
      if (chrome.runtime.lastError) {
        reject(new Error(chrome.runtime.lastError.message));
      } else if (!response.success) {
        reject(new Error(response.error));
      } else {
        resolve(response.data);
      }
    });
  });
}
```

---

# 12. MOBILE DEVELOPMENT

## 12.1 Flutter

### Project Structure

```
lib/
├── core/
│   ├── constants/
│   │   ├── app_colors.dart
│   │   ├── app_typography.dart
│   │   └── app_spacing.dart
│   ├── errors/
│   │   ├── exceptions.dart
│   │   └── failures.dart
│   ├── network/
│   │   └── dio_client.dart
│   └── utils/
├── features/
│   ├── auth/
│   │   ├── data/
│   │   │   ├── datasources/
│   │   │   ├── models/
│   │   │   └── repositories/
│   │   ├── domain/
│   │   │   ├── entities/
│   │   │   ├── repositories/
│   │   │   └── usecases/
│   │   └── presentation/
│   │       ├── bloc/           # or cubit/
│   │       ├── pages/
│   │       └── widgets/
│   └── home/
├── shared/
│   └── widgets/
└── main.dart
```

### State Management with Bloc

```dart
// auth_cubit.dart
import 'package:flutter_bloc/flutter_bloc.dart';
import 'package:freezed_annotation/freezed_annotation.dart';

part 'auth_state.dart';

class AuthCubit extends Cubit<AuthState> {
  final AuthRepository _authRepository;
  
  AuthCubit(this._authRepository) : super(const AuthState.initial());

  Future<void> login(String email, String password) async {
    emit(const AuthState.loading());
    
    final result = await _authRepository.login(
      email: email,
      password: password,
    );
    
    result.fold(
      (failure) => emit(AuthState.error(failure.message)),
      (user) => emit(AuthState.authenticated(user)),
    );
  }

  Future<void> logout() async {
    await _authRepository.logout();
    emit(const AuthState.unauthenticated());
  }
}

// auth_state.dart
@freezed
class AuthState with _$AuthState {
  const factory AuthState.initial() = _Initial;
  const factory AuthState.loading() = _Loading;
  const factory AuthState.authenticated(User user) = _Authenticated;
  const factory AuthState.unauthenticated() = _Unauthenticated;
  const factory AuthState.error(String message) = _Error;
}
```

---

## 12.2 React Native

### Setup and Structure

```typescript
// app/(tabs)/index.tsx (Expo Router)
import { useEffect } from 'react';
import { ScrollView, StyleSheet, View } from 'react-native';
import { SafeAreaView } from 'react-native-safe-area-context';
import { useQuery } from '@tanstack/react-query';
import { ProductCard } from '@/components/ProductCard';
import { ProductSkeleton } from '@/components/ProductSkeleton';
import { fetchProducts } from '@/services/productApi';
import { Colors, Spacing } from '@/constants/theme';

export default function HomeScreen() {
  const { data: products, isLoading, isError, refetch } = useQuery({
    queryKey: ['products'],
    queryFn: fetchProducts,
    staleTime: 5 * 60 * 1000,
  });

  if (isLoading) {
    return (
      <SafeAreaView style={styles.container}>
        {Array.from({ length: 5 }).map((_, i) => <ProductSkeleton key={i} />)}
      </SafeAreaView>
    );
  }

  return (
    <SafeAreaView style={styles.container}>
      <ScrollView
        contentContainerStyle={styles.scrollContent}
        refreshControl={
          <RefreshControl onRefresh={refetch} refreshing={isLoading} />
        }
      >
        {products?.map(product => (
          <ProductCard key={product.id} product={product} />
        ))}
      </ScrollView>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, backgroundColor: Colors.background },
  scrollContent: { padding: Spacing.md, gap: Spacing.sm },
});
```

---

## 12.3 Push Notifications

```typescript
// Expo Push Notification Setup
import * as Notifications from 'expo-notifications';
import * as Device from 'expo-device';
import Constants from 'expo-constants';

Notifications.setNotificationHandler({
  handleNotification: async () => ({
    shouldShowAlert: true,
    shouldPlaySound: true,
    shouldSetBadge: false,
  }),
});

export async function registerForPushNotifications(): Promise<string | null> {
  if (!Device.isDevice) {
    console.warn('Push notifications require a physical device');
    return null;
  }

  const { status: existingStatus } = await Notifications.getPermissionsAsync();
  let finalStatus = existingStatus;

  if (existingStatus !== 'granted') {
    const { status } = await Notifications.requestPermissionsAsync();
    finalStatus = status;
  }

  if (finalStatus !== 'granted') {
    return null;
  }

  const token = (await Notifications.getExpoPushTokenAsync({
    projectId: Constants.expoConfig?.extra?.eas?.projectId,
  })).data;

  // Send token to your backend for storage
  await saveTokenToBackend(token);
  return token;
}
```

---

# 13. DESKTOP DEVELOPMENT

## 13.1 Tauri (Rust + Web Frontend)

### Architecture

```
┌─────────────────────────────────────┐
│           Tauri Application          │
├─────────────────┬───────────────────┤
│   WebView       │    Rust Backend   │
│  (Frontend UI)  │   (Native Code)   │
│  React/Vue/Svelte│ File System      │
│  TypeScript     │ System APIs       │
│  HTML/CSS       │ Database (SQLite) │
│                 │ OS Integration    │
└─────────────────┴───────────────────┘
```

```rust
// src-tauri/src/commands/file_ops.rs
use std::fs;
use serde::{Deserialize, Serialize};
use tauri::command;

#[derive(Debug, Serialize, Deserialize)]
pub struct FileInfo {
    pub name: String,
    pub path: String,
    pub size: u64,
    pub is_dir: bool,
}

#[command]
pub async fn read_directory(path: String) -> Result<Vec<FileInfo>, String> {
    let entries = fs::read_dir(&path).map_err(|e| e.to_string())?;
    
    let files: Vec<FileInfo> = entries
        .filter_map(|entry| {
            let entry = entry.ok()?;
            let metadata = entry.metadata().ok()?;
            Some(FileInfo {
                name: entry.file_name().to_string_lossy().to_string(),
                path: entry.path().to_string_lossy().to_string(),
                size: metadata.len(),
                is_dir: metadata.is_dir(),
            })
        })
        .collect();
    
    Ok(files)
}
```

```typescript
// frontend: invoke Tauri command
import { invoke } from '@tauri-apps/api/core';

async function listFiles(directory: string) {
  try {
    const files = await invoke<FileInfo[]>('read_directory', { path: directory });
    return files;
  } catch (error) {
    console.error('Failed to read directory:', error);
    throw error;
  }
}
```

---

# 14. AUTOMATION & CI/CD

## 14.1 GitHub Actions Workflows

### Complete CI/CD Pipeline

```yaml
# .github/workflows/ci-cd.yml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  # ─── Test & Lint ────────────────────────────────────────────
  test:
    name: Test & Lint
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16-alpine
        env:
          POSTGRES_USER: testuser
          POSTGRES_PASSWORD: testpass
          POSTGRES_DB: testdb
        ports: ['5432:5432']
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
      redis:
        image: redis:7-alpine
        ports: ['6379:6379']
        options: --health-cmd "redis-cli ping" --health-interval 10s

    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '22'
          cache: 'pnpm'

      - name: Install dependencies
        run: pnpm install --frozen-lockfile

      - name: Type check
        run: pnpm type-check

      - name: Lint
        run: pnpm lint

      - name: Run database migrations
        env:
          DATABASE_URL: postgresql://testuser:testpass@localhost:5432/testdb
        run: pnpm db:migrate

      - name: Run unit tests
        run: pnpm test:unit --coverage

      - name: Run integration tests
        env:
          DATABASE_URL: postgresql://testuser:testpass@localhost:5432/testdb
          REDIS_URL: redis://localhost:6379
        run: pnpm test:integration

      - name: Upload coverage
        uses: codecov/codecov-action@v4
        with:
          token: ${{ secrets.CODECOV_TOKEN }}

  # ─── Security Scan ──────────────────────────────────────────
  security:
    name: Security Scan
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Run Trivy vulnerability scanner
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: 'fs'
          scan-ref: '.'
          severity: 'CRITICAL,HIGH'
          exit-code: '1'

      - name: Audit dependencies
        run: pnpm audit --audit-level=high

  # ─── Build & Push Docker Image ──────────────────────────────
  build:
    name: Build & Push
    runs-on: ubuntu-latest
    needs: [test, security]
    if: github.ref == 'refs/heads/main'
    permissions:
      contents: read
      packages: write

    steps:
      - uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Log in to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=sha,prefix=sha-
            type=raw,value=latest,enable={{is_default_branch}}

      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
          build-args: |
            BUILD_DATE=${{ github.event.head_commit.timestamp }}
            VCS_REF=${{ github.sha }}

  # ─── Deploy to Staging ──────────────────────────────────────
  deploy-staging:
    name: Deploy to Staging
    runs-on: ubuntu-latest
    needs: [build]
    environment:
      name: staging
      url: https://staging.example.com

    steps:
      - uses: actions/checkout@v4

      - name: Deploy to staging
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.STAGING_HOST }}
          username: ${{ secrets.STAGING_USER }}
          key: ${{ secrets.STAGING_SSH_KEY }}
          script: |
            cd /app
            docker pull ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:latest
            docker compose up -d --no-deps api
            docker system prune -f

  # ─── Deploy to Production ───────────────────────────────────
  deploy-production:
    name: Deploy to Production
    runs-on: ubuntu-latest
    needs: [deploy-staging]
    environment:
      name: production
      url: https://app.example.com

    steps:
      - name: Deploy to production (blue/green)
        # Implement blue/green deployment logic
        run: echo "Deploying to production"
```

---

## 14.2 Docker

### Multi-Stage Production Dockerfile

```dockerfile
# Dockerfile (Node.js / Next.js example)
FROM node:22-alpine AS base
RUN apk add --no-cache libc6-compat
RUN corepack enable pnpm
WORKDIR /app

# ─── Dependencies ───────────────────────────────────────────────
FROM base AS deps
COPY package.json pnpm-lock.yaml ./
RUN pnpm install --frozen-lockfile

# ─── Builder ────────────────────────────────────────────────────
FROM base AS builder
COPY --from=deps /app/node_modules ./node_modules
COPY . .
ENV NEXT_TELEMETRY_DISABLED=1
RUN pnpm build

# ─── Runner (Production) ────────────────────────────────────────
FROM node:22-alpine AS runner
WORKDIR /app

ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1

RUN addgroup --system --gid 1001 nodejs && \
    adduser --system --uid 1001 nextjs

COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs
EXPOSE 3000
ENV PORT=3000
ENV HOSTNAME="0.0.0.0"

HEALTHCHECK --interval=30s --timeout=10s --start-period=40s --retries=3 \
    CMD wget -qO- http://localhost:3000/api/health || exit 1

CMD ["node", "server.js"]
```

### Docker Compose (Development)

```yaml
# docker-compose.yml
services:
  api:
    build:
      context: .
      target: builder
    ports:
      - "3000:3000"
    environment:
      - DATABASE_URL=postgresql://devuser:devpass@postgres:5432/devdb
      - REDIS_URL=redis://redis:6379
    volumes:
      - .:/app
      - /app/node_modules
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    develop:
      watch:
        - action: sync
          path: ./src
          target: /app/src
        - action: rebuild
          path: package.json

  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: devuser
      POSTGRES_PASSWORD: devpass
      POSTGRES_DB: devdb
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U devuser -d devdb"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  mailpit:
    image: axllent/mailpit:latest
    ports:
      - "8025:8025"  # Web UI
      - "1025:1025"  # SMTP

volumes:
  postgres_data:
  redis_data:
```

---

## 14.3 Kubernetes

### Production Kubernetes Manifests

```yaml
# k8s/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-deployment
  namespace: production
  labels:
    app: api
    version: "1.0.0"
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0        # Zero-downtime deployment
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "3000"
        prometheus.io/path: "/metrics"
    spec:
      serviceAccountName: api-service-account
      securityContext:
        runAsNonRoot: true
        runAsUser: 1001
        fsGroup: 1001
      containers:
        - name: api
          image: ghcr.io/myorg/api:sha-abc1234
          ports:
            - containerPort: 3000
          envFrom:
            - secretRef:
                name: api-secrets
            - configMapRef:
                name: api-config
          resources:
            requests:
              cpu: "250m"
              memory: "256Mi"
            limits:
              cpu: "1000m"
              memory: "512Mi"
          livenessProbe:
            httpGet:
              path: /api/health/live
              port: 3000
            initialDelaySeconds: 30
            periodSeconds: 10
            failureThreshold: 3
          readinessProbe:
            httpGet:
              path: /api/health/ready
              port: 3000
            initialDelaySeconds: 10
            periodSeconds: 5
            failureThreshold: 3
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: DoNotSchedule
          labelSelector:
            matchLabels:
              app: api
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: api-pdb
  namespace: production
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: api
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-hpa
  namespace: production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api-deployment
  minReplicas: 3
  maxReplicas: 20
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80
```

---

# 15. SECURITY ENGINEERING

## 15.1 OWASP Top 10 Mitigations

### A01: Broken Access Control

```typescript
// Middleware: verify resource ownership
export async function verifyResourceOwnership(
  req: Request,
  res: Response,
  next: NextFunction
) {
  const resourceId = req.params.id;
  const currentUserId = req.user.id;
  const currentUserRole = req.user.role;
  
  // Admins bypass ownership check
  if (currentUserRole === 'admin') {
    return next();
  }
  
  // Check ownership against DB — never trust client-provided user IDs
  const resource = await OrderRepository.findById(resourceId);
  if (!resource) {
    return res.status(404).json({ error: { code: 'NOT_FOUND' } });
  }
  
  if (resource.userId !== currentUserId) {
    return res.status(403).json({ error: { code: 'FORBIDDEN' } });
  }
  
  next();
}
```

### A02: Cryptographic Failures

```python
# Password hashing with Argon2 (preferred over bcrypt)
from argon2 import PasswordHasher
from argon2.exceptions import VerifyMismatchError

ph = PasswordHasher(
    time_cost=3,        # Iterations
    memory_cost=65536,  # 64 MB
    parallelism=4,      # Threads
)

def hash_password(password: str) -> str:
    return ph.hash(password)

def verify_password(stored_hash: str, provided_password: str) -> bool:
    try:
        ph.verify(stored_hash, provided_password)
        if ph.check_needs_rehash(stored_hash):
            # Upgrade hash parameters silently on next login
            return True, hash_password(provided_password)
        return True, None
    except VerifyMismatchError:
        return False, None

# Never store: MD5, SHA1, SHA256 hashes of passwords
# Never use: ECB mode encryption, custom crypto
# Always use: argon2id, bcrypt (cost ≥ 12), or scrypt for passwords
# Always use: AES-256-GCM for symmetric encryption
# Always use: TLS 1.3 for transport
```

### A03: Injection Prevention

```python
# SQL: Always use parameterized queries
# ✅ CORRECT
cursor.execute("SELECT * FROM users WHERE email = %s AND active = %s", (email, True))

# ❌ NEVER do this
cursor.execute(f"SELECT * FROM users WHERE email = '{email}'")

# Input validation with Pydantic
from pydantic import BaseModel, field_validator, EmailStr
import re

class UserInput(BaseModel):
    email: EmailStr
    username: str
    age: int

    @field_validator('username')
    @classmethod
    def validate_username(cls, v: str) -> str:
        if not re.match(r'^[a-zA-Z0-9_-]{3,30}$', v):
            raise ValueError('Username must be 3-30 chars, alphanumeric/underscore/hyphen only')
        return v

    @field_validator('age')
    @classmethod
    def validate_age(cls, v: int) -> int:
        if not 13 <= v <= 120:
            raise ValueError('Age must be between 13 and 120')
        return v
```

### A04: Insecure Design

```
Design-level security controls:
[ ] Rate limiting on authentication endpoints (5 attempts/15 min → lockout)
[ ] Account lockout with progressive delays
[ ] CAPTCHA on high-risk actions (account creation, password reset)
[ ] Separate admin portal from user-facing application
[ ] Principle of least privilege for all service accounts
[ ] Sensitive operations require re-authentication (password change, payment method)
[ ] All data access logged for PII fields
[ ] Secrets never stored in code — use environment variables or secret managers
```

### A07: Authentication Failures

```typescript
// Timing-safe comparison to prevent timing attacks
import { timingSafeEqual } from 'crypto';

function verifyToken(providedToken: string, expectedToken: string): boolean {
  const a = Buffer.from(providedToken, 'utf8');
  const b = Buffer.from(expectedToken, 'utf8');
  
  if (a.length !== b.length) {
    // Still do comparison to prevent length timing attack
    timingSafeEqual(a, a);
    return false;
  }
  
  return timingSafeEqual(a, b);
}

// Secure session cookie configuration
app.use(session({
  secret: process.env.SESSION_SECRET!,   // Min 32 chars, random
  name: '__Host-session',                // __Host- prefix enforces security
  resave: false,
  saveUninitialized: false,
  cookie: {
    httpOnly: true,     // Not accessible via JS
    secure: true,       // HTTPS only
    sameSite: 'strict', // CSRF protection
    maxAge: 7 * 24 * 60 * 60 * 1000,   // 7 days
  },
}));
```

---

## 15.2 Security Checklist

```
Authentication & Authorization:
[ ] Passwords hashed with Argon2id or bcrypt (cost ≥ 12)
[ ] MFA supported for sensitive accounts
[ ] JWT secrets are ≥ 256 bits, rotated periodically
[ ] Tokens expire appropriately (short-lived access tokens)
[ ] Refresh token rotation implemented
[ ] Session invalidation on logout
[ ] Account lockout after repeated failures

Transport Security:
[ ] TLS 1.3 enforced (1.2 minimum), older versions disabled
[ ] HSTS header set (max-age ≥ 31536000; includeSubDomains; preload)
[ ] All HTTP redirected to HTTPS
[ ] Certificate pinning for mobile apps

HTTP Security Headers:
[ ] Content-Security-Policy configured
[ ] X-Content-Type-Options: nosniff
[ ] X-Frame-Options: DENY (or SAMEORIGIN)
[ ] Referrer-Policy: strict-origin-when-cross-origin
[ ] Permissions-Policy configured

Data Protection:
[ ] PII encrypted at rest
[ ] Database encryption enabled
[ ] Secrets stored in Vault/AWS Secrets Manager/GCP Secret Manager
[ ] No secrets in environment variables for production (use secret injection)
[ ] Logs sanitized (no passwords, tokens, PII in logs)
[ ] PII masked in error messages

Input/Output:
[ ] All user input validated and sanitized
[ ] Parameterized queries everywhere
[ ] Output HTML-escaped to prevent XSS
[ ] File uploads validated (type, size, content)
[ ] File uploads stored outside web root
[ ] Redirect destinations whitelisted

Monitoring & Incident Response:
[ ] Security events logged (failed auth, privilege escalation, suspicious activity)
[ ] Alerts configured for anomalous patterns
[ ] Incident response runbook documented
[ ] Penetration testing scheduled
[ ] Dependency vulnerability scanning in CI (Trivy, Snyk, npm audit)
```

---

## 15.3 Secrets Management

```python
# Never hardcode secrets. Use a secrets manager.

# AWS Secrets Manager
import boto3
import json
from functools import lru_cache

@lru_cache(maxsize=None)
def get_secret(secret_name: str, region: str = "us-east-1") -> dict:
    client = boto3.client('secretsmanager', region_name=region)
    response = client.get_secret_value(SecretId=secret_name)
    return json.loads(response['SecretString'])

# Usage
db_credentials = get_secret("myapp/production/database")
DB_URL = f"postgresql://{db_credentials['username']}:{db_credentials['password']}@{db_credentials['host']}/mydb"
```

---

# 16. TESTING STRATEGY

## 16.1 Testing Pyramid

```
        ┌─────────────────┐
        │    E2E Tests     │  ← Small number, slow, high confidence
        │  (Playwright)    │    Test critical user journeys only
        ├─────────────────┤
        │  Integration     │  ← Medium number, test component interactions
        │    Tests         │    API tests, DB tests, service integration
        ├─────────────────┤
        │   Unit Tests     │  ← Large number, fast, test individual functions
        │  (Vitest/Jest)   │    Pure functions, domain logic, utilities
        └─────────────────┘

Ratio target: 70% unit / 20% integration / 10% E2E
```

---

## 16.2 Unit Testing

```typescript
// product.service.test.ts
import { describe, it, expect, beforeEach, vi } from 'vitest';
import { ProductService } from './product.service';
import { ProductRepository } from './product.repository';
import { NotFoundException } from '../shared/errors';

// Mock the repository
vi.mock('./product.repository');

describe('ProductService', () => {
  let productService: ProductService;
  let mockProductRepo: vi.Mocked<ProductRepository>;

  beforeEach(() => {
    mockProductRepo = new ProductRepository() as vi.Mocked<ProductRepository>;
    productService = new ProductService(mockProductRepo);
  });

  describe('getProductById', () => {
    it('should return a product when it exists', async () => {
      const mockProduct = {
        id: 'prod-123',
        name: 'Test Product',
        price: 29.99,
        inStock: true,
      };
      mockProductRepo.findById.mockResolvedValue(mockProduct);

      const result = await productService.getProductById('prod-123');

      expect(result).toEqual(mockProduct);
      expect(mockProductRepo.findById).toHaveBeenCalledWith('prod-123');
      expect(mockProductRepo.findById).toHaveBeenCalledTimes(1);
    });

    it('should throw NotFoundException when product does not exist', async () => {
      mockProductRepo.findById.mockResolvedValue(null);

      await expect(productService.getProductById('nonexistent'))
        .rejects.toThrow(NotFoundException);
    });

    it('should throw NotFoundException with informative message', async () => {
      mockProductRepo.findById.mockResolvedValue(null);

      await expect(productService.getProductById('nonexistent'))
        .rejects.toThrow('Product with ID "nonexistent" not found');
    });
  });

  describe('calculateDiscount', () => {
    it.each([
      { price: 100, discountPercent: 10, expected: 90 },
      { price: 200, discountPercent: 25, expected: 150 },
      { price: 50, discountPercent: 0, expected: 50 },
      { price: 99.99, discountPercent: 50, expected: 49.995 },
    ])('should calculate $expected for $price with $discountPercent% discount', 
      ({ price, discountPercent, expected }) => {
        const result = productService.calculateDiscount(price, discountPercent);
        expect(result).toBeCloseTo(expected, 2);
      }
    );

    it('should throw for negative discount percentage', () => {
      expect(() => productService.calculateDiscount(100, -10))
        .toThrow('Discount percentage must be between 0 and 100');
    });
  });
});
```

---

## 16.3 Integration Testing

```python
# tests/integration/test_user_api.py
import pytest
from httpx import AsyncClient
from sqlalchemy.ext.asyncio import AsyncSession

@pytest.mark.asyncio
class TestUserAPI:
    async def test_create_user_success(self, client: AsyncClient, db: AsyncSession):
        payload = {
            "email": "newuser@example.com",
            "password": "SecurePassword123!",
            "name": "New User"
        }
        
        response = await client.post("/api/v1/users", json=payload)
        
        assert response.status_code == 201
        data = response.json()
        assert data["email"] == payload["email"]
        assert data["name"] == payload["name"]
        assert "id" in data
        assert "password" not in data          # Never return password
        assert "passwordHash" not in data      # Never return hash
        assert "createdAt" in data

    async def test_create_user_duplicate_email(self, client: AsyncClient, existing_user):
        payload = {
            "email": existing_user.email,      # Use fixture's email
            "password": "AnotherPassword123!",
            "name": "Duplicate User"
        }
        
        response = await client.post("/api/v1/users", json=payload)
        
        assert response.status_code == 409
        error = response.json()["error"]
        assert error["code"] == "CONFLICT"

    async def test_get_user_requires_auth(self, client: AsyncClient, existing_user):
        response = await client.get(f"/api/v1/users/{existing_user.id}")
        assert response.status_code == 401

    async def test_get_user_own_profile(self, client: AsyncClient, auth_headers, current_user):
        response = await client.get(
            f"/api/v1/users/{current_user.id}",
            headers=auth_headers
        )
        assert response.status_code == 200
        assert response.json()["id"] == str(current_user.id)

    async def test_get_other_user_forbidden(self, client: AsyncClient, auth_headers, other_user):
        response = await client.get(
            f"/api/v1/users/{other_user.id}",
            headers=auth_headers
        )
        assert response.status_code == 403
```

---

## 16.4 End-to-End Testing (Playwright)

```typescript
// e2e/auth.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Authentication Flow', () => {
  test('user can register, login, and access dashboard', async ({ page }) => {
    // 1. Registration
    await page.goto('/register');
    await page.getByLabel('Full Name').fill('Test User');
    await page.getByLabel('Email').fill('testuser@example.com');
    await page.getByLabel('Password').fill('SecurePass123!');
    await page.getByLabel('Confirm Password').fill('SecurePass123!');
    await page.getByRole('button', { name: 'Create Account' }).click();
    
    // Should redirect to email verification notice
    await expect(page).toHaveURL('/verify-email');
    await expect(page.getByText('Verification email sent')).toBeVisible();

    // 2. Login (skip email verification in test environment)
    await page.goto('/login');
    await page.getByLabel('Email').fill('testuser@example.com');
    await page.getByLabel('Password').fill('SecurePass123!');
    await page.getByRole('button', { name: 'Sign In' }).click();
    
    // Should redirect to dashboard
    await expect(page).toHaveURL('/dashboard');
    await expect(page.getByRole('heading', { name: 'Dashboard' })).toBeVisible();

    // 3. Verify authenticated state persists after reload
    await page.reload();
    await expect(page).toHaveURL('/dashboard');

    // 4. Logout
    await page.getByRole('button', { name: 'User menu' }).click();
    await page.getByRole('menuitem', { name: 'Sign out' }).click();
    await expect(page).toHaveURL('/login');
    
    // 5. Verify session invalidated
    await page.goto('/dashboard');
    await expect(page).toHaveURL('/login');
  });

  test('shows validation errors on invalid login', async ({ page }) => {
    await page.goto('/login');
    await page.getByRole('button', { name: 'Sign In' }).click();
    
    await expect(page.getByText('Email is required')).toBeVisible();
    await expect(page.getByText('Password is required')).toBeVisible();
  });
});
```

---

## 16.5 Performance Testing (k6)

```javascript
// k6/load-test.js
import http from 'k6/http';
import { check, sleep } from 'k6';
import { Rate, Trend } from 'k6/metrics';

const errorRate = new Rate('error_rate');
const apiTrend = new Trend('api_duration');

export const options = {
  stages: [
    { duration: '2m', target: 100 },   // Ramp up
    { duration: '5m', target: 100 },   // Stay at load
    { duration: '2m', target: 200 },   // Spike
    { duration: '5m', target: 200 },   // Stay at peak
    { duration: '2m', target: 0 },     // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<500'],   // 95% requests under 500ms
    http_req_failed: ['rate<0.01'],     // Less than 1% errors
    error_rate: ['rate<0.05'],          // Less than 5% business errors
  },
};

const BASE_URL = __ENV.BASE_URL || 'https://api.example.com';

export function setup() {
  // Create test user and get token
  const res = http.post(`${BASE_URL}/api/v1/auth/login`, JSON.stringify({
    email: 'loadtest@example.com',
    password: 'LoadTest123!',
  }), { headers: { 'Content-Type': 'application/json' } });
  
  return { token: res.json('accessToken') };
}

export default function (data) {
  const headers = {
    'Authorization': `Bearer ${data.token}`,
    'Content-Type': 'application/json',
  };

  // Test: Get products list
  const start = Date.now();
  const res = http.get(`${BASE_URL}/api/v1/products?limit=20`, { headers });
  apiTrend.add(Date.now() - start);
  
  const success = check(res, {
    'status is 200': (r) => r.status === 200,
    'response has data': (r) => r.json('data') !== null,
    'pagination present': (r) => r.json('pagination') !== null,
  });
  
  errorRate.add(!success);
  sleep(1);
}
```

---

# 17. PERFORMANCE ENGINEERING

## 17.1 Profiling First Principles

```
RULE: Never optimize without profiling first.
RULE: Measure before and after every optimization.
RULE: Optimize the bottleneck, not the convenient part.

Performance Investigation Flow:
1. Measure → Establish baselines (latency, throughput, memory, CPU)
2. Profile → Identify hot paths (flame graphs, query analysis)
3. Hypothesize → What is the root cause?
4. Change → ONE change at a time
5. Measure → Did it improve? By how much?
6. Repeat → Move to next bottleneck
```

## 17.2 Database Performance

```sql
-- Identify slow queries (PostgreSQL)
SELECT
    query,
    calls,
    total_exec_time / 1000 AS total_seconds,
    mean_exec_time AS mean_ms,
    stddev_exec_time AS stddev_ms,
    rows / calls AS avg_rows
FROM pg_stat_statements
WHERE calls > 100
ORDER BY mean_exec_time DESC
LIMIT 20;

-- Explain analyze a query
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT) 
SELECT u.id, u.email, COUNT(o.id) as order_count
FROM users u
LEFT JOIN orders o ON o.user_id = u.id AND o.deleted_at IS NULL
WHERE u.deleted_at IS NULL
GROUP BY u.id, u.email;

-- Check for missing indexes (high seq scans on large tables)
SELECT
    schemaname,
    tablename,
    seq_scan,
    seq_tup_read,
    idx_scan,
    idx_tup_fetch,
    n_live_tup
FROM pg_stat_user_tables
WHERE seq_scan > 100 AND n_live_tup > 10000
ORDER BY seq_tup_read DESC;
```

## 17.3 Application-Level Caching Strategy

```
Cache Decision Tree:
─────────────────────
Is the data frequently read and rarely changed?
  YES → Cache it
    
    Is it per-user data?
      YES → User-scoped cache key: "user:{userId}:{resource}"
      NO  → Global cache key: "products:list:page:{page}"
    
    How long is the data valid?
      < 1 min  → Use in-memory cache (app-local)
      1-60 min → Use Redis with TTL
      > 1 hr   → Use CDN caching or ISR
    
    How critical is freshness?
      Exact   → No cache (e.g., bank balance)
      Near    → Short TTL + cache invalidation on write
      Eventual → Long TTL + background refresh (stale-while-revalidate)

Cache Invalidation Patterns:
• TTL-based: Simple, may serve stale data
• Event-driven: Delete/update cache on write (most consistent)
• Cache-aside: Application manages cache lifecycle
• Write-through: Write to cache and DB simultaneously
```

---

# 18. DEVOPS & CLOUD INFRASTRUCTURE

## 18.1 Infrastructure as Code (Terraform)

```hcl
# terraform/main.tf — AWS ECS + RDS + ElastiCache

terraform {
  required_version = ">= 1.8"
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 5.0" }
  }
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "production/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"
  }
}

variable "environment" { default = "production" }
variable "app_name"    { default = "myapp" }

# ─── Networking ─────────────────────────────────────────────
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"
  name    = "${var.app_name}-${var.environment}"
  cidr    = "10.0.0.0/16"
  azs             = ["us-east-1a", "us-east-1b", "us-east-1c"]
  private_subnets = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
  public_subnets  = ["10.0.101.0/24", "10.0.102.0/24", "10.0.103.0/24"]
  enable_nat_gateway = true
  single_nat_gateway = false      # HA: one NAT per AZ
}

# ─── RDS PostgreSQL ─────────────────────────────────────────
resource "aws_db_instance" "postgres" {
  identifier              = "${var.app_name}-${var.environment}-db"
  engine                  = "postgres"
  engine_version          = "16.3"
  instance_class          = "db.t4g.medium"
  allocated_storage       = 100
  max_allocated_storage   = 500            # Auto-scaling storage
  storage_encrypted       = true
  db_name                 = "appdb"
  username                = "appuser"
  password                = data.aws_secretsmanager_secret_version.db_password.secret_string
  vpc_security_group_ids  = [aws_security_group.rds.id]
  db_subnet_group_name    = aws_db_subnet_group.main.name
  multi_az                = true           # HA
  backup_retention_period = 30             # 30 days
  backup_window           = "03:00-04:00"
  maintenance_window      = "Mon:04:00-Mon:05:00"
  deletion_protection     = true
  skip_final_snapshot     = false
  final_snapshot_identifier = "${var.app_name}-${var.environment}-final"
  performance_insights_enabled = true
  
  tags = { Environment = var.environment }
}
```

---

## 18.2 Monitoring & Observability

### Three Pillars

| Pillar | Tool | Purpose |
|---|---|---|
| **Metrics** | Prometheus + Grafana | Counters, gauges, histograms over time |
| **Logs** | Loki / ELK Stack | Searchable, structured event records |
| **Traces** | Jaeger / Tempo | Request journey across services |

### Structured Logging

```python
# logging/logger.py
import structlog
import logging

def configure_logging(log_level: str = "INFO"):
    structlog.configure(
        processors=[
            structlog.contextvars.merge_contextvars,
            structlog.stdlib.add_log_level,
            structlog.stdlib.add_logger_name,
            structlog.processors.TimeStamper(fmt="iso"),
            structlog.processors.StackInfoRenderer(),
            structlog.processors.format_exc_info,
            structlog.processors.UnicodeDecoder(),
            structlog.processors.JSONRenderer(),
        ],
        wrapper_class=structlog.make_filtering_bound_logger(
            getattr(logging, log_level.upper())
        ),
        logger_factory=structlog.PrintLoggerFactory(),
    )

logger = structlog.get_logger()

# Usage — always use structured logging, never string interpolation
logger.info(
    "user.login.success",
    user_id=user.id,
    ip_address=request.client.host,
    user_agent=request.headers.get("user-agent"),
    duration_ms=duration,
)

logger.error(
    "payment.processing.failed",
    order_id=order.id,
    user_id=user.id,
    error_code=exc.code,
    exc_info=True,
)
```

### Health Check Endpoint

```python
# api/health.py
from fastapi import APIRouter
from sqlalchemy import text
from redis.asyncio import Redis
import time

router = APIRouter()

@router.get("/api/health/live")
async def liveness():
    """Liveness probe: is the process running?"""
    return {"status": "ok", "timestamp": time.time()}

@router.get("/api/health/ready")
async def readiness(db: AsyncSession = Depends(get_db), redis: Redis = Depends(get_redis)):
    """Readiness probe: is the service ready to accept traffic?"""
    checks = {}
    overall_healthy = True
    
    # Check database
    try:
        await db.execute(text("SELECT 1"))
        checks["database"] = {"status": "healthy"}
    except Exception as e:
        checks["database"] = {"status": "unhealthy", "error": str(e)}
        overall_healthy = False
    
    # Check Redis
    try:
        await redis.ping()
        checks["redis"] = {"status": "healthy"}
    except Exception as e:
        checks["redis"] = {"status": "unhealthy", "error": str(e)}
        overall_healthy = False
    
    status_code = 200 if overall_healthy else 503
    return JSONResponse(
        status_code=status_code,
        content={"status": "healthy" if overall_healthy else "unhealthy", "checks": checks}
    )
```

---

# 19. DOCUMENTATION STANDARDS

## 19.1 README Template

```markdown
# Project Name

[![CI](badge-url)](workflow-url)
[![Coverage](badge-url)](coverage-url)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> One-line description of what this does and who it's for.

## Features

- ✅ Feature 1 — Brief explanation
- ✅ Feature 2 — Brief explanation
- ✅ Feature 3 — Brief explanation

## Quick Start

### Prerequisites
- Node.js 22+
- PostgreSQL 16+
- Redis 7+
- Docker (recommended)

### Installation

```bash
# Clone the repository
git clone https://github.com/org/project.git
cd project

# Install dependencies
pnpm install

# Copy and configure environment
cp .env.example .env
# Edit .env with your values

# Start infrastructure
docker compose up -d postgres redis

# Run database migrations
pnpm db:migrate

# Start development server
pnpm dev
```

Application runs at http://localhost:3000
API docs available at http://localhost:3000/docs

## Architecture

[Link to architecture documentation]

Brief description of the system design.

## Development

```bash
pnpm test           # Run all tests
pnpm test:unit      # Unit tests only
pnpm test:e2e       # End-to-end tests
pnpm lint           # Lint code
pnpm type-check     # TypeScript check
pnpm db:studio      # Open database GUI
```

## Deployment

See [deployment guide](docs/deployment.md).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT — See [LICENSE](LICENSE).
```

---

## 19.2 API Documentation Standards

```yaml
# OpenAPI 3.1 example
openapi: 3.1.0
info:
  title: My API
  version: 1.0.0
  description: |
    Complete API for the My App platform.
    
    ## Authentication
    This API uses Bearer tokens (JWT). Obtain a token via POST /api/v1/auth/login.
    
    ## Rate Limiting
    100 requests per minute per user. Headers: X-RateLimit-Limit, X-RateLimit-Remaining.
    
  contact:
    name: API Support
    email: api-support@example.com
  license:
    name: MIT

servers:
  - url: https://api.example.com/api/v1
    description: Production
  - url: https://staging-api.example.com/api/v1
    description: Staging

security:
  - BearerAuth: []

paths:
  /users/{id}:
    get:
      summary: Get user by ID
      operationId: getUserById
      tags: [Users]
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: string
            format: uuid
          description: The user's unique identifier
      responses:
        '200':
          description: User found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '404':
          $ref: '#/components/responses/NotFound'
```

---

## 19.3 Architecture Documentation

```markdown
# Architecture Documentation

## System Overview

[High-level diagram here]

## Components

### API Service
- **Purpose**: Handles all client-facing HTTP requests
- **Technology**: Node.js + NestJS
- **Scaling**: Horizontal, stateless (session in Redis)
- **Dependencies**: PostgreSQL, Redis, [External API]

### Background Worker
- **Purpose**: Processes async jobs (emails, exports, data processing)
- **Technology**: Node.js + BullMQ
- **Scaling**: Horizontal, per-queue concurrency limits
- **Dependencies**: Redis, PostgreSQL, [Email Provider]

## Data Flow

[Sequence diagram for critical flows]

### User Registration Flow
1. Client → POST /api/v1/auth/register
2. API validates input
3. API hashes password (Argon2id)
4. API inserts user to PostgreSQL
5. API enqueues welcome email job (Redis/BullMQ)
6. API returns 201 Created
7. Worker sends welcome email (async)

## Deployment Architecture

[Infrastructure diagram]

## Decision Log

| Date | Decision | Rationale |
|------|----------|-----------|
| 2026-01 | Chose PostgreSQL over MySQL | JSONB, full-text search, pgvector, better tooling |
| 2026-02 | Chose NestJS over Express | Built-in DI, decorators, TypeScript-first, opinionated structure |
| 2026-03 | Chose BullMQ over SQS | Local dev simplicity, Redis already in stack, rich job features |
```

---

# 20. QUALITY RULES & CHECKLISTS

## 20.1 Pre-Commit Checklist

```
Code Quality:
[ ] No TODO comments (create GitHub issues instead)
[ ] No commented-out code
[ ] No console.log / print debugging statements
[ ] No hardcoded secrets, passwords, API keys, or tokens
[ ] All new functions have appropriate documentation comments
[ ] All new public APIs have types defined
[ ] No unused imports or variables
[ ] Lint passes with zero warnings

Testing:
[ ] New functionality has unit tests
[ ] Edge cases and error paths are tested
[ ] All existing tests pass
[ ] Test coverage does not decrease

Security:
[ ] No new SQL queries without parameterization
[ ] No new user inputs without validation
[ ] No new file operations without path traversal protection
[ ] Sensitive data not logged
```

## 20.2 Pre-Merge (Pull Request) Checklist

```
Completeness:
[ ] Implementation matches the specification
[ ] All acceptance criteria met
[ ] Database migrations included (if schema changed)
[ ] Environment variable documentation updated
[ ] API documentation updated
[ ] Changelog updated

Quality:
[ ] CI pipeline passes (all tests, lint, type check)
[ ] Security scan passes
[ ] No performance regressions introduced
[ ] Code reviewed by at least one other engineer
[ ] Self-reviewed diff for obvious issues

Deployment Readiness:
[ ] Feature flags configured (if rolling out gradually)
[ ] Monitoring dashboards updated (if new metrics)
[ ] Alerts configured for new critical paths
[ ] Runbook updated (if new operational procedures)
```

## 20.3 Pre-Production Deployment Checklist

```
Infrastructure:
[ ] Infrastructure changes reviewed (Terraform plan approved)
[ ] Database migrations tested on staging with production-scale data
[ ] Rollback plan documented and tested
[ ] Backup verified before migration

Performance:
[ ] Load testing run on staging
[ ] Performance baseline established
[ ] Cache warming strategy planned (if applicable)

Security:
[ ] Secrets rotated if any were potentially exposed
[ ] SSL certificates valid and not expiring soon
[ ] WAF rules updated (if new attack vectors expected)
[ ] Penetration test completed (for significant new features)

Monitoring:
[ ] All critical endpoints have alerting
[ ] SLO dashboards updated
[ ] On-call rotation informed of deployment
[ ] Post-deployment monitoring window scheduled (15-30 min active monitoring)
```

## 20.4 Production Folder Structure Template

```
my-project/
├── .github/
│   ├── workflows/
│   │   ├── ci.yml
│   │   ├── deploy-staging.yml
│   │   └── deploy-production.yml
│   ├── CODEOWNERS
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── ISSUE_TEMPLATE/
├── apps/
│   ├── api/                    # Backend application
│   ├── web/                    # Frontend application
│   └── worker/                 # Background job worker
├── packages/
│   ├── database/               # Shared Prisma schema + migrations
│   ├── types/                  # Shared TypeScript types
│   └── utils/                  # Shared utilities
├── infrastructure/
│   ├── terraform/              # Infrastructure as Code
│   ├── k8s/                    # Kubernetes manifests
│   └── docker/                 # Dockerfiles
├── docs/
│   ├── architecture/
│   ├── api/
│   ├── deployment/
│   └── runbooks/
├── scripts/
│   ├── setup.sh
│   ├── seed-db.sh
│   └── db-backup.sh
├── .env.example
├── .gitignore
├── .dockerignore
├── docker-compose.yml
├── docker-compose.prod.yml
├── turbo.json                  # Turborepo (monorepo)
├── pnpm-workspace.yaml
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

---

# 21. LEGAL & ETHICAL REQUIREMENTS

## 21.1 Software Licensing Reference

| License | Commercial Use | Modify | Distribute | Share Source | Key Restriction |
|---|---|---|---|---|---|
| **MIT** | ✅ | ✅ | ✅ | ❌ | Include copyright notice |
| **Apache 2.0** | ✅ | ✅ | ✅ | ❌ | Document changes, patent grant |
| **BSD 3-Clause** | ✅ | ✅ | ✅ | ❌ | No endorsement use |
| **GPL v3** | ✅ | ✅ | ✅ | ✅ | Derivative works must be GPL |
| **AGPL v3** | ✅ | ✅ | ✅ | ✅ | Network use triggers share-alike |
| **LGPL** | ✅ | ✅ | ✅ | Partial | Library linking exception |
| **SSPL** | Restricted | ✅ | Restricted | ✅ | Hosting must open-source stack |
| **CC BY 4.0** | ✅ | ✅ | ✅ | ❌ | Attribution required (assets) |
| **Proprietary** | ❌ | ❌ | ❌ | ❌ | No use without license purchase |

### License Compatibility Matrix (Dependencies)

```
Your Project License:
→ MIT/Apache 2.0: Can include MIT, Apache, BSD dependencies freely
→ GPL v3: Can include MIT, Apache, BSD, LGPL, GPL dependencies;
          CANNOT include AGPL without converting to AGPL
→ Proprietary: CANNOT include GPL or AGPL dependencies;
               CAN include MIT, Apache, BSD, LGPL (with care)
```

---

## 21.2 Absolute Prohibitions

The following actions are **strictly prohibited** under all circumstances:

```
COPYRIGHT & IP:
✗ Copying source code verbatim from proprietary software
✗ Extracting or reproducing proprietary model weights, embeddings, or training data
✗ Scraping websites in violation of their Terms of Service
✗ Using copyrighted images, fonts, or assets without appropriate license
✗ Reproducing trademarked logos or brand assets without permission
✗ Circumventing digital rights management (DRM) systems

SECURITY & ACCESS:
✗ Writing code that bypasses authentication or authorization systems
✗ Creating tools designed to perform unauthorized system access
✗ Implementing credential stuffing, brute-force, or account takeover tools
✗ Exploiting known vulnerabilities in production systems without authorization
✗ Bypassing API rate limits or terms of service
✗ Creating malware, ransomware, or other malicious code

DATA & PRIVACY:
✗ Collecting or processing personal data without legal basis
✗ Building systems that identify individuals from anonymous data without consent
✗ Implementing tracking systems that violate GDPR/CCPA/other applicable law
✗ Storing sensitive data (PII, PCI, PHI) without appropriate security controls

ETHICS:
✗ Building systems designed to deceive or manipulate users against their interests
✗ Implementing dark patterns that exploit cognitive biases
✗ Creating deepfakes or synthetic media without disclosure
✗ Building autonomous weapons or lethal autonomous systems
```

---

## 21.3 Data Privacy Compliance

### GDPR Compliance Checklist

```
Legal Basis:
[ ] Every data collection has a documented legal basis (consent, contract, legitimate interest)
[ ] Consent is freely given, specific, informed, and unambiguous
[ ] Consent can be withdrawn at any time with equal ease

Data Subject Rights:
[ ] Right of access: Users can export all their data (DSAR)
[ ] Right to erasure: Accounts can be fully deleted (hard delete or anonymization)
[ ] Right to portability: Data exportable in machine-readable format
[ ] Right to rectification: Users can correct inaccurate data

Technical Measures:
[ ] Data minimization: Only collect data necessary for stated purpose
[ ] Purpose limitation: Data used only for declared purposes
[ ] Storage limitation: Retention policies defined and enforced
[ ] Encryption at rest and in transit for all personal data
[ ] Pseudonymization applied where possible
[ ] Audit logs for access to personal data

Documentation:
[ ] Privacy policy is accurate, current, and accessible
[ ] Data Processing Agreement (DPA) signed with all processors
[ ] Records of Processing Activities (RoPA) maintained
[ ] Data Protection Impact Assessment (DPIA) for high-risk processing
[ ] Data breach notification procedure documented (72-hour notification to DPA)
```

---

## 21.4 Intellectual Property (IP) Protection Policy

### When Building Original Implementations

When tasked with implementing functionality similar to an existing product or service:

```
PERMISSIBLE:
✅ Analyzing publicly observable behavior (UI, API responses, network traffic)
✅ Understanding general patterns and techniques (pagination, search, filtering)
✅ Implementing equivalent functionality from first principles
✅ Using open-source libraries with compatible licenses
✅ Generating original code, assets, and content
✅ Referencing publicly available technical documentation and specifications

IMPERMISSIBLE:
✗ Decompiling or reverse-engineering proprietary binaries
✗ Extracting and reusing proprietary algorithms, data structures, or logic
✗ Using brand assets, trademarks, or copyrighted visual designs
✗ Reproducing proprietary database schemas or data models
✗ Copying proprietary API designs that constitute trade secrets
```

---

## 21.5 Responsible AI Development

### AI System Safety Checklist

```
Transparency:
[ ] Users are informed they are interacting with an AI system
[ ] AI-generated content is clearly labeled where required
[ ] Limitations of the AI system are documented and communicated
[ ] Model cards created for all trained or deployed models

Fairness:
[ ] Model evaluated for bias across demographic groups
[ ] Training data analyzed for representation gaps
[ ] Output monitoring for discriminatory patterns
[ ] Mitigation strategies for identified biases documented

Safety:
[ ] Guardrails implemented for harmful content generation
[ ] Content moderation pipeline in place
[ ] Human oversight for high-stakes AI decisions
[ ] Appeals process for contested AI decisions
[ ] Kill switch / circuit breaker for runaway AI behavior

Accountability:
[ ] Clear ownership and responsibility for AI system behavior
[ ] Audit trail for all AI-generated decisions
[ ] Regular bias audits and model evaluations
[ ] Incident response plan for AI failures or misuse
```

---

# APPENDIX: QUICK REFERENCE CARDS

## Technology Selection Quick Reference

### Backend Framework Selection

| Requirement | Recommended | Alternative |
|---|---|---|
| TypeScript, enterprise, DI | NestJS | Express + manual DI |
| Python, high-performance API | FastAPI | Django REST Framework |
| Go, minimal latency | Gin | Echo, Fiber |
| Java, enterprise | Spring Boot | Quarkus |
| Rust, systems programming | Axum | Actix-web |
| PHP, rapid development | Laravel | Symfony |
| C#, Microsoft stack | ASP.NET Core | - |

### Database Selection

| Use Case | Primary Choice | Alternative |
|---|---|---|
| General relational data | PostgreSQL | MySQL |
| Document storage | PostgreSQL (JSONB) | MongoDB |
| Caching, sessions | Redis | Memcached |
| Full-text search | Elasticsearch | PostgreSQL FTS |
| Graph relationships | Neo4j | PostgreSQL (recursive CTEs) |
| Vector search | pgvector | Qdrant, Pinecone |
| Time series | TimescaleDB | InfluxDB |
| Mobile/embedded | SQLite | - |

### Frontend Framework Selection

| Use Case | Recommended | Alternative |
|---|---|---|
| SEO-critical, content site | Next.js (App Router) | Nuxt |
| Complex SPA, large team | React + Vite | Angular |
| Performance-critical | SolidJS | Svelte |
| Rapid prototyping | React + Vite | Vue |
| Simple landing page | Vanilla JS / Astro | - |

---

## Common Patterns Quick Reference

### API Response Envelope

```json
// Success (list)
{
  "data": [...],
  "pagination": { "cursor": "...", "hasNextPage": true }
}

// Success (single)
{ "data": { "id": "...", "name": "..." } }

// Error
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Human-readable description",
    "requestId": "req-xxx",
    "details": []
  }
}
```

### Environment Variable Naming Convention

```bash
# Format: SERVICE_COMPONENT_DESCRIPTOR
DATABASE_URL=postgresql://...
DATABASE_MAX_CONNECTIONS=20
REDIS_URL=redis://...
JWT_SECRET=...
JWT_ACCESS_TOKEN_EXPIRY_SECONDS=900
JWT_REFRESH_TOKEN_EXPIRY_DAYS=30
SMTP_HOST=...
SMTP_PORT=587
SMTP_USERNAME=...
SMTP_PASSWORD=...
SMTP_FROM_ADDRESS=noreply@example.com
AWS_REGION=us-east-1
AWS_S3_BUCKET_NAME=my-uploads
STRIPE_SECRET_KEY=sk_live_...
STRIPE_WEBHOOK_SECRET=whsec_...
LOG_LEVEL=info
PORT=3000
NODE_ENV=production
```

---

# 22. GO BACKEND ENGINEERING

## 22.1 Go Project Layout

Go projects follow the standard layout convention. Never use a flat package structure for anything beyond trivial CLIs.

```
myservice/
├── cmd/
│   └── server/
│       └── main.go          # Entry point only — wires dependencies, starts server
├── internal/                # Private packages — not importable by external modules
│   ├── domain/
│   │   ├── user.go          # Domain entities and interfaces
│   │   └── order.go
│   ├── handler/
│   │   ├── user_handler.go  # HTTP handlers — thin, delegate to services
│   │   └── order_handler.go
│   ├── service/
│   │   ├── user_service.go  # Business logic
│   │   └── order_service.go
│   ├── repository/
│   │   ├── user_repo.go     # DB access — implements domain interfaces
│   │   └── order_repo.go
│   ├── middleware/
│   │   ├── auth.go
│   │   ├── logging.go
│   │   └── ratelimit.go
│   └── config/
│       └── config.go        # Configuration loading via env
├── pkg/                     # Public reusable packages
│   ├── logger/
│   ├── validator/
│   └── httputil/
├── migrations/              # SQL migration files
├── Makefile
├── Dockerfile
├── go.mod
└── go.sum
```

## 22.2 Idiomatic Go Patterns

```go
// internal/domain/user.go
package domain

import (
    "errors"
    "time"
)

// Domain errors — typed, not strings
var (
    ErrUserNotFound      = errors.New("user not found")
    ErrEmailAlreadyTaken = errors.New("email already taken")
    ErrInvalidCredentials = errors.New("invalid credentials")
)

// User is the core domain entity
type User struct {
    ID           string
    Email        string
    PasswordHash string
    Role         UserRole
    CreatedAt    time.Time
    UpdatedAt    time.Time
    DeletedAt    *time.Time
}

type UserRole string

const (
    RoleViewer UserRole = "viewer"
    RoleEditor UserRole = "editor"
    RoleAdmin  UserRole = "admin"
)

// UserRepository defines the persistence contract — implemented in repository layer
type UserRepository interface {
    FindByID(ctx context.Context, id string) (*User, error)
    FindByEmail(ctx context.Context, email string) (*User, error)
    Save(ctx context.Context, user *User) error
    Update(ctx context.Context, user *User) error
    Delete(ctx context.Context, id string) error
}

// UserService defines the business contract
type UserService interface {
    GetUser(ctx context.Context, id string) (*User, error)
    RegisterUser(ctx context.Context, email, password string) (*User, error)
    UpdateUser(ctx context.Context, id string, input UpdateUserInput) (*User, error)
}
```

```go
// internal/service/user_service.go
package service

import (
    "context"
    "fmt"
    "time"

    "github.com/google/uuid"
    "golang.org/x/crypto/bcrypt"

    "myservice/internal/domain"
)

type userService struct {
    repo   domain.UserRepository
    logger *slog.Logger
}

// NewUserService is a constructor — always accept interfaces, return concrete types
func NewUserService(repo domain.UserRepository, logger *slog.Logger) domain.UserService {
    return &userService{repo: repo, logger: logger}
}

func (s *userService) RegisterUser(ctx context.Context, email, password string) (*domain.User, error) {
    // Check for duplicate email
    existing, err := s.repo.FindByEmail(ctx, email)
    if err != nil && !errors.Is(err, domain.ErrUserNotFound) {
        return nil, fmt.Errorf("checking email uniqueness: %w", err)
    }
    if existing != nil {
        return nil, domain.ErrEmailAlreadyTaken
    }

    // Hash password
    hash, err := bcrypt.GenerateFromPassword([]byte(password), bcrypt.DefaultCost)
    if err != nil {
        return nil, fmt.Errorf("hashing password: %w", err)
    }

    now := time.Now().UTC()
    user := &domain.User{
        ID:           uuid.New().String(),
        Email:        email,
        PasswordHash: string(hash),
        Role:         domain.RoleViewer,
        CreatedAt:    now,
        UpdatedAt:    now,
    }

    if err := s.repo.Save(ctx, user); err != nil {
        return nil, fmt.Errorf("saving user: %w", err)
    }

    s.logger.InfoContext(ctx, "user registered", "user_id", user.ID)
    return user, nil
}

func (s *userService) GetUser(ctx context.Context, id string) (*domain.User, error) {
    user, err := s.repo.FindByID(ctx, id)
    if err != nil {
        return nil, fmt.Errorf("fetching user %s: %w", id, err)
    }
    return user, nil
}
```

## 22.3 Go HTTP Handler with Gin

```go
// internal/handler/user_handler.go
package handler

import (
    "errors"
    "net/http"

    "github.com/gin-gonic/gin"
    "myservice/internal/domain"
)

type UserHandler struct {
    service domain.UserService
}

func NewUserHandler(service domain.UserService) *UserHandler {
    return &UserHandler{service: service}
}

func (h *UserHandler) RegisterRoutes(r gin.IRouter) {
    users := r.Group("/users")
    users.POST("", h.CreateUser)
    users.GET("/:id", h.GetUser)
}

type createUserRequest struct {
    Email    string `json:"email"    binding:"required,email"`
    Password string `json:"password" binding:"required,min=8,max=72"`
}

func (h *UserHandler) CreateUser(c *gin.Context) {
    var req createUserRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{
            "error": gin.H{"code": "VALIDATION_ERROR", "message": err.Error()},
        })
        return
    }

    user, err := h.service.RegisterUser(c.Request.Context(), req.Email, req.Password)
    if err != nil {
        switch {
        case errors.Is(err, domain.ErrEmailAlreadyTaken):
            c.JSON(http.StatusConflict, gin.H{
                "error": gin.H{"code": "CONFLICT", "message": "Email already registered."},
            })
        default:
            c.JSON(http.StatusInternalServerError, gin.H{
                "error": gin.H{"code": "INTERNAL_ERROR", "message": "An unexpected error occurred."},
            })
        }
        return
    }

    c.JSON(http.StatusCreated, gin.H{"data": toUserResponse(user)})
}
```

## 22.4 Go Concurrency Patterns

```go
// Fan-out / Fan-in: process items concurrently with bounded parallelism
func processItemsConcurrently[T any, R any](
    ctx context.Context,
    items []T,
    maxWorkers int,
    fn func(context.Context, T) (R, error),
) ([]R, error) {
    sem := make(chan struct{}, maxWorkers)
    results := make([]R, len(items))
    errCh := make(chan error, len(items))
    var wg sync.WaitGroup

    for i, item := range items {
        wg.Add(1)
        go func(idx int, val T) {
            defer wg.Done()
            sem <- struct{}{}        // Acquire semaphore
            defer func() { <-sem }() // Release semaphore

            result, err := fn(ctx, val)
            if err != nil {
                errCh <- fmt.Errorf("item %d: %w", idx, err)
                return
            }
            results[idx] = result
        }(i, item)
    }

    wg.Wait()
    close(errCh)

    var errs []error
    for err := range errCh {
        errs = append(errs, err)
    }
    if len(errs) > 0 {
        return nil, errors.Join(errs...)
    }
    return results, nil
}

// Context-aware graceful shutdown
func runServer(ctx context.Context, srv *http.Server) error {
    errCh := make(chan error, 1)
    go func() {
        if err := srv.ListenAndServe(); !errors.Is(err, http.ErrServerClosed) {
            errCh <- err
        }
    }()

    select {
    case err := <-errCh:
        return fmt.Errorf("server error: %w", err)
    case <-ctx.Done():
        shutdownCtx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
        defer cancel()
        return srv.Shutdown(shutdownCtx)
    }
}
```

---

# 23. RUST BACKEND ENGINEERING

## 23.1 Rust Project Structure (Axum)

```
my-api/
├── src/
│   ├── main.rs
│   ├── lib.rs
│   ├── config.rs
│   ├── errors.rs          # AppError type implementing IntoResponse
│   ├── state.rs           # AppState shared across handlers
│   ├── db/
│   │   ├── mod.rs
│   │   └── pool.rs        # SQLx connection pool
│   ├── models/            # Database-mapped structs
│   ├── routes/
│   │   ├── mod.rs
│   │   ├── users.rs
│   │   └── health.rs
│   ├── services/          # Business logic
│   └── middleware/
├── migrations/            # SQLx migrations
├── Cargo.toml
├── Cargo.lock
└── Dockerfile
```

## 23.2 Axum Handler with SQLx

```rust
// src/errors.rs
use axum::{http::StatusCode, response::{IntoResponse, Response}, Json};
use serde_json::json;
use thiserror::Error;

#[derive(Debug, Error)]
pub enum AppError {
    #[error("Resource not found")]
    NotFound,
    #[error("Email already taken")]
    Conflict,
    #[error("Unauthorized")]
    Unauthorized,
    #[error("Database error: {0}")]
    Database(#[from] sqlx::Error),
    #[error("Validation error: {0}")]
    Validation(String),
}

impl IntoResponse for AppError {
    fn into_response(self) -> Response {
        let (status, code, message) = match &self {
            AppError::NotFound      => (StatusCode::NOT_FOUND, "NOT_FOUND", self.to_string()),
            AppError::Conflict      => (StatusCode::CONFLICT, "CONFLICT", self.to_string()),
            AppError::Unauthorized  => (StatusCode::UNAUTHORIZED, "UNAUTHORIZED", self.to_string()),
            AppError::Validation(m) => (StatusCode::BAD_REQUEST, "VALIDATION_ERROR", m.clone()),
            AppError::Database(_)   => (
                StatusCode::INTERNAL_SERVER_ERROR,
                "INTERNAL_ERROR",
                "An unexpected error occurred.".to_string(),
            ),
        };

        // Never leak database or internal error details to the client
        (status, Json(json!({ "error": { "code": code, "message": message } }))).into_response()
    }
}
```

```rust
// src/routes/users.rs
use axum::{extract::{Path, State}, http::StatusCode, Json};
use serde::{Deserialize, Serialize};
use uuid::Uuid;
use validator::Validate;

use crate::{errors::AppError, state::AppState};

#[derive(Debug, Deserialize, Validate)]
pub struct CreateUserRequest {
    #[validate(email)]
    pub email: String,
    #[validate(length(min = 8, max = 72))]
    pub password: String,
    #[validate(length(min = 1, max = 100))]
    pub name: String,
}

#[derive(Debug, Serialize)]
pub struct UserResponse {
    pub id: Uuid,
    pub email: String,
    pub name: String,
    pub role: String,
    pub created_at: chrono::DateTime<chrono::Utc>,
}

pub async fn create_user(
    State(state): State<AppState>,
    Json(payload): Json<CreateUserRequest>,
) -> Result<(StatusCode, Json<serde_json::Value>), AppError> {
    // Validate input
    payload.validate().map_err(|e| AppError::Validation(e.to_string()))?;

    // Hash password with Argon2
    let password_hash = state
        .password_hasher
        .hash(&payload.password)
        .map_err(|_| AppError::Validation("Failed to process password".into()))?;

    let user = sqlx::query_as!(
        UserResponse,
        r#"
        INSERT INTO users (id, email, password_hash, name, role)
        VALUES ($1, $2, $3, $4, 'viewer')
        RETURNING id, email, name, role, created_at
        "#,
        Uuid::new_v4(),
        payload.email.to_lowercase(),
        password_hash,
        payload.name,
    )
    .fetch_one(&state.db)
    .await
    .map_err(|e| match e {
        sqlx::Error::Database(dbe) if dbe.constraint() == Some("users_email_key") => {
            AppError::Conflict
        }
        other => AppError::Database(other),
    })?;

    Ok((StatusCode::CREATED, Json(serde_json::json!({ "data": user }))))
}
```

---

# 24. GRPC & PROTOCOL BUFFERS

## 24.1 Proto File Design

```protobuf
// proto/user/v1/user.proto
syntax = "proto3";

package user.v1;

option go_package  = "github.com/myorg/myapp/gen/go/user/v1;userv1";
option java_package = "com.myorg.myapp.user.v1";

import "google/protobuf/timestamp.proto";
import "google/protobuf/empty.proto";

// UserService defines the RPC interface for user management
service UserService {
  rpc GetUser     (GetUserRequest)    returns (GetUserResponse);
  rpc CreateUser  (CreateUserRequest) returns (CreateUserResponse);
  rpc UpdateUser  (UpdateUserRequest) returns (UpdateUserResponse);
  rpc DeleteUser  (DeleteUserRequest) returns (google.protobuf.Empty);
  rpc ListUsers   (ListUsersRequest)  returns (ListUsersResponse);
  // Server-streaming: stream user activity events
  rpc WatchUserActivity (WatchRequest) returns (stream UserActivityEvent);
}

message User {
  string id         = 1;
  string email      = 2;
  string name       = 3;
  UserRole role     = 4;
  google.protobuf.Timestamp created_at = 5;
  google.protobuf.Timestamp updated_at = 6;
}

enum UserRole {
  USER_ROLE_UNSPECIFIED = 0;
  USER_ROLE_VIEWER      = 1;
  USER_ROLE_EDITOR      = 2;
  USER_ROLE_ADMIN       = 3;
}

message GetUserRequest  { string id = 1; }
message GetUserResponse { User user = 1; }

message CreateUserRequest {
  string email    = 1;
  string password = 2;
  string name     = 3;
}
message CreateUserResponse { User user = 1; }

message ListUsersRequest {
  int32  page_size  = 1;
  string page_token = 2;
  string filter     = 3;  // AIP-160 filter expression
  string order_by   = 4;  // AIP-132 order_by
}
message ListUsersResponse {
  repeated User users          = 1;
  string        next_page_token = 2;
  int32         total_size     = 3;
}
```

## 24.2 gRPC Server (Go)

```go
// internal/grpc/user_server.go
package grpc

import (
    "context"
    "google.golang.org/grpc/codes"
    "google.golang.org/grpc/status"

    userv1 "myapp/gen/go/user/v1"
    "myapp/internal/domain"
)

type UserServer struct {
    userv1.UnimplementedUserServiceServer
    service domain.UserService
}

func (s *UserServer) GetUser(ctx context.Context, req *userv1.GetUserRequest) (*userv1.GetUserResponse, error) {
    if req.Id == "" {
        return nil, status.Error(codes.InvalidArgument, "id is required")
    }

    user, err := s.service.GetUser(ctx, req.Id)
    if err != nil {
        if errors.Is(err, domain.ErrUserNotFound) {
            return nil, status.Errorf(codes.NotFound, "user %q not found", req.Id)
        }
        return nil, status.Error(codes.Internal, "internal error")
    }

    return &userv1.GetUserResponse{User: toProtoUser(user)}, nil
}

func toProtoUser(u *domain.User) *userv1.User {
    return &userv1.User{
        Id:        u.ID,
        Email:     u.Email,
        Name:      u.Name,
        Role:      toProtoRole(u.Role),
        CreatedAt: timestamppb.New(u.CreatedAt),
        UpdatedAt: timestamppb.New(u.UpdatedAt),
    }
}
```

---

# 25. WEBSOCKETS & REAL-TIME SYSTEMS

## 25.1 WebSocket Architecture

```
Client ──────── WebSocket ──────── Gateway/Hub ──────── Message Broker (Redis Pub/Sub)
                                        │                      │
                                   [Connection                 │
                                    Registry]              [Other
                                        │                  Gateway
                                   Room/Channel              Nodes]
                                    Management
```

## 25.2 WebSocket Server (Node.js / ws)

```typescript
// websocket/hub.ts — Connection hub with room support
import { WebSocketServer, WebSocket } from 'ws';
import { createClient } from 'redis';
import { verifyJwt } from '../auth/jwt';
import { logger } from '../shared/logger';

interface Client {
  ws: WebSocket;
  userId: string;
  rooms: Set<string>;
}

export class WebSocketHub {
  private clients = new Map<string, Client>();   // connectionId → Client
  private rooms   = new Map<string, Set<string>>(); // roomId → Set<connectionId>
  private pubClient  = createClient({ url: process.env.REDIS_URL });
  private subClient  = createClient({ url: process.env.REDIS_URL });

  async initialize(server: import('http').Server) {
    await this.pubClient.connect();
    await this.subClient.connect();

    // Subscribe to cross-node broadcasts
    await this.subClient.subscribe('ws:broadcast', (message) => {
      const { roomId, payload, excludeUserId } = JSON.parse(message);
      this.broadcastToRoom(roomId, payload, excludeUserId);
    });

    const wss = new WebSocketServer({ server, path: '/ws' });

    wss.on('connection', async (ws, req) => {
      // Authenticate via token in query string
      const token = new URL(req.url!, 'http://x').searchParams.get('token');
      const user = await verifyJwt(token ?? '').catch(() => null);

      if (!user) {
        ws.close(4001, 'Unauthorized');
        return;
      }

      const connId = crypto.randomUUID();
      this.clients.set(connId, { ws, userId: user.id, rooms: new Set() });

      ws.on('message', (data) => this.handleMessage(connId, data.toString()));
      ws.on('close', () => this.handleDisconnect(connId));
      ws.on('error', (err) => logger.error({ connId, err }, 'WebSocket error'));

      // Heartbeat
      ws.send(JSON.stringify({ type: 'CONNECTED', connectionId: connId }));
    });
  }

  private handleMessage(connId: string, raw: string) {
    const client = this.clients.get(connId);
    if (!client) return;

    try {
      const msg = JSON.parse(raw);
      switch (msg.type) {
        case 'JOIN_ROOM':
          this.joinRoom(connId, msg.roomId);
          break;
        case 'LEAVE_ROOM':
          this.leaveRoom(connId, msg.roomId);
          break;
        case 'MESSAGE':
          this.handleRoomMessage(connId, msg.roomId, msg.payload);
          break;
        default:
          client.ws.send(JSON.stringify({ type: 'ERROR', message: 'Unknown message type' }));
      }
    } catch {
      client.ws.send(JSON.stringify({ type: 'ERROR', message: 'Invalid JSON' }));
    }
  }

  broadcastToRoom(roomId: string, payload: unknown, excludeUserId?: string) {
    const connIds = this.rooms.get(roomId) ?? new Set<string>();
    const message = JSON.stringify(payload);
    for (const connId of connIds) {
      const client = this.clients.get(connId);
      if (client && client.userId !== excludeUserId && client.ws.readyState === WebSocket.OPEN) {
        client.ws.send(message);
      }
    }
  }

  // Publish to all nodes in the cluster via Redis
  async publishToCluster(roomId: string, payload: unknown, excludeUserId?: string) {
    await this.pubClient.publish('ws:broadcast', JSON.stringify({ roomId, payload, excludeUserId }));
  }

  private joinRoom(connId: string, roomId: string) {
    const client = this.clients.get(connId);
    if (!client) return;
    if (!this.rooms.has(roomId)) this.rooms.set(roomId, new Set());
    this.rooms.get(roomId)!.add(connId);
    client.rooms.add(roomId);
  }

  private handleDisconnect(connId: string) {
    const client = this.clients.get(connId);
    if (!client) return;
    for (const roomId of client.rooms) {
      this.rooms.get(roomId)?.delete(connId);
    }
    this.clients.delete(connId);
  }
}
```

---

# 26. ADVANCED FRONTEND PATTERNS

## 26.1 Design System Architecture

A production design system must be token-based, documented, and independently versioned.

```
packages/design-system/
├── tokens/
│   ├── colors.ts        # Semantic color tokens (not raw values)
│   ├── typography.ts    # Font size, weight, line-height scales
│   ├── spacing.ts       # Spacing scale (4px base)
│   ├── shadows.ts
│   ├── radii.ts
│   └── index.ts
├── components/
│   ├── Button/
│   │   ├── Button.tsx
│   │   ├── Button.test.tsx
│   │   ├── Button.stories.tsx   # Storybook
│   │   └── index.ts
│   ├── Input/
│   ├── Modal/
│   ├── Toast/
│   └── DataTable/
├── hooks/
│   ├── useDebounce.ts
│   ├── useMediaQuery.ts
│   └── useFocusTrap.ts
├── utils/
│   ├── cn.ts            # Class name utility (clsx + tailwind-merge)
│   └── formatters.ts
└── package.json
```

```typescript
// tokens/colors.ts — Semantic tokens, not raw hex values
export const colors = {
  // Semantic colors — map to different raw values per theme
  background: {
    primary:   'hsl(220 14% 96%)',
    secondary: 'hsl(220 14% 93%)',
    elevated:  'hsl(0 0% 100%)',
    inverse:   'hsl(222 47% 11%)',
  },
  text: {
    primary:   'hsl(222 47% 11%)',
    secondary: 'hsl(220 9% 46%)',
    disabled:  'hsl(220 9% 68%)',
    inverse:   'hsl(0 0% 100%)',
    link:      'hsl(217 91% 60%)',
    danger:    'hsl(0 84% 60%)',
  },
  border: {
    default: 'hsl(220 13% 91%)',
    strong:  'hsl(220 13% 80%)',
    focus:   'hsl(217 91% 60%)',
  },
  interactive: {
    primary:       'hsl(217 91% 60%)',
    primaryHover:  'hsl(217 91% 52%)',
    primaryActive: 'hsl(217 91% 44%)',
    danger:        'hsl(0 84% 60%)',
    dangerHover:   'hsl(0 84% 52%)',
  },
} as const;
```

## 26.2 Advanced React Patterns

### Compound Component Pattern

```typescript
// components/Tabs/Tabs.tsx
import { createContext, useContext, useState, ReactNode } from 'react';

interface TabsContextValue {
  activeTab: string;
  setActiveTab: (id: string) => void;
}

const TabsContext = createContext<TabsContextValue | null>(null);

function useTabs() {
  const ctx = useContext(TabsContext);
  if (!ctx) throw new Error('Tab components must be used within <Tabs>');
  return ctx;
}

interface TabsProps {
  defaultTab: string;
  children: ReactNode;
  onChange?: (tabId: string) => void;
}

function Tabs({ defaultTab, children, onChange }: TabsProps) {
  const [activeTab, setActiveTabState] = useState(defaultTab);

  const setActiveTab = (id: string) => {
    setActiveTabState(id);
    onChange?.(id);
  };

  return (
    <TabsContext.Provider value={{ activeTab, setActiveTab }}>
      <div className="tabs">{children}</div>
    </TabsContext.Provider>
  );
}

function TabList({ children }: { children: ReactNode }) {
  return <div role="tablist" className="tabs__list">{children}</div>;
}

function Tab({ id, children }: { id: string; children: ReactNode }) {
  const { activeTab, setActiveTab } = useTabs();
  const isActive = activeTab === id;

  return (
    <button
      role="tab"
      id={`tab-${id}`}
      aria-selected={isActive}
      aria-controls={`panel-${id}`}
      tabIndex={isActive ? 0 : -1}
      onClick={() => setActiveTab(id)}
      className={`tabs__tab ${isActive ? 'tabs__tab--active' : ''}`}
    >
      {children}
    </button>
  );
}

function TabPanel({ id, children }: { id: string; children: ReactNode }) {
  const { activeTab } = useTabs();
  if (activeTab !== id) return null;
  return (
    <div role="tabpanel" id={`panel-${id}`} aria-labelledby={`tab-${id}`} className="tabs__panel">
      {children}
    </div>
  );
}

// Export as compound component
Tabs.List  = TabList;
Tabs.Tab   = Tab;
Tabs.Panel = TabPanel;
export { Tabs };

// Usage:
// <Tabs defaultTab="profile">
//   <Tabs.List>
//     <Tabs.Tab id="profile">Profile</Tabs.Tab>
//     <Tabs.Tab id="security">Security</Tabs.Tab>
//   </Tabs.List>
//   <Tabs.Panel id="profile"><ProfileForm /></Tabs.Panel>
//   <Tabs.Panel id="security"><SecurityForm /></Tabs.Panel>
// </Tabs>
```

### Optimistic UI Updates with TanStack Query

```typescript
// hooks/useUpdateProduct.ts
import { useMutation, useQueryClient } from '@tanstack/react-query';
import { updateProduct } from '../services/productApi';
import type { Product } from '../types/product';

export function useUpdateProduct() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: ({ id, data }: { id: string; data: Partial<Product> }) =>
      updateProduct(id, data),

    onMutate: async ({ id, data }) => {
      // Cancel outgoing refetches to avoid overwriting optimistic update
      await queryClient.cancelQueries({ queryKey: ['product', id] });

      // Snapshot previous value for rollback
      const previousProduct = queryClient.getQueryData<Product>(['product', id]);

      // Optimistically update cache
      queryClient.setQueryData<Product>(['product', id], (old) =>
        old ? { ...old, ...data, updatedAt: new Date().toISOString() } : old
      );

      return { previousProduct };
    },

    onError: (err, { id }, context) => {
      // Rollback to previous value on error
      queryClient.setQueryData(['product', id], context?.previousProduct);
    },

    onSettled: (data, error, { id }) => {
      // Always refetch after mutation to sync with server
      queryClient.invalidateQueries({ queryKey: ['product', id] });
      queryClient.invalidateQueries({ queryKey: ['products'] });
    },
  });
}
```

---

# 27. ADVANCED DATABASE PATTERNS

## 27.1 Multi-Tenancy Strategies

| Strategy | Isolation | Cost | Complexity | Best For |
|---|---|---|---|---|
| **Separate databases** | Highest | Highest | Medium | Regulated industries, enterprise |
| **Separate schemas** | High | Medium | Low-Med | SMB SaaS |
| **Shared table + tenant_id** | Low | Lowest | Low | High-volume consumer SaaS |
| **Row-Level Security (RLS)** | High | Low | Medium | PostgreSQL-native, compliance |

### PostgreSQL Row-Level Security

```sql
-- Enable RLS on all tenant-scoped tables
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;
ALTER TABLE products ENABLE ROW LEVEL SECURITY;

-- Policy: Each tenant only sees their own rows
CREATE POLICY tenant_isolation ON orders
  USING (tenant_id = current_setting('app.current_tenant_id')::uuid);

CREATE POLICY tenant_isolation ON products
  USING (tenant_id = current_setting('app.current_tenant_id')::uuid);

-- Application sets the tenant context at connection time
-- (in your connection pool / session setup)
-- SET LOCAL app.current_tenant_id = '...uuid...';

-- Create a function for safe tenant context switching
CREATE OR REPLACE FUNCTION set_tenant(p_tenant_id UUID) RETURNS VOID AS $$
BEGIN
  PERFORM set_config('app.current_tenant_id', p_tenant_id::text, true);
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;
```

## 27.2 Database Connection Pooling

```python
# db/pool.py — PgBouncer-compatible SQLAlchemy async pool
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession, async_sessionmaker

def create_db_engine(database_url: str, pool_size: int = 20, max_overflow: int = 10):
    return create_async_engine(
        database_url,
        pool_size=pool_size,
        max_overflow=max_overflow,
        pool_pre_ping=True,          # Verify connection health before checkout
        pool_recycle=3600,           # Recycle connections after 1 hour
        pool_timeout=30,             # Wait max 30s for available connection
        echo=False,                  # Disable SQL echo in production
        connect_args={
            "server_settings": {
                "application_name": "myapp-api",
                "jit": "off",       # Disable JIT for OLTP workloads
            },
            "prepared_statement_cache_size": 0,  # Required for PgBouncer transaction mode
        },
    )

async_session_maker = async_sessionmaker(
    engine,
    class_=AsyncSession,
    expire_on_commit=False,  # Prevent lazy loading after commit
)

async def get_db():
    async with async_session_maker() as session:
        try:
            yield session
            await session.commit()
        except Exception:
            await session.rollback()
            raise
```

## 27.3 Full-Text Search with PostgreSQL

```sql
-- Add a tsvector column for full-text search
ALTER TABLE products ADD COLUMN search_vector tsvector;

-- Populate the search vector
UPDATE products
SET search_vector = to_tsvector('english',
    coalesce(name, '') || ' ' ||
    coalesce(description, '') || ' ' ||
    coalesce(brand, '')
);

-- Create GIN index for fast full-text search
CREATE INDEX idx_products_search ON products USING GIN(search_vector);

-- Trigger to keep search_vector updated automatically
CREATE OR REPLACE FUNCTION products_search_vector_update() RETURNS TRIGGER AS $$
BEGIN
  NEW.search_vector = to_tsvector('english',
    coalesce(NEW.name, '') || ' ' ||
    coalesce(NEW.description, '') || ' ' ||
    coalesce(NEW.brand, '')
  );
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER products_search_vector_trigger
BEFORE INSERT OR UPDATE ON products
FOR EACH ROW EXECUTE FUNCTION products_search_vector_update();

-- Query with ranking
SELECT
    id,
    name,
    ts_rank(search_vector, query) AS rank
FROM products, to_tsquery('english', 'laptop & gaming') query
WHERE search_vector @@ query
  AND deleted_at IS NULL
ORDER BY rank DESC
LIMIT 20;
```

---

# 28. MLOPS & AI SYSTEM OPERATIONS

## 28.1 ML Pipeline Architecture

```
Data Sources
    │
    ▼
[Data Ingestion]  ← Batch (Airflow/Prefect) or Stream (Kafka + Flink)
    │
    ▼
[Feature Store]   ← Feast, Tecton, or custom Redis/PG store
    │           │
    │     [Offline Store]  — Historical features for training
    │     [Online Store]   — Low-latency features for inference
    ▼
[Training Pipeline]
    ├── Data validation (Great Expectations)
    ├── Feature engineering
    ├── Model training (sklearn, XGBoost, PyTorch, JAX)
    ├── Hyperparameter tuning (Optuna, Ray Tune)
    ├── Model evaluation (metrics, bias analysis)
    └── Model registry (MLflow, W&B)
    │
    ▼
[Model Registry]  ← Versioned models with metadata
    │
    ▼
[Deployment]
    ├── Batch inference (scheduled jobs)
    ├── Online inference (FastAPI + model server)
    └── Edge inference (ONNX, TensorFlow Lite)
    │
    ▼
[Monitoring]
    ├── Data drift (Evidently AI)
    ├── Model performance (real-time metrics)
    └── Alerts → Retrain trigger
```

## 28.2 Model Serving with FastAPI

```python
# inference/app.py — Production model serving
from contextlib import asynccontextmanager
from functools import lru_cache
import pickle
import numpy as np
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
import mlflow.sklearn
import structlog

logger = structlog.get_logger()

# Model registry — loaded once at startup
class ModelRegistry:
    def __init__(self):
        self._models: dict[str, Any] = {}

    def load(self, name: str, uri: str):
        logger.info("loading model", name=name, uri=uri)
        self._models[name] = mlflow.sklearn.load_model(uri)
        logger.info("model loaded", name=name)

    def predict(self, name: str, features: np.ndarray) -> np.ndarray:
        model = self._models.get(name)
        if model is None:
            raise ValueError(f"Model '{name}' not loaded")
        return model.predict(features)

registry = ModelRegistry()

@asynccontextmanager
async def lifespan(app: FastAPI):
    # Load models at startup
    registry.load("churn_predictor", "models:/churn_predictor/Production")
    registry.load("price_recommender", "models:/price_recommender/Staging")
    yield
    # Cleanup

app = FastAPI(title="ML Inference API", lifespan=lifespan)

class ChurnPredictionRequest(BaseModel):
    user_id: str
    days_since_last_purchase: int
    total_orders: int
    avg_order_value: float
    support_tickets_last_90d: int

class ChurnPredictionResponse(BaseModel):
    user_id: str
    churn_probability: float
    risk_tier: str   # low / medium / high
    model_version: str

@app.post("/v1/predict/churn", response_model=ChurnPredictionResponse)
async def predict_churn(request: ChurnPredictionRequest):
    features = np.array([[
        request.days_since_last_purchase,
        request.total_orders,
        request.avg_order_value,
        request.support_tickets_last_90d,
    ]])

    proba = registry.predict("churn_predictor", features)[0]

    risk_tier = "high" if proba > 0.7 else "medium" if proba > 0.3 else "low"

    logger.info(
        "churn prediction",
        user_id=request.user_id,
        churn_probability=float(proba),
        risk_tier=risk_tier,
    )

    return ChurnPredictionResponse(
        user_id=request.user_id,
        churn_probability=float(proba),
        risk_tier=risk_tier,
        model_version="1.3.2",
    )
```

## 28.3 Inference Optimization

```
Techniques for faster LLM/ML inference:
─────────────────────────────────────────
QUANTIZATION
  • INT8 / INT4 quantization: 2-4x memory reduction, minimal accuracy loss
  • Tools: bitsandbytes, GGUF (llama.cpp), AWQ, GPTQ

BATCHING
  • Dynamic batching: group concurrent requests, process together
  • Continuous batching: vLLM's PagedAttention for max GPU utilization

CACHING
  • KV Cache: Reuse attention cache for repeated prefixes (system prompts)
  • Semantic cache: Cache LLM responses for similar queries (GPTCache, Redis)
  • Embedding cache: Cache embeddings for unchanged documents

COMPILATION
  • torch.compile(): Fuse operations, optimize compute graph
  • TensorRT: NVIDIA-specific inference optimizer
  • ONNX Runtime: Cross-platform inference optimization

SERVING FRAMEWORKS
  • vLLM: Best for LLM serving, PagedAttention, continuous batching
  • TGI (Text Generation Inference): Hugging Face's production LLM server
  • Triton Inference Server: NVIDIA's multi-framework serving
  • BentoML: Framework-agnostic ML serving
```

---

# 29. EMAIL SYSTEMS

## 29.1 Transactional Email Architecture

```
Application → Job Queue (BullMQ/SQS) → Email Worker → Template Engine → Provider SDK
                                                                      │
                                                        ┌─────────────┴──────────────┐
                                                        │  AWS SES  │ SendGrid │ Resend│
                                                        └───────────┴──────────┴──────┘
                                                                      │
                                                               [Webhooks]
                                                                      │
                                                   Delivery/Open/Bounce/Complaint Events
                                                                      │
                                                          [Event Handler → DB update]
```

## 29.2 Email Service Implementation

```typescript
// services/email.service.ts
import { Resend } from 'resend';
import { render } from '@react-email/render';
import { WelcomeEmail } from '../emails/WelcomeEmail';
import { PasswordResetEmail } from '../emails/PasswordResetEmail';
import { logger } from '../shared/logger';

const resend = new Resend(process.env.RESEND_API_KEY);

interface SendEmailOptions {
  to: string | string[];
  subject: string;
  html: string;
  text?: string;
  replyTo?: string;
  tags?: Array<{ name: string; value: string }>;
}

class EmailService {
  private readonly fromAddress = 'MyApp <noreply@myapp.com>';

  async send(options: SendEmailOptions): Promise<string> {
    const { data, error } = await resend.emails.send({
      from: this.fromAddress,
      to: options.to,
      subject: options.subject,
      html: options.html,
      text: options.text,
      reply_to: options.replyTo,
      tags: options.tags,
    });

    if (error) {
      logger.error({ error, to: options.to, subject: options.subject }, 'Failed to send email');
      throw new Error(`Email send failed: ${error.message}`);
    }

    logger.info({ emailId: data!.id, to: options.to }, 'Email sent');
    return data!.id;
  }

  async sendWelcome(user: { email: string; name: string }): Promise<string> {
    const html = render(WelcomeEmail({ name: user.name }));
    return this.send({
      to: user.email,
      subject: `Welcome to MyApp, ${user.name}!`,
      html,
      tags: [{ name: 'category', value: 'welcome' }],
    });
  }

  async sendPasswordReset(user: { email: string; name: string }, resetUrl: string): Promise<string> {
    const html = render(PasswordResetEmail({ name: user.name, resetUrl }));
    return this.send({
      to: user.email,
      subject: 'Reset your MyApp password',
      html,
      tags: [{ name: 'category', value: 'password-reset' }],
    });
  }
}

export const emailService = new EmailService();
```

---

# 30. ADVANCED SECURITY PATTERNS

## 30.1 Content Security Policy (CSP)

```typescript
// middleware/security-headers.ts
import helmet from 'helmet';

export const securityHeaders = helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc:  ["'self'"],
      scriptSrc:   ["'self'", "'nonce-{NONCE}'"],   // Use nonces, not unsafe-inline
      styleSrc:    ["'self'", "'nonce-{NONCE}'", "https://fonts.googleapis.com"],
      fontSrc:     ["'self'", "https://fonts.gstatic.com"],
      imgSrc:      ["'self'", "data:", "https://cdn.myapp.com"],
      connectSrc:  ["'self'", "https://api.myapp.com"],
      frameSrc:    ["'none'"],
      objectSrc:   ["'none'"],
      baseUri:     ["'self'"],
      formAction:  ["'self'"],
      upgradeInsecureRequests: [],
    },
  },
  hsts: {
    maxAge: 31536000,
    includeSubDomains: true,
    preload: true,
  },
  referrerPolicy: { policy: 'strict-origin-when-cross-origin' },
});
```

## 30.2 API Security: Webhook Signature Verification

```typescript
// utils/webhook.ts — Verify that webhook payloads are authentic
import { createHmac, timingSafeEqual } from 'crypto';

export function verifyWebhookSignature(
  payload: string | Buffer,
  signature: string,
  secret: string,
  algorithm = 'sha256',
): boolean {
  const expectedSignature = createHmac(algorithm, secret)
    .update(payload)
    .digest('hex');

  const sigBuffer     = Buffer.from(signature, 'hex');
  const expectedBuffer = Buffer.from(expectedSignature, 'hex');

  if (sigBuffer.length !== expectedBuffer.length) return false;
  return timingSafeEqual(sigBuffer, expectedBuffer);
}

// Express route handler
router.post('/webhooks/stripe', express.raw({ type: 'application/json' }), (req, res) => {
  const sig = req.headers['stripe-signature'] as string;
  const payload = req.body as Buffer;

  if (!verifyWebhookSignature(payload, sig.split('=')[1], process.env.STRIPE_WEBHOOK_SECRET!)) {
    return res.status(400).json({ error: 'Invalid webhook signature' });
  }

  const event = JSON.parse(payload.toString());
  // Process event...
  res.json({ received: true });
});
```

## 30.3 Threat Modeling (STRIDE)

For every significant feature, perform a STRIDE analysis:

| Threat | Description | Example | Mitigation |
|---|---|---|---|
| **S**poofing | Impersonating another entity | Using another user's auth token | Strong auth, session binding |
| **T**ampering | Modifying data in transit or at rest | Modifying order total in request | Input validation, HMAC signing, DB integrity constraints |
| **R**epudiation | Denying an action was performed | User denies placing order | Immutable audit logs, digital signatures |
| **I**nformation Disclosure | Exposing sensitive data | Stack traces in errors, over-fetching | Sanitized errors, field-level auth, encryption |
| **D**enial of Service | Making service unavailable | Flooding API with requests | Rate limiting, CAPTCHA, auto-scaling |
| **E**levation of Privilege | Gaining unauthorized permissions | Accessing admin endpoints as viewer | RBAC, permission checks on every endpoint |

---

# 31. SERVERLESS ARCHITECTURE

## 31.1 AWS Lambda Best Practices

```typescript
// lambda/handlers/process-order.ts
import { SQSEvent, SQSRecord, Context } from 'aws-lambda';
import { DynamoDBClient } from '@aws-sdk/client-dynamodb';
import { DynamoDBDocumentClient, UpdateCommand } from '@aws-sdk/lib-dynamodb';
import { Logger } from '@aws-lambda-powertools/logger';
import { Tracer } from '@aws-lambda-powertools/tracer';
import { Metrics, MetricUnit } from '@aws-lambda-powertools/metrics';

// Initialize outside handler for reuse across warm invocations
const logger  = new Logger({ serviceName: 'order-processor' });
const tracer  = new Tracer({ serviceName: 'order-processor' });
const metrics = new Metrics({ namespace: 'OrderProcessor', serviceName: 'order-processor' });

const ddb = DynamoDBDocumentClient.from(
  new DynamoDBClient({}),
  { marshallOptions: { removeUndefinedValues: true } },
);

interface OrderPayload {
  orderId: string;
  userId: string;
  amount: number;
}

export const handler = async (event: SQSEvent, context: Context): Promise<void> => {
  logger.addContext(context);
  const failures: { itemIdentifier: string }[] = [];

  for (const record of event.Records) {
    try {
      await processRecord(record);
      metrics.addMetric('OrderProcessed', MetricUnit.Count, 1);
    } catch (err) {
      logger.error('Failed to process record', { messageId: record.messageId, err });
      metrics.addMetric('OrderProcessingFailed', MetricUnit.Count, 1);
      // Return as partial batch failure so SQS retries only failed messages
      failures.push({ itemIdentifier: record.messageId });
    }
  }

  metrics.publishStoredMetrics();

  if (failures.length > 0) {
    throw { batchItemFailures: failures };
  }
};

async function processRecord(record: SQSRecord): Promise<void> {
  const payload: OrderPayload = JSON.parse(record.body);

  await ddb.send(new UpdateCommand({
    TableName: process.env.ORDERS_TABLE!,
    Key: { orderId: payload.orderId },
    UpdateExpression: 'SET #status = :status, processedAt = :now',
    ExpressionAttributeNames: { '#status': 'status' },
    ExpressionAttributeValues: {
      ':status': 'PROCESSED',
      ':now': new Date().toISOString(),
      ':expected': 'PENDING',
    },
    ConditionExpression: '#status = :expected',  // Idempotency guard
  }));
}
```

## 31.2 Cold Start Optimization

```
Lambda Cold Start Reduction Strategies:
────────────────────────────────────────
LANGUAGE CHOICE
  • Go or Rust: 10-50ms cold start
  • Node.js:    100-500ms (smaller runtimes)
  • Python:     100-500ms
  • Java/JVM:   500ms-2s (avoid for latency-sensitive functions)

CODE OPTIMIZATION
  • Minimize package size (tree-shake, bundle only what's needed)
  • Move SDK client initialization OUTSIDE the handler function
  • Use Lambda Layers for large shared dependencies
  • Avoid loading secrets inside the handler — use parameter store at init

INFRASTRUCTURE
  • Provisioned Concurrency: Pre-warm N instances (eliminates cold starts, adds cost)
  • Lambda SnapStart (Java): Restore from snapshot — sub-100ms for JVM
  • ARM64 (Graviton2): 20% better price-performance than x86_64
  • Increase memory: Directly increases CPU allocation — reduces execution time
```

---

# 32. ADVANCED DEVOPS PATTERNS

## 32.1 Blue/Green Deployment

```yaml
# Blue/Green with AWS CodeDeploy and ECS
# appspec.yaml
version: 0.0
Resources:
  - TargetService:
      Type: AWS::ECS::Service
      Properties:
        TaskDefinition: <TASK_DEFINITION>
        LoadBalancerInfo:
          ContainerName: api
          ContainerPort: 3000
        PlatformVersion: LATEST
Hooks:
  - BeforeAllowTraffic: ValidateServiceFunction   # Health check before routing traffic
  - AfterAllowTraffic: PostDeploymentValidation   # Smoke tests after routing
```

## 32.2 GitOps with ArgoCD

```yaml
# argocd/application.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: myapp-production
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/myorg/myapp-gitops
    targetRevision: main
    path: environments/production
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      prune: true        # Delete resources removed from Git
      selfHeal: true     # Revert manual changes
    syncOptions:
      - CreateNamespace=true
      - PrunePropagationPolicy=foreground
      - RespectIgnoreDifferences=true
    retry:
      limit: 5
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
```

## 32.3 Observability Stack

```yaml
# docker-compose.observability.yml — Local observability stack
services:
  prometheus:
    image: prom/prometheus:latest
    ports: ["9090:9090"]
    volumes:
      - ./config/prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.retention.time=15d'

  grafana:
    image: grafana/grafana:latest
    ports: ["3001:3000"]
    environment:
      GF_SECURITY_ADMIN_PASSWORD: admin
      GF_AUTH_ANONYMOUS_ENABLED: "false"
    volumes:
      - grafana_data:/var/lib/grafana
      - ./config/grafana/dashboards:/etc/grafana/provisioning/dashboards
      - ./config/grafana/datasources:/etc/grafana/provisioning/datasources

  loki:
    image: grafana/loki:latest
    ports: ["3100:3100"]
    command: -config.file=/etc/loki/config.yaml
    volumes:
      - ./config/loki.yaml:/etc/loki/config.yaml
      - loki_data:/loki

  tempo:
    image: grafana/tempo:latest
    ports: ["3200:3200", "4317:4317"]
    command: -config.file=/etc/tempo/config.yaml
    volumes:
      - ./config/tempo.yaml:/etc/tempo/config.yaml

volumes:
  prometheus_data:
  grafana_data:
  loki_data:
```

---

# 33. ADVANCED TESTING PATTERNS

## 33.1 Test Data Management

```typescript
// tests/factories/user.factory.ts — Builder pattern for test data
import { faker } from '@faker-js/faker';
import { hash } from 'argon2';

interface UserFactoryOptions {
  email?: string;
  role?: 'viewer' | 'editor' | 'admin';
  verified?: boolean;
}

export async function createUserFactory(overrides: UserFactoryOptions = {}) {
  return {
    id:           faker.string.uuid(),
    email:        overrides.email ?? faker.internet.email().toLowerCase(),
    passwordHash: await hash('TestPassword123!'),
    name:         faker.person.fullName(),
    role:         overrides.role ?? 'viewer',
    emailVerifiedAt: overrides.verified !== false ? new Date() : null,
    createdAt:    new Date(),
    updatedAt:    new Date(),
    deletedAt:    null,
  };
}

// Seed database with test data
export async function seedTestDatabase(db: PrismaClient) {
  const adminUser = await db.user.create({
    data: await createUserFactory({ role: 'admin', email: 'admin@test.com' }),
  });

  const products = await db.product.createMany({
    data: Array.from({ length: 10 }, () => ({
      id:       faker.string.uuid(),
      name:     faker.commerce.productName(),
      price:    parseFloat(faker.commerce.price()),
      inStock:  faker.datatype.boolean(),
      sku:      faker.string.alphanumeric(8).toUpperCase(),
    })),
  });

  return { adminUser, products };
}
```

## 33.2 Contract Testing (Pact)

```typescript
// tests/contracts/user-api.consumer.test.ts
import { PactV3, MatchersV3 } from '@pact-foundation/pact';
import { getUserById } from '../../services/userApi';

const { like, string, uuid } = MatchersV3;

const provider = new PactV3({
  consumer: 'WebFrontend',
  provider: 'UserService',
  dir: './pacts',
});

describe('UserService API Contract', () => {
  it('returns a user by ID', () => {
    return provider
      .given('user with ID abc-123 exists')
      .uponReceiving('a request to get user abc-123')
      .withRequest({
        method: 'GET',
        path: '/api/v1/users/abc-123',
        headers: { Authorization: like('Bearer token') },
      })
      .willRespondWith({
        status: 200,
        headers: { 'Content-Type': 'application/json' },
        body: {
          data: {
            id:    uuid('abc-123'),
            email: string('user@example.com'),
            name:  string('John Doe'),
            role:  string('viewer'),
          },
        },
      })
      .executeTest(async (mockServer) => {
        const user = await getUserById('abc-123', { baseURL: mockServer.url });
        expect(user.id).toBe('abc-123');
        expect(user.email).toBeDefined();
      });
  });
});
```

## 33.3 Mutation Testing

```
Mutation testing verifies the quality of your tests by introducing small
bugs (mutations) into the code and checking that your tests catch them.

Tools:
• JavaScript/TypeScript: Stryker Mutator
• Python: mutmut, cosmic-ray
• Java: PITest
• Rust: cargo-mutants

Mutation Score = (Killed Mutations / Total Mutations) × 100

Targets:
• Core domain logic: ≥ 85% mutation score
• Service layer: ≥ 75%
• Utilities: ≥ 70%
• HTTP handlers: ≥ 60%

# Run Stryker
npx stryker run

# stryker.config.mjs
export default {
  packageManager: 'pnpm',
  reporters: ['html', 'clear-text', 'progress'],
  testRunner: 'vitest',
  coverageAnalysis: 'perTest',
  mutate: ['src/**/*.ts', '!src/**/*.test.ts', '!src/**/*.spec.ts'],
  thresholds: { high: 85, low: 70, break: 60 },
};
```

---

# 34. MICRO-FRONTEND ARCHITECTURE

## 34.1 Module Federation Setup

```javascript
// apps/shell/webpack.config.js — Host application
const { ModuleFederationPlugin } = require('webpack').container;

module.exports = {
  plugins: [
    new ModuleFederationPlugin({
      name: 'shell',
      remotes: {
        catalog:   'catalog@https://catalog.myapp.com/remoteEntry.js',
        checkout:  'checkout@https://checkout.myapp.com/remoteEntry.js',
        dashboard: 'dashboard@https://dashboard.myapp.com/remoteEntry.js',
      },
      shared: {
        react:        { singleton: true, requiredVersion: '^18.0.0' },
        'react-dom':  { singleton: true, requiredVersion: '^18.0.0' },
        'react-router-dom': { singleton: true },
      },
    }),
  ],
};

// apps/catalog/webpack.config.js — Remote (micro-frontend)
module.exports = {
  plugins: [
    new ModuleFederationPlugin({
      name: 'catalog',
      filename: 'remoteEntry.js',
      exposes: {
        './ProductList':   './src/components/ProductList',
        './ProductDetail': './src/components/ProductDetail',
      },
      shared: {
        react:       { singleton: true, requiredVersion: '^18.0.0' },
        'react-dom': { singleton: true },
      },
    }),
  ],
};
```

---

# 35. EDGE COMPUTING

## 35.1 Cloudflare Workers

```typescript
// workers/api-gateway/src/index.ts
export default {
  async fetch(request: Request, env: Env, ctx: ExecutionContext): Promise<Response> {
    const url = new URL(request.url);

    // Auth check at the edge — no origin round-trip
    const token = request.headers.get('Authorization')?.replace('Bearer ', '');
    if (!token && !isPublicPath(url.pathname)) {
      return new Response(
        JSON.stringify({ error: { code: 'UNAUTHORIZED', message: 'Authentication required' } }),
        { status: 401, headers: { 'Content-Type': 'application/json' } },
      );
    }

    // Rate limiting at edge via Cloudflare KV
    const clientIp = request.headers.get('CF-Connecting-IP') ?? 'unknown';
    const rateLimitKey = `rl:${clientIp}`;
    const current = parseInt(await env.RATE_LIMIT_KV.get(rateLimitKey) ?? '0');

    if (current >= 100) {
      return new Response(
        JSON.stringify({ error: { code: 'RATE_LIMIT_EXCEEDED' } }),
        { status: 429, headers: { 'Retry-After': '60' } },
      );
    }

    ctx.waitUntil(
      env.RATE_LIMIT_KV.put(rateLimitKey, String(current + 1), { expirationTtl: 60 }),
    );

    // Route to appropriate origin
    const origin = getOriginForPath(url.pathname, env);
    const originRequest = new Request(origin + url.pathname + url.search, request);

    return fetch(originRequest);
  },
} satisfies ExportedHandler<Env>;

interface Env {
  RATE_LIMIT_KV: KVNamespace;
  API_ORIGIN: string;
  ASSETS_ORIGIN: string;
}

function isPublicPath(pathname: string): boolean {
  return ['/api/v1/auth/login', '/api/v1/auth/register', '/health'].some(
    p => pathname.startsWith(p),
  );
}

function getOriginForPath(pathname: string, env: Env): string {
  return pathname.startsWith('/api/') ? env.API_ORIGIN : env.ASSETS_ORIGIN;
}
```

---

# 36. ADVANCED DEPLOYMENT PATTERNS

## 36.1 Canary Deployments

```yaml
# k8s/canary-deployment.yaml — Traffic splitting with Argo Rollouts
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: api-rollout
  namespace: production
spec:
  replicas: 10
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      containers:
        - name: api
          image: ghcr.io/myorg/api:v2.0.0
  strategy:
    canary:
      canaryService: api-canary-svc   # Routes canary traffic
      stableService: api-stable-svc  # Routes stable traffic
      trafficRouting:
        nginx:
          stableIngress: api-ingress
      steps:
        - setWeight: 5        # Send 5% to canary
        - pause: { duration: 10m }
        - analysis:
            templates:
              - templateName: error-rate-analysis
        - setWeight: 20
        - pause: { duration: 10m }
        - setWeight: 50
        - pause: { duration: 10m }
        - setWeight: 100      # Full rollout
      analysis:
        startingStep: 2
---
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: error-rate-analysis
spec:
  metrics:
    - name: error-rate
      interval: 2m
      failureLimit: 1
      provider:
        prometheus:
          address: http://prometheus:9090
          query: |
            sum(rate(http_requests_total{service="api",status=~"5.."}[2m]))
            /
            sum(rate(http_requests_total{service="api"}[2m]))
      successCondition: result[0] < 0.01   # Fail if error rate > 1%
```

---

# 37. COMPREHENSIVE CODING STANDARDS REFERENCE

## 37.1 TypeScript Standards

```typescript
// ✅ Always prefer explicit types over inference for public APIs
// ✅ Use `interface` for object shapes, `type` for unions/intersections/primitives
// ✅ Never use `any` — use `unknown` if type is truly unknown, then narrow
// ✅ Use `const` assertions for literal types
// ✅ Enable strict mode in tsconfig.json

// tsconfig.json — Strict configuration
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "forceConsistentCasingInFileNames": true,
    "moduleResolution": "Bundler",
    "target": "ES2022",
    "lib": ["ES2022"],
    "allowImportingTsExtensions": true,
    "verbatimModuleSyntax": true
  }
}

// Type-safe environment variables
import { z } from 'zod';

const envSchema = z.object({
  DATABASE_URL:               z.string().url(),
  REDIS_URL:                  z.string().url(),
  JWT_SECRET:                 z.string().min(32),
  PORT:                       z.coerce.number().default(3000),
  NODE_ENV:                   z.enum(['development', 'test', 'production']),
  LOG_LEVEL:                  z.enum(['debug', 'info', 'warn', 'error']).default('info'),
  ALLOWED_ORIGINS:            z.string().transform(s => s.split(',')).default(''),
});

export type Env = z.infer<typeof envSchema>;

const parsed = envSchema.safeParse(process.env);
if (!parsed.success) {
  console.error('❌ Invalid environment variables:\n', parsed.error.format());
  process.exit(1);
}

export const env: Env = parsed.data;
```

## 37.2 Python Standards

```python
# pyproject.toml — Standardized Python project configuration
[tool.ruff]
target-version = "py312"
line-length = 100
select = [
    "E",   # pycodestyle errors
    "W",   # pycodestyle warnings
    "F",   # pyflakes
    "I",   # isort
    "B",   # flake8-bugbear
    "C4",  # flake8-comprehensions
    "UP",  # pyupgrade
    "S",   # bandit security
    "N",   # pep8-naming
    "ANN", # annotations
]
ignore = ["ANN101", "ANN102"]

[tool.mypy]
python_version = "3.12"
strict = true
warn_unused_ignores = true
warn_return_any = true
disallow_untyped_defs = true
```

```python
# Python typing best practices
from typing import TypeVar, Generic, Protocol, runtime_checkable
from collections.abc import AsyncIterator

T = TypeVar('T')
ID = TypeVar('ID')

@runtime_checkable
class Repository(Protocol[T, ID]):
    """Generic repository protocol"""
    async def find_by_id(self, id: ID) -> T | None: ...
    async def save(self, entity: T) -> T: ...
    async def delete(self, id: ID) -> None: ...

# Prefer structural typing via Protocols over abstract base classes
# Use `|` for unions (Python 3.10+) instead of Optional/Union
# Use `from __future__ import annotations` for forward references when needed
```

---

# 38. OPERATIONAL EXCELLENCE

## 38.1 Runbook Template

```markdown
# Runbook: [Service Name] — [Scenario Title]

## Overview
Brief description of what this runbook covers and when to use it.

## Severity: P1 / P2 / P3

## Alert Description
What alert triggers this runbook.

## Immediate Actions (First 5 minutes)
1. Acknowledge the alert in PagerDuty
2. Join the incident Slack channel: #incidents
3. Check the status dashboard: https://status.myapp.com
4. Run initial diagnostics:
   ```bash
   kubectl get pods -n production | grep api
   kubectl logs -n production -l app=api --tail=100
   ```

## Diagnosis Steps

### Step 1: Check Error Rate
```bash
# Query Prometheus
curl -s "http://prometheus:9090/api/v1/query?query=rate(http_requests_total{status=~'5..'}[5m])"
```

### Step 2: Check Database Connectivity
```bash
kubectl exec -n production deployment/api -- node -e "
  const { Pool } = require('pg');
  const pool = new Pool({ connectionString: process.env.DATABASE_URL });
  pool.query('SELECT 1').then(() => console.log('DB OK')).catch(console.error);
"
```

## Resolution Steps

### Scenario A: High error rate due to DB connection exhaustion
1. Check connection count: `SELECT count(*) FROM pg_stat_activity;`
2. If connections > 90% of max, scale down workers temporarily
3. Identify leaking connections: check slow queries in pg_stat_activity
4. Restart affected pods: `kubectl rollout restart deployment/api -n production`

### Scenario B: Memory leak — OOM kills
1. Check memory trend: Grafana → API Memory Usage dashboard
2. Identify leaking requests via heapdum: `kubectl exec ... -- node --inspect`
3. Scale up replicas to reduce per-instance load
4. Roll back to previous version if memory leak is in recent release

## Escalation
- Escalate to: [Senior SRE Name] after 15 minutes if unresolved
- Engineering contact: #on-call Slack channel

## Post-Incident
- File incident report within 24 hours
- Schedule blameless post-mortem within 48 hours
- Create follow-up tickets for identified root causes
```

---

# 39. FINTECH & COMPLIANCE ENGINEERING

## 39.1 Financial Transaction Patterns

```typescript
// Idempotent payment processing — critical for financial systems
interface PaymentRequest {
  idempotencyKey: string;    // Client-generated UUID — safe to retry
  orderId: string;
  amount: number;            // In minor currency units (cents)
  currency: string;          // ISO 4217 (USD, EUR, GBP)
  paymentMethodId: string;
}

class PaymentService {
  async processPayment(req: PaymentRequest): Promise<PaymentResult> {
    // Check idempotency cache first
    const cached = await this.redis.get(`payment:idempotency:${req.idempotencyKey}`);
    if (cached) {
      return JSON.parse(cached);  // Return same result for duplicate request
    }

    // Acquire distributed lock to prevent concurrent duplicate processing
    const lock = await this.redlock.acquire(
      [`payment:lock:${req.orderId}`],
      5000,  // 5 second TTL
    );

    try {
      // Check database for existing payment record
      const existing = await this.paymentRepo.findByIdempotencyKey(req.idempotencyKey);
      if (existing) return existing;

      // Process payment atomically
      const result = await this.db.transaction(async (tx) => {
        // Deduct from account / charge payment method
        const charge = await this.stripeClient.paymentIntents.create({
          amount:   req.amount,
          currency: req.currency.toLowerCase(),
          payment_method: req.paymentMethodId,
          confirm: true,
          idempotency_key: req.idempotencyKey,
        });

        // Record in our database
        const payment = await this.paymentRepo.create(tx, {
          id:               ulid(),
          idempotencyKey:   req.idempotencyKey,
          orderId:          req.orderId,
          externalId:       charge.id,
          amount:           req.amount,
          currency:         req.currency,
          status:           'SUCCEEDED',
          processedAt:      new Date(),
        });

        // Update order status
        await this.orderRepo.updateStatus(tx, req.orderId, 'PAID');

        return payment;
      });

      // Cache result for idempotency (24 hours)
      await this.redis.setex(
        `payment:idempotency:${req.idempotencyKey}`,
        86400,
        JSON.stringify(result),
      );

      return result;
    } finally {
      await lock.release();
    }
  }
}
```

## 39.2 Audit Log System

```sql
-- Immutable audit log table (append-only, no updates or deletes allowed)
CREATE TABLE audit_logs (
    id           BIGSERIAL PRIMARY KEY,
    event_type   TEXT NOT NULL,             -- e.g., 'user.password_changed'
    actor_id     UUID,                       -- Who performed the action
    actor_type   TEXT,                       -- 'user', 'system', 'admin'
    resource_id  UUID,                       -- What was acted upon
    resource_type TEXT,                      -- 'order', 'user', 'payment'
    old_values   JSONB,                      -- Previous state (for updates)
    new_values   JSONB,                      -- New state
    metadata     JSONB DEFAULT '{}',         -- IP, user agent, request ID
    occurred_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- No UPDATE or DELETE allowed on this table
-- Implement via: DB role with only INSERT + SELECT permissions
-- Or: PostgreSQL trigger that prevents modifications

CREATE OR REPLACE RULE audit_logs_no_update AS ON UPDATE TO audit_logs
    DO INSTEAD NOTHING;
CREATE OR REPLACE RULE audit_logs_no_delete AS ON DELETE TO audit_logs
    DO INSTEAD NOTHING;

CREATE INDEX idx_audit_logs_actor   ON audit_logs (actor_id, occurred_at DESC);
CREATE INDEX idx_audit_logs_resource ON audit_logs (resource_type, resource_id, occurred_at DESC);
```

---

*This document represents the complete engineering standards, best practices, and operational guidelines for autonomous AI-assisted software engineering. It should be treated as a living document, updated as the technology landscape evolves and as new patterns and practices emerge.*

*Version 2.0.0 — Last updated 2026-07-24*
