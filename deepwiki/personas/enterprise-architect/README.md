# Enterprise Architect Persona Wiki

Governance, compliance, deployment strategy, capacity planning, and enterprise integration patterns for Cal.diy.

## Table of Contents

1. [Executive Architecture Overview](#1-executive-architecture-overview)
2. [Governance & Compliance](#2-governance--compliance)
3. [Deployment Strategy](#3-deployment-strategy)
4. [Capacity Planning](#4-capacity-planning)
5. [Disaster Recovery & Business Continuity](#5-disaster-recovery--business-continuity)
6. [Enterprise Integration Patterns](#6-enterprise-integration-patterns)
7. [Security Governance](#7-security-governance)
8. [Cost Analysis & Optimization](#8-cost-analysis--optimization)
9. [Technology Lifecycle Management](#9-technology-lifecycle-management)
10. [Operational Excellence](#10-operational-excellence)
11. [Risk Assessment](#11-risk-assessment)
12. [Roadmap Considerations](#12-roadmap-considerations)

---

## 1. Executive Architecture Overview

### Platform Summary

Cal.diy is a self-hosted, MIT-licensed scheduling platform designed for organizations that require full control over their scheduling infrastructure without vendor lock-in.

### Key Architecture Characteristics

| Characteristic | Rating | Details |
|---------------|--------|---------|
| Deployability | High | Docker Compose, Kubernetes-ready, single binary |
| Scalability | Medium-High | Stateless app tier, PostgreSQL with read replicas |
| Maintainability | High | Monorepo, TypeScript strict mode, automated testing |
| Security | High | AES-256 credential encryption, RBAC, CSP headers |
| Interoperability | High | REST API, webhooks, 60+ integration adapters |
| Portability | High | Docker-based, no vendor-specific dependencies |
| Customizability | High | Open-source, plugin architecture, embed SDK |

### Architecture Vision

```mermaid
graph TB
    subgraph "Enterprise Deployment"
        subgraph "DMZ / Edge"
            CDN["fa:fa-cloud CDN<br/>(CloudFront / Cloudflare)"]
            WAF["fa:fa-shield-alt WAF<br/>(Web Application Firewall)"]
            LB["fa:fa-balance-scale Load Balancer<br/>(ALB / Nginx)"]
        end

        subgraph "Application Zone"
            subgraph "Compute Cluster"
                Web1["fa:fa-globe Web Pod 1"]
                Web2["fa:fa-globe Web Pod 2"]
                WebN["fa:fa-globe Web Pod N"]
                API1["fa:fa-server API Pod 1"]
                API2["fa:fa-server API Pod 2"]
            end
        end

        subgraph "Data Zone"
            PGPrimary["fa:fa-database PostgreSQL<br/>Primary (RDS/Aurora)"]
            PGReplica["fa:fa-database PostgreSQL<br/>Read Replica"]
            RedisCluster["fa:fa-bolt Redis<br/>Cluster (ElastiCache)"]
        end

        subgraph "Monitoring Zone"
            APM["fa:fa-chart-line APM<br/>(Datadog/New Relic)"]
            Logging["fa:fa-file-alt Centralized Logging<br/>(ELK/CloudWatch)"]
            Alerting["fa:fa-bell Alerting<br/>(PagerDuty/OpsGenie)"]
        end

        subgraph "Backup Zone"
            S3Backup["fa:fa-archive Backup Storage<br/>(S3/GCS)"]
        end
    end

    subgraph "External Services"
        CalProviders["fa:fa-calendar Calendar APIs"]
        VidProviders["fa:fa-video Video APIs"]
        PayProviders["fa:fa-credit-card Payment APIs"]
        IdP["fa:fa-id-card Identity Provider<br/>(SAML/OIDC)"]
    end

    CDN --> WAF --> LB
    LB --> Web1 & Web2 & WebN
    LB --> API1 & API2

    Web1 & Web2 --> PGPrimary
    WebN --> PGReplica
    API1 & API2 --> PGPrimary
    Web1 --> RedisCluster

    Web1 --> CalProviders & VidProviders & PayProviders
    Web1 --> IdP

    PGPrimary --> PGReplica
    PGPrimary --> S3Backup

    Web1 --> APM & Logging
    API1 --> APM & Logging
    APM --> Alerting

    style CDN fill:#f59e0b,stroke:#d97706,color:#fff
    style WAF fill:#ef4444,stroke:#dc2626,color:#fff
    style LB fill:#3b82f6,stroke:#2563eb,color:#fff
    style PGPrimary fill:#336791,stroke:#2a5478,color:#fff
    style PGReplica fill:#336791,stroke:#2a5478,color:#fff
    style RedisCluster fill:#dc382d,stroke:#b82e25,color:#fff
    style APM fill:#10b981,stroke:#059669,color:#fff
```

---

## 2. Governance & Compliance

### Licensing

| Aspect | Detail |
|--------|--------|
| License | MIT (100% open source) |
| Commercial Use | Permitted without restrictions |
| Modification | Permitted without restrictions |
| Distribution | Permitted with license notice |
| Patent Grant | Implied (MIT) |
| No Enterprise Lock-in | No license keys, no feature gating |

### Data Residency & Privacy

| Data Category | Storage Location | Encryption |
|-------------- |-----------------|------------|
| User PII (email, name) | PostgreSQL | At-rest (database-level) |
| OAuth Credentials | PostgreSQL `Credential.key` | AES-256 application-level |
| Passwords | PostgreSQL `UserPassword` | bcrypt with salt |
| Booking Data | PostgreSQL | At-rest (database-level) |
| Session Tokens | JWT cookies / Database | Signed (NEXTAUTH_SECRET) |
| Calendar Events | CalendarCache (transient) | At-rest (database-level) |

### GDPR Considerations

| Requirement | Implementation |
|------------|----------------|
| Right to Access | Query User + Booking tables by userId |
| Right to Deletion | Delete user cascade (ON DELETE CASCADE on relations) |
| Data Minimization | `select` queries fetch only needed fields |
| Consent | User explicitly connects calendars and provides booking data |
| Data Portability | API v2 provides JSON export of user data |
| Breach Notification | Audit logs in `BookingAudit` table |

### Audit Trail

```sql
-- BookingAudit table tracks all booking state changes
BookingAudit:
  |-- id: UUID
  |-- bookingId: Int (FK -> Booking)
  |-- actorId: Int (FK -> AuditActor)
  |-- action: String (CREATED, UPDATED, CANCELLED, etc.)
  |-- timestamp: DateTime
  |-- changes: JSON (before/after values)
```

---

## 3. Deployment Strategy

### Deployment Options

| Option | Complexity | Scale | Recommended For |
|--------|-----------|-------|----------------|
| Docker Compose | Low | Single host, <100 users | Small teams, personal use |
| Kubernetes | Medium | Multi-node, 100-10K users | Medium organizations |
| Kubernetes + Managed DB | High | Multi-region, 10K+ users | Large enterprises |

### Docker Compose (Simple)

```yaml
# Minimal production deployment
services:
  calcom:
    image: calcom/cal.diy:latest
    ports: ["3000:3000"]
    env_file: .env
    depends_on: [database, redis]

  database:
    image: postgres:15
    volumes: [db-data:/var/lib/postgresql/data]

  redis:
    image: redis:7-alpine
    volumes: [redis-data:/data]
```

### Kubernetes (Production)

```mermaid
graph TB
    subgraph "Kubernetes Cluster"
        subgraph "Ingress"
            Ingress["fa:fa-route Ingress Controller<br/>(nginx-ingress / traefik)"]
        end

        subgraph "Namespace: cal-diy"
            subgraph "Deployments"
                WebDeploy["fa:fa-globe Web Deployment<br/>replicas: 3<br/>resources:<br/>  cpu: 500m<br/>  memory: 1Gi"]
                APIDeploy["fa:fa-server API Deployment<br/>replicas: 2<br/>resources:<br/>  cpu: 500m<br/>  memory: 512Mi"]
            end

            subgraph "Services"
                WebSvc["fa:fa-network-wired Web Service<br/>ClusterIP :3000"]
                APISvc["fa:fa-network-wired API Service<br/>ClusterIP :80"]
            end

            subgraph "Config"
                ConfigMap["fa:fa-file-alt ConfigMap<br/>(non-secret env vars)"]
                Secret["fa:fa-lock Secret<br/>(DB URL, keys)"]
            end

            subgraph "Jobs"
                Migration["fa:fa-database Migration Job<br/>(prisma db-deploy)"]
            end
        end

        subgraph "External Data"
            PG["fa:fa-database RDS PostgreSQL"]
            ElastiCache["fa:fa-bolt ElastiCache Redis"]
        end
    end

    Ingress --> WebSvc --> WebDeploy
    Ingress --> APISvc --> APIDeploy
    WebDeploy --> PG & ElastiCache
    APIDeploy --> PG & ElastiCache
    Migration --> PG
    WebDeploy --> ConfigMap & Secret

    style Ingress fill:#f59e0b,stroke:#d97706,color:#fff
    style WebDeploy fill:#000,stroke:#333,color:#fff
    style APIDeploy fill:#e0234e,stroke:#c41e3a,color:#fff
    style PG fill:#336791,stroke:#2a5478,color:#fff
    style ElastiCache fill:#dc382d,stroke:#b82e25,color:#fff
```

### Blue-Green Deployment

```
1. Deploy new version to "green" environment
2. Run database migrations (forward-compatible)
3. Smoke test green environment
4. Switch load balancer traffic from "blue" to "green"
5. Monitor for errors
6. Decommission "blue" (keep for quick rollback)
```

### Zero-Downtime Migration Checklist

- [ ] Database migrations are backward-compatible (add column, not rename/drop)
- [ ] New code handles both old and new schema
- [ ] Health check endpoints respond correctly during transition
- [ ] Connection pooler (PgBouncer) handles connection drain
- [ ] CDN cache invalidated for static assets

---

## 4. Capacity Planning

### Resource Sizing Guide

| Tier | Users | Web Pods | API Pods | PostgreSQL | Redis | Storage |
|------|-------|----------|----------|-----------|-------|---------|
| Small | <100 | 1 (1 CPU, 2GB) | 1 (0.5 CPU, 1GB) | db.t3.medium | cache.t3.small | 20GB |
| Medium | 100-1K | 2 (2 CPU, 4GB) | 2 (1 CPU, 2GB) | db.r5.large | cache.r5.large | 100GB |
| Large | 1K-10K | 4 (4 CPU, 8GB) | 3 (2 CPU, 4GB) | db.r5.xlarge | cache.r5.xlarge | 500GB |
| XLarge | 10K+ | 8+ (4 CPU, 8GB) | 6+ (2 CPU, 4GB) | db.r5.2xlarge (Multi-AZ) | cache.r5.xlarge (Cluster) | 1TB+ |

### Scaling Triggers

| Metric | Threshold | Action |
|--------|-----------|--------|
| CPU utilization | > 70% sustained | Add web/API pods |
| Memory utilization | > 80% | Increase pod memory limits |
| DB connections | > 80% of pool | Add read replica or increase pool |
| DB storage | > 80% used | Increase storage allocation |
| Response time (p95) | > 2 seconds | Investigate bottleneck, scale tier |
| Error rate | > 1% | Incident response, diagnose root cause |
| Queue depth | Growing unbounded | Scale workers or increase resources |

### Database Growth Estimation

| Table | Growth Rate (per user/month) | Notes |
|-------|---------------------------|-------|
| Booking | ~20-50 rows | Depends on event frequency |
| Attendee | ~20-50 rows | 1:1 with bookings (1 attendee per booking avg) |
| BookingReference | ~40-100 rows | 2x bookings (calendar + video references) |
| CalendarCache | Variable | Transient, TTL-expired entries |
| BookingAudit | ~20-50 rows | 1:1 with booking state changes |

---

## 5. Disaster Recovery & Business Continuity

### Recovery Objectives

| Metric | Target | Implementation |
|--------|--------|---------------|
| RPO (Recovery Point Objective) | < 1 hour | Automated DB snapshots every hour |
| RTO (Recovery Time Objective) | < 4 hours | Pre-configured standby environment |
| Backup Frequency | Hourly (incremental), Daily (full) | pg_dump + WAL archiving |
| Backup Retention | 30 days | S3/GCS lifecycle policy |
| Geo-Redundancy | Same-region multi-AZ minimum | Cross-region for critical deployments |

### Backup Strategy

```mermaid
graph LR
    subgraph "Primary Region"
        PG["fa:fa-database PostgreSQL<br/>Primary"]
        Redis["fa:fa-bolt Redis<br/>Primary"]
    end

    subgraph "Backup Tier"
        Hourly["fa:fa-clock Hourly Snapshots<br/>(RDS automated)"]
        WAL["fa:fa-file-alt WAL Archiving<br/>(Point-in-time recovery)"]
        Daily["fa:fa-calendar Daily Full Backup<br/>(pg_dump to S3)"]
    end

    subgraph "DR Region (Optional)"
        PGStandby["fa:fa-database PostgreSQL<br/>Standby (Read Replica)"]
    end

    PG --> Hourly
    PG --> WAL
    PG --> Daily
    PG -->|"Async Replication"| PGStandby

    style PG fill:#336791,stroke:#2a5478,color:#fff
    style PGStandby fill:#336791,stroke:#2a5478,color:#fff
    style Hourly fill:#f59e0b,stroke:#d97706,color:#fff
```

### Recovery Procedures

| Scenario | Procedure | Estimated Time |
|----------|-----------|---------------|
| Application crash | Docker restart / K8s auto-heal | < 1 minute |
| Database corruption | Restore from latest snapshot | 30-60 minutes |
| Region failure | Promote DR standby, redirect DNS | 1-4 hours |
| Credential key loss | Restore `.env` from secure vault | 15-30 minutes |
| Complete data loss | Full restore from daily backup | 2-4 hours |

---

## 6. Enterprise Integration Patterns

### Identity Provider Integration

```mermaid
graph LR
    subgraph "Identity Providers"
        SAML["fa:fa-shield-alt SAML 2.0<br/>(Okta, Azure AD,<br/>OneLogin)"]
        OIDC["fa:fa-lock OIDC<br/>(Google Workspace,<br/>Auth0)"]
    end

    subgraph "Cal.diy"
        NextAuth["fa:fa-key NextAuth.js<br/>Provider Config"]
        Session["fa:fa-id-card Session<br/>Management"]
        UserDB["fa:fa-database User<br/>Provisioning"]
    end

    SAML -->|"SSO Assertion"| NextAuth
    OIDC -->|"ID Token"| NextAuth
    NextAuth --> Session
    NextAuth --> UserDB

    style SAML fill:#f59e0b,stroke:#d97706,color:#fff
    style OIDC fill:#3b82f6,stroke:#2563eb,color:#fff
    style NextAuth fill:#000,stroke:#333,color:#fff
```

### Enterprise System Integration Map

```mermaid
graph TB
    subgraph "Cal.diy Platform"
        Core["fa:fa-calendar-check Cal.diy Core"]
        API["fa:fa-server REST API v2"]
        WH["fa:fa-bell Webhooks"]
    end

    subgraph "Enterprise Systems"
        HR["fa:fa-users HR System<br/>(Workday, BambooHR)"]
        CRM["fa:fa-address-book CRM<br/>(Salesforce, HubSpot)"]
        ERP["fa:fa-building ERP<br/>(SAP, Oracle)"]
        ITSM["fa:fa-headset ITSM<br/>(ServiceNow, Jira)"]
        Comms["fa:fa-comments Communications<br/>(Slack, Teams)"]
        IdP["fa:fa-id-card Identity Provider<br/>(Okta, Azure AD)"]
        BI["fa:fa-chart-bar BI / Analytics<br/>(Tableau, Power BI)"]
    end

    subgraph "Integration Methods"
        REST["fa:fa-plug REST API"]
        Events["fa:fa-broadcast-tower Webhook Events"]
        IPaaS["fa:fa-bolt iPaaS<br/>(Zapier, Make)"]
    end

    Core --> API --> REST
    Core --> WH --> Events

    REST --> CRM
    REST --> ITSM
    REST --> BI

    Events --> HR
    Events --> ERP
    Events --> Comms

    IPaaS --> HR
    IPaaS --> CRM
    IPaaS --> ERP

    IdP -->|"SSO"| Core

    style Core fill:#6366f1,stroke:#4f46e5,color:#fff
    style API fill:#e0234e,stroke:#c41e3a,color:#fff
    style WH fill:#10b981,stroke:#059669,color:#fff
    style IPaaS fill:#ff4a00,stroke:#cc3b00,color:#fff
```

### Common Integration Patterns

| Pattern | Use Case | Implementation |
|---------|----------|---------------|
| Webhook --> iPaaS | Meeting booked -> CRM deal updated | BOOKING_CREATED webhook to Zapier |
| API Polling | Sync bookings to reporting DB | REST API v2 scheduled queries |
| Calendar Sync | Block time from external systems | CalDAV or Google/Outlook Calendar sync |
| SSO/SAML | Centralized authentication | NextAuth SAML provider + IdP config |
| Embed Widget | Scheduling on corporate intranet | Embed SDK (inline or popup mode) |

---

## 7. Security Governance

### Security Architecture Overview

```mermaid
graph TB
    subgraph "Perimeter Security"
        WAF["fa:fa-shield-alt WAF Rules<br/>OWASP Top 10"]
        DDoS["fa:fa-shield-alt DDoS Protection<br/>(CloudFlare/Shield)"]
        TLS["fa:fa-lock TLS 1.3<br/>Certificate Management"]
    end

    subgraph "Application Security"
        Auth["fa:fa-key Authentication<br/>NextAuth.js + JWT"]
        Authz["fa:fa-user-shield Authorization<br/>RBAC + Resource Ownership"]
        Validation["fa:fa-check Input Validation<br/>Zod + TypeScript"]
        CSP["fa:fa-file-code CSP Headers"]
        RateLimit["fa:fa-tachometer-alt Rate Limiting<br/>Per-endpoint"]
    end

    subgraph "Data Security"
        EncAtRest["fa:fa-database Encryption at Rest<br/>PostgreSQL + Credential.key"]
        EncTransit["fa:fa-lock Encryption in Transit<br/>TLS for all connections"]
        SecretMgmt["fa:fa-vault Secret Management<br/>ENV vars / Vault"]
        AuditLog["fa:fa-file-alt Audit Logging<br/>BookingAudit table"]
    end

    subgraph "Operational Security"
        Scanning["fa:fa-search Dependency Scanning<br/>(Dependabot/Snyk)"]
        SAST["fa:fa-code Static Analysis<br/>(TypeScript strict)"]
        Monitoring["fa:fa-eye Security Monitoring"]
    end

    WAF --> Auth
    Auth --> Authz
    Authz --> Validation
    Validation --> EncAtRest

    style WAF fill:#ef4444,stroke:#dc2626,color:#fff
    style Auth fill:#f59e0b,stroke:#d97706,color:#fff
    style EncAtRest fill:#10b981,stroke:#059669,color:#fff
    style Scanning fill:#8b5cf6,stroke:#7c3aed,color:#fff
```

### Secret Rotation Policy

| Secret | Rotation Frequency | Impact of Rotation |
|--------|-------------------|-------------------|
| `NEXTAUTH_SECRET` | Quarterly | Invalidates all active sessions |
| `CALENDSO_ENCRYPTION_KEY` | Carefully planned | Requires re-encryption of all credentials |
| Database password | Monthly | Requires env var update + restart |
| OAuth client secrets | Per provider policy | Requires re-authentication |
| API keys | On compromise/annually | Consumers must update |

### Vulnerability Management

| Control | Tool | Frequency |
|---------|------|-----------|
| Dependency audit | `yarn audit` / Dependabot | Continuous |
| Static analysis | TypeScript strict mode + Biome | Every commit |
| Container scanning | Trivy / Docker Scout | Every build |
| Secret detection | Git pre-commit hooks | Every commit |
| Penetration testing | Manual / automated | Annually |

---

## 8. Cost Analysis & Optimization

### Self-Hosted Cost Breakdown (AWS Example)

| Component | Small (<100 users) | Medium (1K users) | Large (10K users) |
|-----------|-------------------|-------------------|-------------------|
| Compute (EC2/ECS) | $50/mo | $300/mo | $1,200/mo |
| Database (RDS) | $70/mo | $200/mo | $800/mo |
| Redis (ElastiCache) | $25/mo | $100/mo | $300/mo |
| Load Balancer (ALB) | $20/mo | $20/mo | $50/mo |
| Storage (EBS/S3) | $10/mo | $30/mo | $100/mo |
| Bandwidth | $10/mo | $50/mo | $200/mo |
| **Total** | **~$185/mo** | **~$700/mo** | **~$2,650/mo** |

### Cost Optimization Strategies

| Strategy | Savings | Trade-off |
|----------|---------|-----------|
| Reserved instances (1yr) | 30-40% on compute | Commitment required |
| Spot instances for non-prod | 60-90% on dev/staging | May be interrupted |
| Read replicas (defer) | Avoid over-provisioning primary | Slight replication lag |
| CDN for static assets | Reduce origin server load | Cache invalidation complexity |
| Right-sizing | Match resources to actual load | Requires monitoring data |

---

## 9. Technology Lifecycle Management

### Technology Stack Maturity

```mermaid
graph LR
    subgraph "Assess"
        Kysely["Kysely<br/>(raw SQL)"]
        ReactEmail["React Email"]
    end

    subgraph "Trial"
        AppRouter["App Router<br/>(migration in progress)"]
    end

    subgraph "Adopt"
        NextJS["Next.js 13+"]
        TRPC["tRPC"]
        Prisma["Prisma"]
        TypeScript["TypeScript"]
        Tailwind["Tailwind CSS"]
        Docker["Docker"]
        Vitest["Vitest"]
        Playwright["Playwright"]
        Biome["Biome"]
        PostgreSQL["PostgreSQL"]
        Redis["Redis"]
    end

    subgraph "Hold"
        DayJS["Day.js<br/>(prefer date-fns)"]
        PagesRouter["Pages Router<br/>(migrating to App Router)"]
    end

    style Kysely fill:#8b5cf6,stroke:#7c3aed,color:#fff
    style NextJS fill:#10b981,stroke:#059669,color:#fff
    style TRPC fill:#10b981,stroke:#059669,color:#fff
    style Prisma fill:#10b981,stroke:#059669,color:#fff
    style DayJS fill:#ef4444,stroke:#dc2626,color:#fff
    style PagesRouter fill:#ef4444,stroke:#dc2626,color:#fff
```

### Upgrade Strategy

| Technology | Current | Upgrade Path |
|-----------|---------|-------------|
| Node.js | 20.x LTS | Follow LTS schedule (even versions) |
| Next.js | 13+ | Incremental App Router migration |
| PostgreSQL | 13+ | Minor upgrades in-place, major with pg_dump/restore |
| Prisma | Latest | Follow Prisma's release schedule |
| Docker | Latest | Rolling updates in orchestrator |

---

## 10. Operational Excellence

### Monitoring Strategy

| Layer | Metrics | Tools |
|-------|---------|-------|
| Infrastructure | CPU, memory, disk, network | CloudWatch, Prometheus |
| Application | Response time, error rate, throughput | Datadog, New Relic, Axiom |
| Database | Query performance, connections, replication lag | pganalyze, RDS metrics |
| Business | Bookings/day, conversion rate, cancellation rate | Custom dashboards, BI tools |
| External | Calendar API latency, video provider uptime | Synthetic monitoring |

### SLA Targets

| Metric | Target | Measurement |
|--------|--------|-------------|
| Uptime | 99.9% (8.76h downtime/year) | Health endpoint monitoring |
| Response Time (p50) | < 500ms | APM measurement |
| Response Time (p99) | < 3s | APM measurement |
| Booking Success Rate | > 99.5% | Business metric tracking |
| Email Delivery | > 99% | SMTP provider SLA |

### Runbook Topics

| Runbook | Trigger |
|---------|---------|
| Service Restart | Container health check fails |
| Database Failover | Primary DB unreachable |
| Credential Re-encryption | Encryption key rotation |
| Cache Flush | Stale data symptoms |
| Certificate Renewal | TLS cert approaching expiry |
| Capacity Scale-Up | Sustained high utilization |

---

## 11. Risk Assessment

### Risk Matrix

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Database corruption | Low | Critical | Automated backups, replication |
| Credential key compromise | Low | Critical | Secret rotation, access controls |
| External API outage (Google/Outlook) | Medium | High | CalendarCache, graceful degradation |
| DDoS attack | Medium | High | WAF, rate limiting, CDN |
| Dependency vulnerability | Medium | Medium | Automated scanning, quick patching |
| Data breach (user PII) | Low | Critical | Encryption, access controls, audit logs |
| Single point of failure (DB) | Medium | Critical | Multi-AZ, read replicas, failover |
| Cost overrun | Low | Medium | Resource monitoring, budgeting alerts |

### Dependency Risks

| Dependency | Risk Level | Mitigation |
|-----------|-----------|------------|
| PostgreSQL | Low | Mature, widely supported, multiple hosting options |
| Redis | Low | Can operate without (degraded caching) |
| Daily.co (video) | Medium | Replaceable with other video providers |
| Next.js / Vercel | Low | Framework is open source, can fork |
| External Calendar APIs | Medium | CalendarCache provides offline resilience |
| npm ecosystem | Medium | Dependabot, lockfile pinning, audit |

---

## 12. Roadmap Considerations

### Architecture Evolution Opportunities

| Area | Current State | Future State | Effort |
|------|-------------- |-------------|--------|
| API Layer | Dual (tRPC + REST) | Unified gateway | High |
| App Router Migration | Partial | Full App Router | Medium |
| Real-time Updates | Polling | WebSocket / SSE | Medium |
| Background Jobs | Inline processing | Dedicated job queue (BullMQ) | Medium |
| Multi-tenancy | Single database | Schema-per-tenant or row-level | High |
| Observability | Basic logging | OpenTelemetry traces + metrics | Medium |
| Mobile | Responsive web | Native mobile apps (React Native) | High |

### Recommended Investment Areas

1. **Observability**: Implement OpenTelemetry for distributed tracing across tRPC and external API calls
2. **Background Processing**: Extract email sending, webhook delivery, and calendar sync to async job queue
3. **API Gateway**: Unified API gateway for both tRPC and REST with shared auth/rate limiting
4. **Automated Testing**: Expand E2E coverage for critical booking flows
5. **Infrastructure as Code**: Terraform/Pulumi modules for consistent environment provisioning
