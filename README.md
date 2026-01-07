# ADR 000X: Internal API Gateway – Azure API Management vs YARP

## Status
**Proposed** (for stakeholder decision)

## Date
2026-01-07

## Owners
Solutions Architecture / Platform Engineering

---

## 1. Context

We need an **internal API Gateway** to front a set of **C#/.NET** services that support a **multi-tenant** SaaS application. The services are currently hosted primarily on **Azure App Service (Linux)**. We are not using AKS today.

### 1.1 What “internal gateway” means in this decision
- The gateway is intended primarily for **first-party clients** (our web/mobile apps, internal services, internal tooling).
- We want a **single entry point** that enforces cross-cutting concerns consistently.
- The gateway is not intended (today) to be a full public developer platform.

### 1.2 Environments in scope
We operate 4 delivery environments plus DR:
- **Dev** – rapid iteration; relaxed SLAs
- **Test** – integration and automated testing
- **CAT** – pre-production acceptance; near-prod config
- **Prod** – live traffic
- **DR** – failover capability, ideally cost-optimized

### 1.3 Key requirements

#### Functional
1. **Routing**: path/host-based routing to multiple backend services.
2. **Authentication**: enforce OAuth2 / OpenID Connect access tokens (Azure AD or equivalent IdP).
3. **Authorization (gateway-level)**: basic policy enforcement (e.g., scope/role checks) and claim forwarding.
4. **Observability**: request logging, correlation IDs, tracing integration, basic metrics.
5. **Operational controls**: safe config changes, rollbacks, environment parity.

#### Non-functional
1. **Moderate throughput** with predictable latency; no global distribution requirement.
2. **High availability is not a hard requirement** (regional redundancy not mandated), but resilience is desirable.
3. **Multi-tenant context**: tenant identification via JWT claim and/or header; support for future tenant-level throttling.
4. **Cost sensitivity across multiple environments**.

### 1.4 Architecture constraints and assumptions
- **No service discovery** today (static destinations per environment). A future move to service discovery is possible.
- **Azure App Service** is the primary hosting platform.
- We have strong **.NET engineering capability**.
- We want to minimize introducing operationally heavy new platforms unless they bring clear value.

### 1.5 Out of scope (for this ADR)
- Full external API productization (public developer portal, monetization, partner onboarding).
- WAF/edge/CDN strategy.
- Replacing existing service-to-service authentication design.

---

## 2. Decision

We will choose between:

- **Option A – Azure API Management (APIM)** as the internal API Gateway.
- **Option B – YARP (Yet Another Reverse Proxy)** implemented as a custom **ASP.NET Core gateway** hosted on Azure App Service.

**Recommended option (architectural preference): Option B – YARP**, subject to stakeholder approval.

---

## 3. Decision Drivers

1. **Total cost of ownership** across Dev/Test/CAT/Prod/DR
2. **OAuth2 / JWT integration effort and risk**
3. **Deployment and change management** across environments
4. **Operational overhead** (monitoring, incident response, upgrades)
5. **Extensibility** for multi-tenant needs and future architecture evolution
6. **Performance/latency** characteristics for internal traffic

---

## 4. Options

### 4.1 Option A: Azure API Management (APIM)

#### 4.1.1 What APIM is
APIM is a managed Azure service for publishing, securing, transforming, and observing APIs. It provides configuration-driven behaviors via policies (e.g., JWT validation, rewrite rules, caching, rate limiting).

#### 4.1.2 How APIM would look in our architecture
- One APIM instance per environment (Dev/Test/CAT/Prod), plus a DR instance or multi-region configuration.
- APIs defined per backend service (or grouped by domain).
- Ingress:
  - Internal access can be via private networking patterns (e.g., VNet integration/internal mode) or restricted public endpoint depending on our networking posture.
- Auth:
  - OAuth2 configured via an OpenID Connect provider.
  - `validate-jwt` enforced at the gateway for protected routes.

#### 4.1.3 OAuth2 / JWT integration (APIM)
- **Strengths**: policy-based, no custom code for validation.
- Typical approach:
  - Configure OIDC metadata endpoint.
  - Apply `validate-jwt` policy (issuer, audience, required scopes/roles).
  - Optional claim checks per API/operation.
- Considerations:
  - Policy authoring is its own “language” (Azure policy expressions), requiring specialized knowledge.
  - Debugging policy issues can be slower than debugging code.

#### 4.1.4 Deployment and CI/CD (APIM)
- Configuration typically deployed via:
  - ARM/Bicep/Terraform templates, or
  - APIM DevOps toolkits, or
  - Management API-based pipelines.
- Promotion across environments requires:
  - Configuration-as-code discipline,
  - Strong separation of environment parameters (backend URLs, issuers/audiences),
  - A process to keep environment parity.

