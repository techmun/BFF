# BFF Solution Design 

## 1. Objective
Design a BFF that integrates existing Quotation and Payment microservices for two channels:
- Customer Portal: end-user buys policy directly.
- Agent Portal: agent buys policy on behalf of customer.

The BFF must provide channel-tailored APIs, secure orchestration, and reliable quote-to-payment processing.
Technology baseline: ASP.NET Core 10 BFF services deployed on Microsoft Azure.

## 2. Scope and Assumptions
### In Scope
- Frontend to BFF integration
- BFF to Quotation and Payment microservice integration
- Security, consistency, observability, deployment strategy for BFF

### Out of Scope
- Internal implementation of Quotation and Payment microservices
- Frontend UI implementation details

### Assumptions
- Quotation and Payment microservices already exist.
- Payment microservice connects to an external PCI-compliant payment gateway.
- Identity is provided by enterprise OIDC/OAuth 2.1 provider.
- BFF APIs are implemented using ASP.NET Core 10 Web API.

## 3. Assumed Microservice Endpoints
These are practical endpoint assumptions used by the BFF.

### Quotation Microservice
- POST /quotes
  - Description: Create a new quote draft from customer or agent input.
- GET /quotes/{quoteId}
  - Description: Retrieve quote details, status, version, and payable summary.
- PATCH /quotes/{quoteId}
  - Description: Update editable quote fields before submission.
- POST /quotes/{quoteId}/price
  - Description: Trigger pricing/premium calculation for the current quote data.
- POST /quotes/{quoteId}/submit
  - Description: Finalize quote for purchase and lock business-critical fields.
- GET /quotes?customerId=&status=
  - Description: Search quotes by customer and lifecycle status for listing screens.

### Payment Microservice
- POST /payment-intents
  - Description: Create a payment intent linked to a submitted quote.
- GET /payment-intents/{intentId}
  - Description: Retrieve latest intent state before payment confirmation.
- POST /payments/confirm
  - Description: Confirm payment completion using gateway token or callback result.
- GET /payments/{paymentId}
  - Description: Retrieve payment status, timestamps, and failure reason if any.
- POST /payments/{paymentId}/refund
  - Description: Initiate partial or full refund for eligible paid policies.
- POST /payments/webhooks/gateway
  - Description: Receive asynchronous payment events from the external gateway.

## 4. BFF Integration Design (Frontend <> BFF <> Microservices)
### Channel Behavior
- Customer BFF API returns simplified quote and checkout data, no privileged operations.
- Agent BFF API returns richer quote controls and agent-only actions with stricter authorization and audit.
- Both BFF APIs are implemented as separate ASP.NET Core 10 services to keep channel contracts isolated.

### Customer Portal BFF vs Agent Portal BFF
| Aspect | Customer Portal BFF | Agent Portal BFF |
|---|---|---|
| User context | Authenticated policy buyer | Authenticated insurance agent acting for a customer |
| Business objective | Fast self-service quote-to-buy journey | Assisted quote-to-buy journey with operational controls |
| API contract design | Minimal fields, simplified response model | Expanded fields, richer workflow/state context |
| Authorization policy | Self-only data access and actions | Delegated actions gated by RBAC + ABAC policy rules |
| Allowed operations | Create quote, price, submit, pay, check status | Create/update/price/submit for customer, initiate/confirm payment, controlled refund paths |
| Validation strictness | Guided validations for user input quality | Additional compliance and override validations |
| Audit and traceability | Standard transaction audit | Enhanced audit with agent id, acting-on-behalf-of context, and reason capture |
| Error and status messaging | User-friendly, simplified messages | Operationally detailed messages for agent handling |

Design intent:
- Customer BFF prioritizes simplicity, guardrails, and low-friction conversion.
- Agent BFF prioritizes controlled flexibility, governance, and stronger auditability.

### Core Flows
1. Quote creation and pricing
- Portal calls BFF.
- BFF validates token and policy.
- BFF calls Quotation service and maps response to channel-specific format.

2. Quote submission and payment initiation
- BFF verifies quote is payable.
- BFF calls Payment service to create payment intent.
- Payment service interacts with external gateway.

3. Payment confirmation and final status
- Portal confirms payment via BFF.
- BFF queries Payment status and combines with Quote status.
- BFF returns a single status view to the channel.

### Core Flow Diagram
```mermaid
flowchart TD
  A[Customer or Agent Portal sends quote request] --> B[BFF validates JWT, role, and policy]
  B --> C[BFF calls Quotation Service to create or update quote]
  C --> D[BFF calls Quotation Service to price quote]
  D --> E{User proceeds to purchase?}
  E -- No --> Z[Return priced quote status to portal]
  E -- Yes --> F[BFF submits quote for purchase]
  F --> G[BFF creates payment intent via Payment Service]
  G --> H[Payment Service redirects or tokenizes with External Gateway]
  H --> I[Portal completes payment]
  I --> J[BFF confirms payment via Payment Service]
  J --> K[BFF gets final quote and payment status]
  K --> L[Portal receives final purchase outcome]
```

