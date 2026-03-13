# MiniERP SaaS Platform

A production-ready, high-throughput, high-availability, high-security, multi-tenant SaaS ERP platform for SMEs.

---

## Table of Contents

- [1. Vision](#1-vision)
- [2. Strategic Goal](#2-strategic-goal)
- [3. Platform Scope](#3-platform-scope)
- [4. Core Product Capabilities](#4-core-product-capabilities)
- [5. Target Users](#5-target-users)
- [6. Architecture Goal](#6-architecture-goal)
- [7. High-Level Architecture](#7-high-level-architecture)
- [8. Multi-Tenant Strategy](#8-multi-tenant-strategy)
- [9. Service Decomposition](#9-service-decomposition)
- [10. Data Architecture](#10-data-architecture)
- [11. Scalability Strategy](#11-scalability-strategy)
- [12. High Availability Strategy](#12-high-availability-strategy)
- [13. Security Strategy](#13-security-strategy)
- [14. Event-Driven and Background Processing](#14-event-driven-and-background-processing)
- [15. Domain Modules](#15-domain-modules)
- [16. Reporting and Analytics](#16-reporting-and-analytics)
- [17. Observability and Operations](#17-observability-and-operations)
- [18. Suggested Technology Stack](#18-suggested-technology-stack)
- [19. Deployment Direction](#19-deployment-direction)
- [20. Key Design Principles](#20-key-design-principles)
- [21. Risks and Trade-offs](#21-risks-and-trade-offs)
- [22. Long-Term Expansion](#22-long-term-expansion)
- [23. Summary](#23-summary)

---

## 1. Vision

MiniERP SaaS is a cloud-native ERP platform built for small and medium-sized enterprises that need a secure, scalable, subscription-based business system with strong reliability, tenant isolation, and long-term extensibility.

The platform supports multiple tenant companies on a shared SaaS infrastructure while preserving strict logical data isolation, operational resilience, and service scalability.

---

## 2. Strategic Goal

The platform is designed to provide:

- **High throughput** for transactional business workflows
- **High availability** for continuous tenant operations
- **High security** for tenant isolation and business data protection
- **Multi-tenant SaaS support** with subscription-based monetization
- **Scalable domain architecture** that can evolve from modular domain boundaries to independently scalable services
- **Operational readiness** through observability, background processing, fault tolerance, and clear separation of responsibilities

In short, the target platform is:

> A production-grade, secure, scalable, multi-tenant SaaS ERP platform for SMEs, built with shared infrastructure, strict tenant-aware architecture, selective data partitioning, and a long-term upgrade path toward stronger isolation and independent scaling where needed.

---

## 3. Platform Scope

The platform covers both **SaaS platform capabilities** and **ERP business capabilities**.

### SaaS platform scope
- Tenant registration and provisioning
- Subscription plans and billing lifecycle
- Feature entitlements by plan
- Tenant-level settings and branding
- Identity and access management
- Platform administration
- Notifications and auditability
- Usage tracking and operational controls

### ERP business scope
- Customer management
- Product and catalog management
- Sales order lifecycle
- Invoice and payment tracking
- Inventory and stock movement management
- Reporting and dashboard insights
- Branch and warehouse-aware operations

---

## 4. Core Product Capabilities

### Platform capabilities
- Multi-tenant onboarding
- Tenant lifecycle management
- Subscription and billing
- Feature flagging by plan
- User invitation and role management
- Audit logs
- Notification framework
- Super admin controls

### Business capabilities
- Customer master data
- Product master data
- Sales orders
- Quotations
- Invoicing
- Payment tracking
- Stock balance management
- Stock-in, stock-out, and adjustment
- Low-stock alerts
- Business dashboards and reports

---

## 5. Target Users

### Tenant-side users
- Business Owner
- Company Admin
- Manager
- Sales Staff
- Accountant
- Warehouse Staff

### Platform-side users
- Platform Administrator
- System Operator
- Support Team

---

## 6. Architecture Goal

The platform architecture is designed around the following target qualities:

### Throughput
The system must sustain a high volume of concurrent tenant activity across transactional domains such as sales, invoicing, notifications, and inventory movement.

### Availability
The platform should continue operating despite node failure, service restarts, and infrastructure-level interruptions, with deployment and recovery strategies designed for operational continuity.

### Security
Tenant data must be logically isolated and protected by multiple security layers, including application-level authorization, tenant-aware data access, authentication hardening, auditing, and secure infrastructure controls.

### Evolvability
The architecture should support gradual evolution:
- start from strong domain boundaries
- separate pressure points when scale demands it
- preserve future service boundaries while keeping the operational model manageable

---

## 7. High-Level Architecture

The platform is designed as a **multi-layer SaaS system**.

### Main architectural layers
- **Frontend layer**
  - Angular-based web application
- **Edge layer**
  - API gateway / reverse proxy
  - TLS termination
  - routing
  - rate limiting
- **Application layer**
  - ASP.NET Core backend services
  - stateless request processing
  - domain modules or independently deployable services over time
- **Data layer**
  - PostgreSQL transactional database cluster
  - Redis caching layer
  - object/file storage
- **Async processing layer**
  - background job processing
  - event-driven workflows
  - notification delivery
- **Operations layer**
  - logs
  - metrics
  - tracing
  - audit trails
  - health checks
  - alerting

### Architectural direction
The platform is intentionally designed with clear domain boundaries so that it can begin with centralized deployment and progressively evolve toward more distributed services where justified by throughput, availability, or operational scaling needs.

---

## 8. Multi-Tenant Strategy

### Chosen approach
The current target approach is:

- **Shared database**
- **Shared schema**
- **Tenant-aware data model using `tenant_id`**
- **Selective partitioning for heavy tenant-owned transactional tables**

This means the platform does not isolate tenants by default using one database per tenant. Instead, it uses a shared data platform while enforcing strict logical isolation.

### Why this approach
This model offers a strong balance between:
- infrastructure cost efficiency
- operational simplicity
- centralized maintenance
- onboarding speed
- long-term scalability

### Isolation rules
- Every tenant-owned business table must include `tenant_id`
- Every tenant-scoped query must enforce tenant filtering
- Backend services must derive tenant context server-side
- Unique constraints must usually be tenant-scoped
- Cross-tenant references must be prevented
- Tenant membership, role, permission, and subscription checks must all be enforced before business operations execute

### Selective partitioning
Partitioning is not intended for every table. It is reserved for large, high-write, append-heavy, or time-series-like tables such as:
- stock transactions
- audit logs
- notifications
- sales orders
- invoice events

This helps improve:
- query pruning
- maintenance
- archive strategy
- write/read performance at scale

### Long-term tenancy evolution
The architecture keeps open the possibility of a hybrid tenancy model in the future:
- standard tenants on shared infrastructure
- premium or heavy tenants on dedicated isolation models if needed

---

## 9. Service Decomposition

The final platform direction supports the following service boundaries.

### 1. API Gateway
Responsible for:
- request routing
- edge security controls
- rate limiting
- request correlation
- tenant-aware request entry
- TLS termination integration

### 2. Identity Service
Responsible for:
- authentication
- refresh token lifecycle
- password reset
- user identities
- tenant membership
- roles and permissions

### 3. Tenant Service
Responsible for:
- tenant provisioning
- company profile
- branch management
- warehouse management
- department management
- tenant settings
- onboarding state

### 4. Subscription and Billing Service
Responsible for:
- plan catalog
- trial lifecycle
- subscription lifecycle
- plan limits
- feature entitlements
- billing history
- payment records

### 5. Customer Service
Responsible for:
- customer records
- customer groups
- customer contacts
- customer profile management

### 6. Product Catalog Service
Responsible for:
- products
- product categories
- SKU rules
- pricing reference data
- units of measure

### 7. Sales Service
Responsible for:
- quotations
- sales orders
- order state transitions
- invoices
- payment allocation
- receivable-related sales tracking

### 8. Inventory Service
Responsible for:
- stock balances
- stock movement
- stock-in
- stock-out
- stock adjustment
- low-stock monitoring inputs

### 9. Notification Service
Responsible for:
- in-app notifications
- email notifications
- reminder delivery
- alert templates
- delivery logs

### 10. Reporting Service
Responsible for:
- dashboards
- read-model aggregation
- business summaries
- export generation
- cross-domain reporting views

### 11. Audit Log Service
Responsible for:
- activity logs
- immutable audit trails
- query/search of security-sensitive actions

### 12. File Service
Responsible for:
- attachment metadata
- file access policy
- company logos
- business document storage integration

### 13. Platform Administration Service
Responsible for:
- global tenant oversight
- plan administration
- platform controls
- tenant suspension/reactivation
- feature management at platform level

### Service decomposition principle
These capabilities represent the intended domain boundaries of the full platform and define the long-term service ownership model.

---

## 10. Data Architecture

### Primary transactional store
**PostgreSQL** is the primary transactional database.

It is selected because it supports:
- strong transactional consistency
- relational integrity
- indexing flexibility
- robust query support
- long-term maintainability for ERP workloads

### Tenant-aware data model
Tenant-owned entities include:
- customers
- products
- branches
- warehouses
- sales orders
- sales order items
- invoices
- stock balances
- stock transactions
- notifications
- audit records

Each must carry tenant ownership information directly or through a strictly enforced domain relationship.

### Indexing strategy
Common index patterns will include `tenant_id` as a leading dimension, for example:
- `(tenant_id, created_at)`
- `(tenant_id, status, created_at)`
- `(tenant_id, warehouse_id, created_at)`
- `(tenant_id, sku)`
- `(tenant_id, email)`

### Partitioning strategy
Heavy tables are candidates for partitioning to improve performance and operational maintenance. Partitioning is used as a scale optimization, not as a substitute for tenant isolation.

### Read/write strategy
The platform direction includes:
- primary DB for writes
- read replicas for selected read-heavy operations
- connection pooling
- strict transaction design for critical business workflows

### Reporting separation
Reporting workloads should gradually move away from hot transactional paths through:
- read-optimized projections
- scheduled aggregations
- async processing
- separate reporting reads where needed

---

## 11. Scalability Strategy

The system is designed to scale horizontally in the application layer and selectively in the data layer.

### Application scalability
- stateless API services
- horizontal scale-out behind a load balancer
- no business session state stored in application memory
- externalized cache and storage dependencies

### Data scalability
- tenant-aware indexing
- selective partitioning on large tables
- read replicas
- reduction of expensive cross-domain joins in hot paths

### Async scalability
Heavy or non-immediate workloads should move out of synchronous request paths, including:
- email sending
- notification fanout
- export generation
- report refresh
- subscription reminders
- audit enrichment
- webhook delivery

### Domain scalability
As throughput increases, the platform can independently scale high-pressure domains first, such as:
- notifications
- reporting
- billing
- inventory event processing

---

## 12. High Availability Strategy

The platform is designed with high availability as a system-level property, not just an application concern.

### App layer HA
- multiple stateless application instances
- health checks
- rolling deployment support
- failure isolation between nodes

### Data layer HA
- database replication
- automated backup schedules
- restore procedures
- connection resiliency
- clear failover planning

### Cache HA
- Redis deployed with resilience strategy
- cache treated as an acceleration layer, not the single source of truth

### Job processing HA
- redundant worker instances
- retry support
- idempotent handlers
- safe reprocessing behavior

### File/storage HA
- durable object storage
- avoid single-node local-disk dependency for important files

---

## 13. Security Strategy

Security is one of the main architectural pillars of the platform.

### Identity security
- secure password hashing
- JWT access tokens
- refresh token lifecycle management
- short-lived access tokens
- server-side validation of all tokens

### Tenant isolation security
- tenant context derived and enforced server-side
- backend authorization required on every business request
- no trust in frontend-provided tenant isolation
- tenant-scoped constraints and domain validations

### Authorization model
Authorization must evaluate:
1. user identity
2. tenant membership
3. role/permission
4. branch/warehouse scope if applicable
5. subscription entitlement for feature access

### Auditability
Sensitive actions must be tracked, such as:
- login
- password/security actions
- user invitation or role changes
- subscription changes
- sales order updates
- invoice-related actions
- stock adjustments
- admin-level actions

### Infrastructure security
- TLS in transit
- secure secret management
- least-privilege access between services
- input validation
- rate limiting
- secure logging
- vulnerability-aware dependency management

### Defense in depth
The platform direction supports adding deeper controls such as:
- row-level security at the database layer
- stronger policy-based access
- dedicated infrastructure lanes for high-security tenants in the future

---

## 14. Event-Driven and Background Processing

Not all business operations should run synchronously inside user request flows.

### Background processing use cases
- subscription expiry reminders
- low stock alerts
- email sending
- invoice overdue notifications
- report generation
- audit enrichment
- periodic cleanups
- usage tracking jobs

### Event-driven use cases
Typical events may include:
- `TenantCreated`
- `SubscriptionActivated`
- `UserInvited`
- `SalesOrderConfirmed`
- `InvoiceIssued`
- `PaymentRecorded`
- `StockAdjusted`
- `LowStockDetected`

### Processing principle
Synchronous requests should only do the minimum required to complete critical business transactions. Non-critical side effects should be executed asynchronously wherever possible.

This improves:
- throughput
- reliability
- latency
- failure isolation

---

## 15. Domain Modules

### Identity and Access Management
- login
- refresh token
- user management
- role management
- permission enforcement

### Tenant and Organization Management
- company profile
- branches
- warehouses
- departments
- settings
- onboarding progress

### Subscription and Billing
- plans
- tenant subscriptions
- limits
- billing records
- payment status
- feature access

### Customer Management
- customer profiles
- groups
- contacts
- tenant-scoped customer records

### Product Catalog
- products
- categories
- unit of measure
- SKU
- status and pricing references

### Sales
- quotations
- sales orders
- order items
- invoices
- payment tracking
- receivable-related flow

### Inventory
- stock visibility
- stock movement
- adjustments
- threshold checks
- warehouse-aware tracking

### Notifications
- in-app alerts
- email alerts
- reminder schedules
- event-based communication

### Reporting
- tenant dashboards
- sales summaries
- inventory summaries
- receivable summaries
- exportable read views

### Administration
- plan management
- tenant control
- platform-level monitoring
- support and operational actions

---

## 16. Reporting and Analytics

Reporting is treated as a distinct concern from core transactional processing.

### Reporting goals
- give management visibility without slowing down primary transactions
- support tenant dashboards
- support export-friendly business reporting
- aggregate cross-domain information safely

### Reporting approach
- summary endpoints
- materialized or projected read models when needed
- filtered dashboard queries by date, branch, warehouse, or business status
- export generation through asynchronous or controlled workflows for heavier reports

### Important principle
Heavy reports must not overload hot OLTP tables during peak transactional activity.

---

## 17. Observability and Operations

A production-grade platform must be observable.

### Logging
- structured application logs
- correlation IDs
- tenant-aware context in logs where safe
- security-sensitive event logging

### Metrics
- request latency
- error rate
- throughput
- job queue backlog
- DB performance
- tenant usage
- cache hit/miss metrics

### Tracing
Distributed or modular request tracing should be supported to diagnose:
- slow request chains
- cross-service dependencies
- async processing delays

### Health monitoring
- readiness checks
- liveness checks
- DB connectivity checks
- worker health checks
- alert thresholds

### Operational readiness
The platform should support:
- incident investigation
- capacity monitoring
- rollback-aware deployment
- backup verification
- disaster recovery procedures

---

## 18. Suggested Technology Stack

### Frontend
- **Angular**
- TypeScript
- component library such as PrimeNG or Angular Material

### Backend
- **ASP.NET Core**
- Web API architecture
- strong middleware and policy support
- background job support
- structured logging

### Database
- **PostgreSQL**
- relational transactional store
- tenant-aware indexing
- selective partitioning on heavy tables

### Cache
- **Redis**
- caching
- short-lived state support
- performance acceleration
- optional distributed coordination use cases

### Background/Async
- Hangfire initially, or queue/event infrastructure as the platform matures

### File storage
- object storage compatible solution for attachments and business documents

### Edge and deployment
- Nginx or API gateway
- containerized deployment
- scalable runtime infrastructure

### Why this stack
This stack aligns with:
- enterprise backend development
- transactional business systems
- maintainable domain modeling
- future service decomposition
- operational growth path

---

## 19. Deployment Direction

The long-term platform is intended for containerized, horizontally scalable deployment.

### Deployment characteristics
- multiple app instances
- reverse proxy / gateway
- centralized config and secrets
- dedicated DB and cache infrastructure
- worker processes for background jobs
- object storage integration
- operational observability stack

### Evolution path
The deployment model should support:
- centralized deployment early
- domain-level service separation later
- scaling by operational pressure, not by premature complexity

---

## 20. Key Design Principles

1. **Tenant isolation is mandatory**
2. **Shared infrastructure must never weaken security**
3. **Synchronous paths should stay lean**
4. **High-volume side effects should be asynchronous**
5. **Hot transactional paths must stay optimized**
6. **Authorization is a backend concern**
7. **Observability is part of the product architecture**
8. **Scalability should be intentional, not assumed**
9. **Availability requires infrastructure design, not just code quality**
10. **Architecture must preserve an upgrade path for heavier tenants and heavier workloads**

---

## 21. Risks and Trade-offs

### Shared database trade-off
Benefits:
- cost efficiency
- easier operations
- fast onboarding

Risks:
- stricter need for tenant-safe query design
- noisy-neighbor potential
- more care needed for reporting and indexing

### Service decomposition trade-off
Benefits:
- independent scale potential
- clear ownership boundaries
- better isolation of operational pressure points

Risks:
- more infrastructure complexity
- harder debugging
- distributed consistency challenges

### Selective partitioning trade-off
Benefits:
- better performance on large hot tables
- improved maintenance

Risks:
- migration and operational complexity
- not useful if applied too early or too broadly

---

## 22. Long-Term Expansion

Possible future directions include:
- supplier and purchase management
- accounting lite
- HR lite
- approval workflows
- external integrations
- partner APIs
- dedicated tenant isolation tiers
- stronger policy engines
- data warehouse / BI pipeline
- machine learning or forecasting modules
- multi-region support
- disaster recovery improvements
- premium compliance-oriented deployment models

---

## 23. Summary

MiniERP SaaS is designed as a production-oriented, multi-tenant ERP platform for SMEs.

Its architectural direction is based on:

- **shared-database multi-tenancy with strict tenant-aware design**
- **tenant-scoped indexing and selective partitioning**
- **stateless scalable backend services**
- **high-availability infrastructure principles**
- **defense-in-depth security**
- **async/event-driven support for non-critical workloads**
- **clear domain boundaries for gradual service decomposition**

The current solution direction intentionally balances:
- performance
- security
- operational cost
- maintainability
- long-term scalability

This makes the platform suitable as a strong foundation for a real SaaS ERP system serving multiple SME tenants on shared infrastructure with a clear path toward enterprise-grade robustness.