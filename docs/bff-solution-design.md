# BFF Solution Design for Customer Portal and Agent Portal

## 1. Executive Summary
This design introduces a channel-aware Backend for Frontend (BFF) layer that integrates existing Quotation and Payment microservices to support tailored quotation experiences for Customer Portal and Agent Portal.

The architecture keeps each portal experience independent while reusing domain services through stable, versioned REST APIs. It prioritizes:
- Scalability through stateless BFF services, autoscaling, and cache-first reads
- Resiliency via idempotency, retries with backoff, circuit breakers, and reconciliation workflows
- Maintainability through clear service boundaries, API versioning, and policy-driven authorization
- Security and privacy by zero-trust controls, tokenization for payment flows, encryption in transit/at rest, and PII minimization
- Operability with end-to-end tracing, SLO-based alerting, and production runbooks

## 2. Scope and Assumptions
### In Scope
- BFF design for Customer Portal and Agent Portal
- Integration patterns with existing Quotation and Payment microservices
- Authentication, authorization, security, privacy, observability, deployment, and DevSecOps strategy
- Data consistency/integrity strategy for quotation + payment-linked journeys

### Out of Scope
- Rebuilding Quotation or Payment microservices
- Frontend UI implementation details
- Card data processing internals inside a PCI payment provider

### Explicit Assumptions
1. Quotation and Payment services already exist and expose REST APIs.
2. Payment processing is performed by an external PCI-compliant payment gateway (tokenization/hosted fields/checkouts).
3. BFF should never handle raw PAN/CVV; only payment tokens, payment intent IDs, and masked metadata.
4. Portals have different requirements:
- Customer Portal: simplified quote generation, transparent pricing, self-service payment confirmation
- Agent Portal: advanced quote controls, overrides (policy-governed), assisted payment operations, audit-heavy workflows
5. Identity provider (IdP) supports OAuth 2.1 / OpenID Connect and issues JWT access tokens.
6. Regional data residency requirements apply for PII and payment-related metadata.

### Assumed Existing Endpoints
#### Quotation Service (assumed)
- `POST /v1/quotes` create quote draft
- `GET /v1/quotes/{quoteId}` retrieve quote
- `PATCH /v1/quotes/{quoteId}` update quote version (optimistic locking)
- `POST /v1/quotes/{quoteId}/price` compute price/premium
- `POST /v1/quotes/{quoteId}/submit` finalize quote
- `GET /v1/quotes?customerId=...&status=...` list/search quotes

#### Payment Service (assumed)
- `POST /v1/payment-intents` create payment intent linked to quote
- `GET /v1/payment-intents/{intentId}` get payment intent status
- `POST /v1/payments/confirm` confirm payment using gateway token
- `GET /v1/payments/{paymentId}` payment details/status
- `POST /v1/payments/{paymentId}/refund` refund
- `POST /v1/webhooks/payment-gateway` gateway webhook receiver

## 3. Functional and Non-functional Requirements Mapping
### Functional Requirements
1. Generate and manage tailored quotations for customer and agent channels.
2. Price and submit quotes through Quotation service.
3. Initiate and confirm quote-related payments through Payment service and external gateway.
4. Expose channel-specific payload shapes while preserving core domain consistency.
5. Enforce role-aware actions (customer, agent, supervisor, admin).

### Non-functional Requirements and Targets
- Availability: 99.95% BFF API monthly availability
- Latency:
  - p95 read endpoints < 300 ms (cache-hit)
  - p95 quote pricing flow < 1.2 s
  - p95 payment initiation < 800 ms (excluding external gateway UI interactions)
- Scalability: horizontal scale to 10x normal peak within 10 minutes
- Durability: no loss of committed quote/payment state; event/outbox backed by durable store
- Security: zero critical vulnerabilities in production images; mTLS and encryption standards enforced
- Auditability: immutable audit trail for quote overrides and payment status transitions