#### 4.1.5 Operational aspects (APIM)
- Pros:
  - Managed service: patching, platform resilience handled by Microsoft.
  - Built-in analytics, logs, and monitoring integration.
- Cons:
  - Scaling and tiering decisions affect cost and features.
  - Some capabilities (especially private/internal networking patterns) can force higher tiers.

#### 4.1.6 Cost considerations (APIM)
- APIM is commonly perceived as expensive if used “just as a proxy”.
- Multi-environment footprint multiplies cost.
- DR may require:
  - Premium multi-region, or
  - A duplicated instance with configuration sync.


### 4.2 Option B: YARP-based .NET Gateway

#### 4.2.1 What YARP is
YARP is a Microsoft-supported, open-source reverse proxy toolkit for ASP.NET Core. It provides high-performance proxying with configurable routes and clusters.

#### 4.2.2 How YARP would look in our architecture
- A dedicated **Gateway Web App** (ASP.NET Core) per environment.
- Hosted on **Azure App Service (Linux)** (or containerized if we prefer).
- Static configuration (appsettings + environment variables) for routes/clusters per environment.
- A standard ASP.NET Core middleware pipeline:
  - Correlation ID + tracing
  - Authentication (JWT bearer)
  - Authorization policies
  - Rate limiting / request shaping (optional)
  - YARP proxy

#### 4.2.3 OAuth2 / JWT integration (YARP)
We implement OAuth2/JWT enforcement using standard ASP.NET Core security:
- `AddAuthentication().AddJwtBearer(...)`
- Validate:
  - issuer
  - audience
  - signature (via OIDC metadata / JWKS)
  - token lifetime
- Enforce scope/role requirements using:
  - ASP.NET Core authorization policies
  - route-level metadata or custom middleware

**Key benefit**: gateway security behavior lives in code and is testable with unit/integration tests.

#### 4.2.4 Deployment and CI/CD (YARP)
- Deploy like any other .NET service.
- Standard pipelines:
  - build
  - test
  - publish container or zip
  - deploy to Azure Web App
- Promotion is consistent with existing application deployments.
- Configuration and secrets:
  - environment variables / App Service settings
  - Key Vault references (recommended)

