# ecoSENSSE Health — Infrastructure Overview

*Prepared for EWOR | Confidential — for evaluation purposes only*

## Approach

ecoSENSSE Health is deployed on Microsoft Azure using an Infrastructure-as-Code
model (Bicep) with automated CI/CD (GitHub Actions), giving repeatable,
version-controlled deployments rather than manual configuration.

## Rollout Plan

Infrastructure is being built out in phases, aligned to the commercial
timeline:

**Phase 1 — Build & validate (current):**
Core architecture is being built and functionally validated end-to-end on
Azure. This phase focuses on proving the system logic works correctly
before layering on the full production-grade security and compliance
hardening in Phase 2.

**Phase 2 — Production hardening (ahead of pilot go-live, 1 September 2026):**
Upgrade to enterprise-tier Azure infrastructure with hardware-backed key
management, dual-region redundancy, long-term immutable audit storage, and
full DSPT/DTAC compliance hardening — completed ahead of the first live
pilot.

## Deployment Model

- Infrastructure defined as code (Bicep modules) and deployed via CI/CD
- Application code and infrastructure are version-controlled together
- Credential-less deployment pipeline (federated identity between GitHub
  Actions and Azure — no long-lived secrets stored in source control)
- Automated deployment on merge to the main branch

---

*Detailed infrastructure specifications, resource configurations, and
deployment procedures are available under NDA.*