## 4. Architecture Overview
### Logical Components
1. API Gateway
- TLS termination, WAF, rate limiting, bot controls, JWT validation pre-checks
2. Channel BFF Layer
- `customer-bff`: optimized for self-service, minimal fields, guided flows
- `agent-bff`: enriched data, advanced actions, stronger policy checks
3. Shared BFF Platform Capabilities
- AuthN/AuthZ middleware (token validation + policy engine)
- Aggregation/orchestration module
- Response shaping and backward-compatible API versioning
- Idempotency service and request deduplication store
- Distributed cache (quote snapshots, read models)
- Audit logger and PII redaction filter
4. Domain Services
- Quotation microservice
- Payment microservice
5. External Systems
- Payment Gateway (PCI zone)
- IdP
- Observability stack (logs/metrics/traces/alerts)

### Physical Topology
- Deployed in Kubernetes across at least 2 availability zones
- BFF pods stateless; Redis and message broker as managed services
- Private service-to-service network with mTLS and network policies
- Public ingress only through API Gateway

## 5. API and Integration Design
### BFF API Principles (REST)
- Resource-oriented endpoints and HTTP semantics
- Versioned contract (`/api/v1/...`) with additive evolution
- Idempotency keys for non-idempotent operations (`POST` quote submit/payment confirm)
- ETag / If-Match for optimistic concurrency where relevant
- Consistent error envelope with machine-readable codes and correlation IDs

### Proposed BFF Endpoints
#### Customer BFF
- `POST /api/v1/customer/quotes`
- `GET /api/v1/customer/quotes/{quoteId}`
- `POST /api/v1/customer/quotes/{quoteId}/price`
- `POST /api/v1/customer/quotes/{quoteId}/checkout-session`
- `POST /api/v1/customer/payments/confirm`
- `GET /api/v1/customer/quotes/{quoteId}/status`

#### Agent BFF
- `POST /api/v1/agent/quotes`
- `PATCH /api/v1/agent/quotes/{quoteId}`
- `POST /api/v1/agent/quotes/{quoteId}/price`
- `POST /api/v1/agent/quotes/{quoteId}/submit`
- `POST /api/v1/agent/quotes/{quoteId}/payment-intents`
- `GET /api/v1/agent/quotes?customerId=...&status=...`

### Integration Flow (Happy Path)
1. Portal calls BFF with JWT + correlation ID.
2. BFF validates token/scope/role and applies policy checks.
3. BFF orchestrates Quotation operations (`create`, `price`, `submit`).
4. BFF requests Payment intent from Payment service.
5. Payment service interacts with external gateway; returns tokenized intent/session reference.
6. Portal completes payment via gateway-hosted UI or tokenized method.
7. BFF confirms payment through Payment service.
8. BFF returns consolidated quote + payment status.

### Resilience in Integration
- Timeouts per hop with bounded retries and jittered exponential backoff
- Circuit breaker around Payment and Quotation dependencies
- Fallback reads from cache for non-critical GET endpoints
- Dead-letter queue for failed async reconciliation events

## 6. Data Consistency and Integrity Strategy
### Consistency Model
- Synchronous consistency for quote mutations within Quotation service boundaries
- Eventual consistency across Quotation and Payment services
- BFF uses orchestration + saga state transitions for cross-service business process

### Integrity Controls
1. Idempotency
- Require `Idempotency-Key` for `submit` and `payments/confirm`
- Store request hash + response reference with TTL
2. Optimistic Locking
- Quotation updates use version/ETag checks to avoid lost updates
3. Outbox + Event Relay
- Quotation and Payment services publish reliable domain events (`QuoteSubmitted`, `PaymentConfirmed`, `PaymentFailed`)
4. Reconciliation Jobs
- Scheduled and event-triggered reconciliation compares quote status vs payment status and auto-heals mismatches
5. Compensating Actions
- If payment fails after quote submission window, mark quote as `PENDING_PAYMENT` or `PAYMENT_FAILED` with retry policy

### Suggested State Transitions
- Quote: `DRAFT -> PRICED -> SUBMITTED -> (PENDING_PAYMENT) -> ACTIVE | EXPIRED`
- Payment: `INITIATED -> AUTHORIZED -> CAPTURED | FAILED | REFUNDED`

