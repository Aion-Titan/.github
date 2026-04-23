# Aion-Titan

**AI-native, multi-tenant enterprise platform** — modular ERP, HRMS, and SaaS infrastructure for modern organizations.

## What We Build

Aion-Titan develops **Titan Platform**: a production-grade, compliance-ready SaaS suite combining HR management, payroll, finance, CRM, ERP, and AI-enhanced workflows under a single multi-tenant architecture.

| Area | Services |
|------|----------|
| **HRMS** | Attendance, Recruitment, Performance, Benefits, Time Off, Training, LMS |
| **Finance** | Payroll Engine, Tax Engine, Accounting Core, Finance Service, Billing |
| **CRM / Sales** | CRM Core, Sales, Marketing, Marketplace |
| **ERP** | Inventory, Manufacturing, Procurement, Assets, Projects, Fleet |
| **SaaS Platform** | Auth, Core, Gateway, Admin Console, Integrations |
| **AI** | AI Services, AI Data Pipeline, Analytics |
| **Healthcare** | EHR Core, BH Core, Occupational Health |
| **Observability** | Prometheus, Grafana, Loki, Tempo, Vector |

## Repository Overview

| Repository | Purpose |
|-----------|---------|
| [`titan_platform`](https://github.com/Aion-Titan/titan_platform) | Monorepo — all platform services, shared SDK, infra, CI/CD |
| [`platform_k8s`](https://github.com/Aion-Titan/platform_k8s) | Helm charts, K8s manifests, RBAC, network policies |
| [`platform_infra`](https://github.com/Aion-Titan/platform_infra) | Terraform (DigitalOcean / GCP) |
| [`platform_config`](https://github.com/Aion-Titan/platform_config) | Ansible playbooks |
| [`platform_ci_cd`](https://github.com/Aion-Titan/platform_ci_cd) | GitHub Actions workflow library |
| [`platform_observability`](https://github.com/Aion-Titan/platform_observability) | Prometheus, Grafana, Loki, Tempo configs |
| [`platform_security_compliance`](https://github.com/Aion-Titan/platform_security_compliance) | HIPAA / SOC 2 compliance tooling |

## Technology Stack

```
FastAPI + SQLAlchemy (async)  ·  PostgreSQL + pgvector  ·  Redis
Frappe HRMS  ·  Docker Compose (dev)  ·  Kubernetes + Helm (prod)
GitHub Actions CI/CD  ·  Terraform  ·  Ansible
Prometheus + Grafana + Loki + Tempo  ·  OpenTelemetry
HashiCorp Vault  ·  Temporal (workflows)  ·  Redpanda (events)  ·  Qdrant (vectors)
```

## Architecture

```
┌─────────────────────────────────────┐
│         Cloudflare CDN / WAF        │
├─────────────────────────────────────┤
│       Platform Gateway (:8000)      │
│   Auth · Routing · Rate Limiting    │
├──────────┬──────────┬───────────────┤
│ SaaS Auth│ SaaS Core│  60+ Services │
│  (:8001) │  (:8002) │               │
├──────────┴──────────┴───────────────┤
│   PostgreSQL + pgvector  │  Redis   │
└──────────────────────────┴──────────┘
```

## Quality & Compliance

- **Static analysis**: `ruff` (repo-wide) + `mypy --check-untyped-defs` (universal strict gate, 156+ source files)
- **Testing**: 700+ integration tests across all service flows
- **Audit chain**: tamper-evident hash-chain audit log across all 40+ mutation-heavy services
- **Security**: JWT enforcement at gateway, per-tenant rate limiting, RBAC, optional security-monitoring modules
- **Compliance target**: HIPAA (healthcare verticals), SOC 2 preparation

## Plans & Pricing

| Plan | Price/mo | Key Modules |
|------|----------|-------------|
| Free Trial | $0 | HRMS Core (14 days, 25 employees) |
| Starter | $49/mo | HRMS, Time Off, CRM (50 employees) |
| Professional | $149/mo | All non-Enterprise modules (250 employees) |
| Enterprise | $399/mo | Everything + SLA + SSO (10,000 employees) |

---

> **Status**: Active development — Phase 2 hardening in progress. See [`titan_platform`](https://github.com/Aion-Titan/titan_platform) for the full engineering roadmap.