### BFF Reliability Controls
- Idempotency key required for quote submit and payment confirm.
- Timeouts, retries with backoff, and circuit breakers on downstream calls.
- Reconciliation process for quote-payment mismatches.
- Use .NET resilience patterns (for example Polly-based handlers) in ASP.NET Core 10 HTTP clients.

## 5. Security and  Personally Identifiable Information (PII) Strategy
### Authentication and Authorization
- OIDC/OAuth 2.1 JWT for portal authentication.
- RBAC + ABAC at BFF (customer, agent, supervisor/admin roles).
- Least-privilege scopes by action.
- ASP.NET Core 10 authentication middleware validates JWT and enforces policy-based authorization.

### Data Protection
- In transit: TLS 1.2+ externally and mTLS internally.
- At rest: AES-256 encryption for storage, cache, backups; KMS-managed keys.
- Payment safety: BFF does not store or log raw card data; tokenization only.
- PII safety: minimization, masking/redaction in logs, retention and purge policy.
- Use ASP.NET Core data protection and secure configuration providers for key and secret handling.

### Edge and Runtime Security
- API gateway with WAF and rate limiting.
- Schema validation for inbound payloads.
- Secrets from vault/managed secret store with rotation.

## 6. Data Consistency and Integrity
- Consistency inside each microservice remains local to that service.
- Cross-service quote/payment consistency is eventual.
- BFF enforces:
  - idempotent writes,
  - optimistic concurrency checks,
  - reconciliation for failed or delayed payment outcomes,
  - audit trail for sensitive transitions.

## 7. Observability and Operations
- OpenTelemetry traces across Portal -> Gateway -> BFF -> Quotation/Payment.
- Structured logs with correlation ID and redaction.
- ASP.NET Core 10 OpenTelemetry exporters send telemetry to Azure Monitor and Application Insights.
- Key metrics:
  - request latency/error rate by channel,
  - quote-to-payment conversion,
  - payment success/failure rate,
  - reconciliation drift count.
- Alerts: burn-rate alerts on SLOs and dependency health alerts.
- Runbooks: payment gateway outage, auth failure spikes, quote-payment mismatch.

## 8. Deployment Strategy
### Azure Runtime Architecture
- Host ASP.NET Core 10 BFF container workloads on Azure Kubernetes Service (AKS) across Availability Zones.
- Use Azure API Management (APIM) as API gateway for routing, throttling, and policy enforcement.
- Use Azure Application Gateway with WAF for edge protection.
- Use Azure Cache for Redis for low-latency cache use cases.
- Use Azure Key Vault for secrets, certificates, and key lifecycle management.

### Azure Security and Network Controls
- Private networking with Azure Virtual Network and subnet-level segmentation.
- Restrict service exposure using private endpoints where supported.
- Use managed identities for service-to-service authentication to Azure resources.
- Enforce TLS certificates via Key Vault and automated rotation.

### Azure Observability and Operations
- Use Azure Monitor, Log Analytics, and Application Insights for metrics, logs, and traces.
- Create dashboards for quote flow latency, payment success rate, and dependency health.
- Configure alert rules and action groups for SLO/error-budget and payment failure spikes.

### Azure CI/CD and Governance
- Use Azure DevOps Pipelines or GitHub Actions for build and deployment.
- Build and package ASP.NET Core 10 services with standardized container images.
- Apply quality/security gates: contract tests, integration tests, SAST, SCA, secret scanning.
- Use Infrastructure as Code (Bicep/Terraform) for repeatable environment provisioning.
- Roll out using canary or blue-green strategy with automated rollback on KPI regression.

## 9. Key Risks and Mitigations
1. Payment service or gateway degradation.
- Mitigation: circuit breaker, graceful pending state, retries, reconciliation.

2. Privilege misuse in Agent Portal.
- Mitigation: policy-based authorization, immutable audit, periodic access review.

3. Temporary quote/payment state mismatch.
- Mitigation: explicit state model plus automated reconciliation.

4. PII leakage through logs.
- Mitigation: strict redaction middleware and controlled log access.

## 10. Architecture Diagram (Mermaid)
```mermaid
flowchart LR
    CP[Customer Portal] --> AGW[API Gateway/WAF]
    AP[Agent Portal] --> AGW

  AGW --> CBFF[Customer BFF - ASP.NET Core 10 on AKS]
  AGW --> ABFF[Agent BFF - ASP.NET Core 10 on AKS]

    IDP[OIDC/OAuth IdP] --> AGW

    CBFF --> QMS[Quotation Microservice]
    ABFF --> QMS

    CBFF --> PMS[Payment Microservice]
    ABFF --> PMS

    PMS --> PGW[External Payment Gateway]
    PGW --> PMS

    CBFF --> OBS[Azure Monitor/App Insights/Log Analytics]
    ABFF --> OBS
    QMS --> OBS
    PMS --> OBS
```