## 7. Security and Privacy Strategy
### Authentication Strategy
- OAuth 2.1 + OIDC with JWT access tokens issued by enterprise IdP
- Short-lived access tokens (5-15 minutes), rotating refresh tokens for trusted clients
- Token audience and issuer validation at gateway and BFF
- mTLS for service-to-service trust inside cluster/mesh

### Authorization Strategy
- Hybrid RBAC + ABAC
- Roles: `customer`, `agent`, `agent_supervisor`, `admin`
- ABAC policies include region, channel, quote ownership, override reason, risk flags
- Fine-grained scopes (examples):
  - `quotes:read:self`, `quotes:write:self`
  - `quotes:write:any` (agent/supervisor)
  - `payments:create`, `payments:confirm`, `payments:refund`
- Policy engine (e.g., OPA/Cedar-compatible approach) for centralized, testable authorization decisions

### PII and Payment Data Controls
1. Data Minimization
- BFF only stores required identifiers and masked fields
- No raw cardholder data in BFF logs, payload persistence, or caches
2. Encryption in Transit
- TLS 1.2+ external, mTLS internal, strong cipher suites
3. Encryption at Rest
- AES-256 encryption for databases, object storage, backups, and queues
- Envelope encryption with KMS/HSM-managed keys, periodic key rotation
4. Tokenization
- Payment instrument tokenization at gateway/Payment service boundary
- BFF handles token references only
5. Data Classification and Retention
- PII tagged fields with retention schedules and purge workflows
- Right-to-erasure support where legally applicable
6. Logging and Redaction
- Structured logs with deterministic masking/redaction of PII/payment metadata

### Additional Security Best Practices
- WAF + API schema validation to prevent injection/abuse
- DDoS protections and adaptive rate limits per client and per identity
- Secrets from vault manager, no static credentials in code or config
- Continuous SAST/DAST/SCA and container/image signing + provenance checks

## 8. Observability and SRE Strategy
### Telemetry Standards
- OpenTelemetry for traces/metrics/log correlation
- Correlation ID propagated from portal to all downstream calls

### Metrics (Key Examples)
- Request rate, error rate, latency by endpoint/channel/tenant
- Quote conversion funnel metrics (`DRAFT -> SUBMITTED -> ACTIVE`)
- Payment success/failure ratio by gateway response code
- Idempotency dedup hits and reconciliation correction counts

### Logging
- Structured JSON logs with severity, request ID, subject ID, policy decision, downstream status
- PII-safe logging with enforced redaction middleware

### Tracing
- End-to-end distributed traces across Gateway -> BFF -> Quotation/Payment -> Gateway callback paths

### SLO/SLI and Alerts
- SLOs tied to availability, p95 latency, and payment confirmation success
- Multi-window burn-rate alerts
- Alert routing with runbooks and escalation matrix

### Operational Readiness
- Runbooks for payment gateway outages, latency spikes, reconciliation drift, and token verification errors
- Synthetic checks for critical customer and agent journeys
- Game days for failure injection and recovery validation

## 9. Deployment and DevSecOps Strategy
### Deployment Topology
- Kubernetes with separate namespaces/environments (`dev`, `test`, `staging`, `prod`)
- Blue/green or canary deployments for BFF
- HPA based on CPU + request latency + queue depth
- Multi-AZ production; optional active-active multi-region for high resilience

### CI/CD Pipeline (Secure-by-Default)
1. PR checks: lint, unit/integration tests, contract tests
2. Security gates: SAST, SCA, secret scanning, IaC scanning
3. Build signed immutable container images and SBOM generation
4. Progressive delivery with automated rollback on SLO regression
5. Post-deploy smoke and synthetic journey tests

### Infrastructure as Code
- Terraform/Bicep/CloudFormation (platform standard)
- Policy-as-code for network policies, IAM least privilege, and admission controls

## 10. Risks and Mitigations
1. Risk: Payment gateway latency/outage affects conversion.
- Mitigation: timeout/circuit breaker, graceful pending state, retry and async reconciliation, multi-acquirer strategy (future).

2. Risk: Authorization complexity for agent overrides introduces policy drift.
- Mitigation: centralized policy engine, policy tests, signed policy bundles, audit review cadence.

