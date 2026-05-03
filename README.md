# BFF

Technical design for a channel-aware Backend-for-Frontend (BFF) that integrates Quotation and Payment microservices for Customer and Agent portals.

## BFF Service Design Summary

This solution defines a dual-channel BFF architecture:
- Customer BFF for self-service purchase journeys
- Agent BFF for assisted purchase flows with policy-governed actions

The BFF is implemented with ASP.NET Core 10 and deployed on Microsoft Azure. It provides orchestration across quote creation, pricing, submission, payment initiation, and payment confirmation while keeping portal contracts stable and channel-specific.

## Customer BFF vs Agent BFF

| Aspect | Customer Portal BFF | Agent Portal BFF |
|---|---|---|
| Primary user | End-customer | Licensed agent acting for customer |
| Main goal | Self-service purchase | Assisted purchase on behalf of customer |
| API payloads | Simplified, minimal fields | Richer payloads for assisted workflows |
| Authorization model | Strict self-access (own data) | Role + policy checks for delegated actions |
| Supported actions | Standard quote and payment flow | Advanced quote updates, delegated operations, optional refund flows |
| Audit requirements | Standard business audit | Enhanced audit with agent identity and action reason |
| UX/response style | Customer-friendly statuses and guidance | Operational statuses with additional control context |

In short: Customer BFF optimizes for simplicity and safety, while Agent BFF optimizes for controlled flexibility and stronger governance.

## Architecture Highlights

- Azure API Management and Application Gateway (WAF) at the edge
- Channel-isolated Customer and Agent BFF services on AKS
- REST integration with Quotation and Payment microservices
- Tokenized payment flow via Payment service and external payment gateway
- Core flow coverage from quote creation to payment confirmation

## Consistency and Integrity

- Idempotency keys for quote submit and payment confirm operations
- Optimistic concurrency checks for quote mutation safety
- Eventual consistency across quote and payment lifecycle
- Reconciliation process to correct quote-payment state mismatches

## Security and PII Compliance

- OAuth 2.1/OIDC with short-lived JWT access tokens
- RBAC + ABAC authorization for customer and agent permissions
- TLS in transit and mTLS for service-to-service calls
- Encryption at rest with KMS-managed keys and key rotation
- Payment tokenization and strict PII redaction in logs

## Observability and Operations

- OpenTelemetry traces with end-to-end correlation IDs
- Azure Monitor, Application Insights, and Log Analytics integration
- Request latency/error metrics, conversion metrics, payment success metrics
- SLO-based alerts and runbooks for payment, auth, and reconciliation incidents

## Deployment Strategy

- ASP.NET Core 10 container workloads on Azure Kubernetes Service (AKS)
- API front door via APIM and Application Gateway with WAF
- Azure Key Vault, managed identities, and private networking controls
- CI/CD via Azure DevOps Pipelines or GitHub Actions with DevSecOps gates

## Artifacts

- [BFF Solution Design](docs/bff-solution-design.md)
- [Core Flow Diagram](docs/bff-solution-design.md#core-flow-diagram)
- [Architecture Diagram](docs/bff-solution-design.md#10-architecture-diagram-mermaid)
