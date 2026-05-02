# BFF

Technical design for a channel-aware Backend-for-Frontend (BFF) that integrates Quotation and Payment microservices for Customer and Agent portals.

## BFF Service Design Summary

This solution defines a dual-channel BFF architecture:
- Customer BFF for self-service purchase journeys
- Agent BFF for assisted purchase flows with policy-governed actions

The BFF provides orchestration across quote creation, pricing, submission, payment initiation, and payment confirmation while keeping the portal contracts stable and channel-specific.

## Architecture Highlights

- API Gateway with WAF, rate limiting, and JWT pre-validation
- Stateless BFF services with orchestration, response shaping, and API versioning
- Integration with Quotation and Payment microservices via REST
- External payment gateway interaction through Payment service tokenized flows
- Event-driven reconciliation for cross-service consistency

## Consistency and Integrity

- Idempotency keys for quote submit and payment confirm operations
- Optimistic concurrency control for quote updates (ETag/version)
- Saga-style orchestration with compensating handling for payment failure
- Outbox/event relay plus scheduled reconciliation jobs to resolve state drift

## Security and PII Compliance

- OAuth 2.1/OIDC with short-lived JWT access tokens
- RBAC + ABAC authorization for customer and agent permissions
- TLS in transit and mTLS for service-to-service calls
- Encryption at rest with KMS-managed keys and key rotation
- Payment tokenization and strict PII redaction in logs

## Observability and Operations

- OpenTelemetry traces with end-to-end correlation IDs
- Structured logs, golden signals, and business funnel metrics
- SLO-based alerts with burn-rate monitoring
- Runbooks and synthetic journey checks for proactive issue detection

## Deployment Strategy

- Kubernetes-based deployment across multiple availability zones
- Horizontal autoscaling and progressive delivery (canary/blue-green)
- DevSecOps pipeline with SAST, SCA, secret scanning, IaC scanning, and signed artifacts

## Artifacts

- [Generated BFF Solution Design](docs/bff-solution-design.md)
- [Architecture Diagram Section](docs/bff-solution-design.md#11-architecture-diagram-mermaid)
- [Solution Architecture Agent](.github/agents/solution-architecture.agent.md)
- [Solution Architecture Skill](.github/skills/solution-architecture-design/SKILL.md)