#### 4.2.5 Operational aspects (YARP)
- Pros:
  - Full control and rapid iteration.
  - Unified stack (C#, .NET, App Service).
  - Easier debugging (App Insights + logs + code-level tracing).
- Cons:
  - We own the gateway code lifecycle: security patches, dependency updates, regression testing.
  - We must implement features APIM provides out-of-the-box (rate limits, quotas, etc.).

#### 4.2.6 Cost considerations (YARP)
- Cost is primarily App Service compute.
- DR can be cost-optimized:
  - “cold” standby (deallocated/disabled) or minimal instance
  - scale up only during DR event or drill

---

## 5. Detailed Evaluation

### 5.1 Implementation cost (engineering effort)

#### APIM
- Initial setup can be quick for simple reverse proxy needs.
- However, production-quality setup typically includes:
  - policy design (JWT validation, transformations)
  - environment parameterization
  - IaC/pipeline automation for repeatability
  - governance model (who changes policies, approvals)
- Expectation: **low coding effort**, but **medium-to-high configuration/DevOps effort** to do it well across environments.

#### YARP
- Requires building a gateway service:
  - routing config model
  - JWT auth and authorization policies
  - logging/telemetry
  - operational endpoints (health checks)
  - optional rate limiting/retries/circuit breaking
- Expectation: **medium initial engineering effort**, but often faster iteration thereafter because behaviors are in C#.


### 5.2 OAuth2 integration quality and risk

#### APIM
- Strong built-in JWT validation.
- Risks:
  - Misconfigured policies can block traffic or weaken enforcement.
  - Harder to unit-test policy logic; relies more on environment testing.

#### YARP
- Strong control and testability.
- Risks:
  - Security is our responsibility; must follow best practices (issuer/audience validation, clock skew, key rotation via metadata).
  - Requires careful default-deny posture and route authorization discipline.


### 5.3 Deployment and environment management

#### APIM
- Separate instances across environments.
- Requires a robust promotion pipeline for:
  - APIs
  - policies
  - named values
  - backends
- Configuration drift risk if not automated.

#### YARP
- Standard application deployment patterns.
- Environment differences isolated to:
  - route destination URLs
  - auth parameters (audience/issuer)
  - feature flags (rate limiting on/off)
- Lower drift risk if config is versioned and parameterized.


### 5.4 Runtime performance and latency

#### APIM
- Generally good, but introduces policy processing overhead.
- Scaling is tied to APIM tier/units.

#### YARP
- Very low overhead; runs in-process with Kestrel.
- Scaling matches App Service scaling.


### 5.5 Feature capability and extensibility

#### APIM strengths
- Rate limiting, quotas, caching, transforms, analytics, subscriptions all built-in.

#### YARP strengths
- Full extensibility in C#:
  - tenant-aware routing
  - advanced header/claim propagation
  - custom auth schemes
  - integration with future service discovery

**Reality check:** For our internal gateway today, we primarily need routing + OAuth2 + observability. APIM’s additional features may be unused.


### 5.6 Disaster Recovery (DR)

#### APIM
- DR typically implies:
  - multi-region Premium, or
  - duplicate instance and configuration sync
- Often costly.

#### YARP
- DR can be lightweight:
  - second region web app ready with config
  - scaled down or disabled
  - activated during DR events


---

## 6. Cost Model (Stakeholder-Friendly)

> **Important**: Pricing figures below are indicative and rounded for decision-making. Exact pricing depends on Azure region, currency, EA/commit discounts, and date. The goal of this section is to explain **cost structure, scaling behavior, and risk**, not to lock final numbers.

---

### 6.1 Azure API Management (APIM) – Pricing Tiers Explained

Azure API Management pricing is **tier-based**, not purely usage-based. Each tier includes **capacity limits** (throughput, scale units, features), and costs multiply per environment.

#### 6.1.1 APIM Consumption Tier

**What it is**
- Fully serverless, pay-per-call model
- Azure manages scaling automatically

**Pricing model**
- Charged per API call (e.g. ~£2.50–£3.00 per million calls)
- Additional cost for data transfer and caching usage

**Key limitations**
- ❌ No VNet integration (cannot be fully internal/private)
- ❌ Cold starts
- ❌ Limited policy features
- ❌ Not suitable for strict internal/private gateways

**Verdict for our use case**
> ❌ **Not suitable** – internal gateway and private networking requirements rule this out.

---

#### 6.1.2 Developer Tier

**What it is**
- Non-SLA tier intended for development and testing

**Indicative cost**
- ~£40–£60 / month per instance

**Included capacity**
- Limited throughput
- Single unit
- No SLA

**Capabilities**
- Full policy engine
- OAuth2 / JWT validation
- Developer portal

**Limitations**
- ❌ Not supported for production
- ❌ No scaling
- ❌ Not resilient

**Typical usage**
- Dev / Test only

---

#### 6.1.3 Basic Tier

**What it is**
- Entry-level production tier

**Indicative cost**
- ~£150–£200 / month per instance

**Included capacity**
- Fixed throughput
- Limited scale

**Capabilities**
- OAuth2 / JWT validation
- Core policy support

**Limitations**
- ❌ Limited VNet capabilities
- ❌ Not suitable for complex internal networking

**Verdict**
> ⚠️ Rarely a good long-term fit; often skipped in favor of Standard.

---

#### 6.1.4 Standard Tier

**What it is**
- Most common production tier

**Indicative cost**
- ~£600–£800 / month per instance

**Included capacity**
- Multiple scale units
- SLA-backed

**Capabilities**
- OAuth2 / JWT
- Rate limiting, caching
- Policy engine
- Better networking support

**Scaling behavior**
- Scale = add units (linear cost increase)

**Multi-environment impact**
- Dev + Test + CAT + Prod = **4 separate instances**
- DR typically requires another instance

---

#### 6.1.5 Premium Tier

**What it is**
- Enterprise tier with multi-region and internal mode

**Indicative cost**
- ~£2,500–£3,000+ / month per instance

**Capabilities**
- Multi-region deployment
- Internal VNet mode
- High throughput

**Cost risk**
- Multi-region doubles cost
- DR becomes expensive but elegant

**Verdict**
> ❌ Overkill and cost-prohibitive for an internal-only gateway without global needs.

---

### 6.2 APIM – API Request Costs and Hidden Multipliers

While APIM tiers are primarily **fixed-cost**, request volume still matters.

#### 6.2.1 Throughput limits
- Each tier has a max requests/sec per unit
- Exceeding limits requires **adding units**
- Adding units = linear monthly cost increase

#### 6.2.2 Policy execution cost
- Every request executes:
  - Authentication policy
  - Authorization policy
  - Rewrite/transform policies
- Complex policies increase latency and CPU usage

#### 6.2.3 Environment multiplication effect

Example (illustrative):

| Environment | Tier | Monthly Cost |
|-----------|------|-------------|
| Dev | Developer | £50 |
| Test | Developer | £50 |
| CAT | Standard | £700 |
| Prod | Standard | £700 |
| DR | Standard | £700 |
| **Total** | | **~£2,200 / month** |

> This cost exists **before** backend services are considered.

---

### 6.3 YARP – Cost Model Explained

YARP has **no licensing cost** and **no per-request charge**.

#### 6.3.1 What you pay for
- Azure App Service compute
- Monitoring (Application Insights)
- Optional networking features

#### 6.3.2 API request cost comparison

| Aspect | APIM | YARP |
|---|---|---|
| Per-request fee | Indirect (via tier limits) | ❌ None |
| Throughput scaling | Add paid units | App Service scale |
| Policy CPU cost | Billed implicitly | Your compute |
| Request spikes | Can force tier upgrade | Auto-scale |

#### 6.3.3 Multi-environment cost shape

| Environment | Likely SKU | Monthly Cost |
|------------|-----------|--------------|
| Dev/Test | Shared B1/S1 | £40–£80 |
| CAT | S1 | £60–£80 |
| Prod | P1v3 | £150–£200 |
| DR | Cold standby | £0–£50 |

**Total likely cost**: **~£300–£400 / month**

---

### 6.4 Cost Predictability and Risk

#### APIM
- High fixed cost
- Predictable but expensive
- Scaling mistakes are costly

#### YARP
- Low fixed cost
- Predictable via App Service metrics
- Scaling risk manageable

---

### 6.5 Summary for Stakeholders

- APIM pricing is **environment × tier × units**
- YARP pricing is **compute only**
- APIM introduces cost **before traffic exists**
- YARP cost grows **with real usage**

---
| Environment | APIM (likely approach) | YARP (likely approach) |
|------------|-----------------------|------------------------|
| Dev / Test | Separate APIM instances (even if Developer tier) | Small App Service instances (can share plan) |
| CAT | Production-like APIM tier for parity | Production-like App Service SKU |
| Prod | Standard or Premium APIM | App Service with scale rules |
| DR | Premium multi-region or duplicate APIM | Cold or low-cost standby App Service |

**Key takeaway:** APIM cost scales with “environments x tier”, while YARP cost scales mainly with compute and can be minimized per environment.

---

## 7. Recommendation

**Recommendation: Option B (YARP)** for the internal gateway.

### Why
1. **Cost efficiency across multiple environments** and DR
2. **Strong alignment with .NET + App Service** (our current platform)
3. **Faster iteration** and better testability because behavior is code
4. **Extensibility** for multi-tenant logic and future evolution

### When APIM would win (future triggers)
We should reconsider APIM if we need:
- External partner/public API program with developer portal
- Subscription keys, monetization, or formal API products
- Heavy use of built-in quotas/caching/transforms without building custom equivalents
- Enterprise governance requiring centralized policy management and separation from application teams

---

## 8. Consequences

### 8.1 Positive
- Lower total cost of ownership
- Unified engineering and deployment model
- Easier debugging and quicker change cycles
- More control over tenant-specific needs

### 8.2 Negative / Risks
- We own gateway security correctness
- We must build some capabilities ourselves
- Gateway becomes an additional critical service to operate

### 8.3 Mitigations
- Treat gateway as a first-class product:
  - code reviews
  - security review
  - automated tests
- Observability:
  - Application Insights
  - distributed tracing headers
  - dashboards/alerts
- Reliability:
  - readiness/liveness endpoints
  - safe rollout strategy (slot deployment)
  - rollback automation

---

## 9. Implementation Plan (High-Level)

### Phase 1 – MVP Gateway (Dev/Test)
- YARP routes for core services
- JWT validation + basic scope enforcement
- Correlation ID + structured logging
- Health endpoints

### Phase 2 – Hardening (CAT)
- Rate limiting (if required)
- Standardized error responses
- Request/response size limits
- Threat protections (basic)

### Phase 3 – Production & DR
- Scale rules and performance tests
- Deployment slots and rollback
- DR deployment prepared and rehearsed

---

## 10. Rejected Alternative

### Azure API Management (APIM)
Rejected **for this internal-only gateway scenario** primarily due to:
- cost shape across multiple environments + DR
- additional configuration/governance overhead relative to needs
- reduced flexibility for custom, tenant-aware logic

---

## 11. Notes / Open Questions
- Do we require **private-only** inbound access (Private Endpoint / VNet integration), or is IP restriction sufficient?
- Do we need **mTLS** between gateway and services?
- Should we enforce authorization purely at gateway, or also at services (defense in depth)?
- What are the expected API volumes (requests/sec) in Prod to size App Service?

---

## 12. Appendix: Example Gateway Responsibilities

### Cross-cutting concerns we can centralize
- Authentication (JWT)
- Basic authorization (scopes/roles)
- Tenant context extraction and propagation
- Request logging and correlation
- Routing and path normalization
- Timeout defaults per route
- Retries (selectively, idempotent only)

### Concerns we should keep in services
- Fine-grained authorization tied to domain rules
- Business validation
- Data access controls