3. Risk: Eventual consistency causes temporary status mismatches.
- Mitigation: explicit state machine, reconciliation jobs, user-visible status messaging, idempotent retries.

4. Risk: PII leakage in logs/analytics.
- Mitigation: redaction middleware, schema-based logging contracts, DLP scanning, least-privilege log access.

5. Risk: API evolution breaks portal clients.
- Mitigation: strict versioning, backward-compatible changes, consumer-driven contract testing.

## 11. Architecture Diagram (Mermaid)
```mermaid
flowchart LR
    subgraph Channels[Client Channels]
      CP[Customer Portal]
      AP[Agent Portal]
    end

    AGW[API Gateway\nWAF, Rate Limit, JWT Precheck]

    subgraph BFFLayer[BFF Layer]
      CBFF[Customer BFF\nREST /api/v1/customer/*]
      ABFF[Agent BFF\nREST /api/v1/agent/*]
      POL[Policy Engine\nRBAC + ABAC]
      IDEMP[Idempotency Store]
      CACHE[(Distributed Cache)]
      AUDIT[(Audit Log Stream)]
    end

    subgraph Domain[Domain Microservices]
      QMS[Quotation Service]
      PMS[Payment Service]
      BUS[(Event Bus / Outbox Relay)]
    end

    IDP[Identity Provider\nOIDC/OAuth 2.1]
    PG[External Payment Gateway\nPCI Zone]
    OBS[(Observability\nLogs Metrics Traces Alerts)]

    CP -->|HTTPS + JWT| AGW
    AP -->|HTTPS + JWT| AGW
    AGW --> CBFF
    AGW --> ABFF

    CBFF --> POL
    ABFF --> POL
    CBFF --> IDEMP
    ABFF --> IDEMP
    CBFF --> CACHE
    ABFF --> CACHE

    CBFF -->|Quote APIs| QMS
    ABFF -->|Quote APIs + Overrides| QMS
    CBFF -->|Payment Intent/Confirm| PMS
    ABFF -->|Payment Intent/Confirm/Refund| PMS

    PMS -->|Tokenized Payment Calls| PG
    PG -->|Webhook Events| PMS

    QMS --> BUS
    PMS --> BUS
    BUS -->|Reconciliation Events| CBFF
    BUS -->|Reconciliation Events| ABFF

    AGW -->|Token introspection/JWKS| IDP
    CBFF --> OBS
    ABFF --> OBS
    QMS --> OBS
    PMS --> OBS
    AGW --> OBS

    CBFF --> AUDIT
    ABFF --> AUDIT
```

  ### Diagram Coverage Checklist (Mandatory Interactions)
  - Portal channels (Customer and Agent) call BFF through API Gateway.
  - BFF integrates with Quotation microservice for quote lifecycle actions.
  - BFF integrates with Payment microservice for payment intent, confirm, and refund actions.
  - Payment microservice integrates with external Payment Gateway for tokenized payment processing.
  - Payment Gateway sends webhook events back to Payment microservice.
  - Cross-service state synchronization flows through event bus and reconciliation events to BFF.
  - Identity provider supports token/JWKS validation for authenticated access.
  - Observability pipeline receives telemetry from gateway, BFF, and both microservices.

## 12. Evaluation Criteria Alignment
### Scalability
- Stateless BFF services with autoscaling and cache-assisted reads
- Decoupled async event processing for high-load status reconciliation

### Resiliency
- Circuit breakers, retries, idempotency, and compensating workflows
- Multi-AZ deployment with progressive delivery and auto rollback

### Maintainability
- Channel-specific BFF boundaries and stable versioned REST contracts
- Centralized policy and shared platform components reduce duplication

### REST Principles
- Resource-oriented endpoints, HTTP verb semantics, consistent error models, versioned APIs

### DevSecOps
- Security-by-default CI/CD gates, signed artifacts, SBOM, policy-as-code, continuous verification

### Practical Innovation
- Policy-as-code authorization with auditable decisions
- Reconciliation-driven operational model for cross-service reliability
- Strong PII/payment safeguards while preserving user experience and throughput
