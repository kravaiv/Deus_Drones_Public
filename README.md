# DEUS DRONES ERP: SYSTEM ARCHITECTURE & TRACEABILITY SPECIFICATION
> **Enterprise Resource Planning, Hardware BOM Assembly, Embedded AI Governance, and End-to-End Component Traceability Platform for Autonomous Drone Systems**

[![Specification](https://img.shields.io/badge/Specification-IEEE%201016%20Conventions-purple.svg)]()
[![Scope](https://img.shields.io/badge/Scope-Architecture%20%26%20Design%20Specs-blue.svg)]()
[![Architecture](https://img.shields.io/badge/Architecture-Modular%20Monolith-blue.svg)]()
[![AI Governance](https://img.shields.io/badge/AI%20Governance-PII%20Obfuscation%20%26%20Encrypted%20Context-green.svg)]()
[![Security](https://img.shields.io/badge/Security-STRIDE%20%26%20Zero--Trust%20RBAC-red.svg)]()
[![Storage](https://img.shields.io/badge/Storage-PostgreSQL%20ACID-orange.svg)]()
[![CI/CD](https://img.shields.io/badge/CI%2FCD-Docker%20Non--Root%20GHCR-blue.svg)]()

---

> [!NOTE]
> **Repository Scope & Architectural Showcase**:
> This repository serves as a **System Architecture & Technical Specifications Showcase** presenting the engineering design, domain boundaries, finite state machines, AI security governance, threat modeling, and data models of the **Deus Drones ERP** platform.
> Production deployment code, proprietary hardware schematics, and operational database migrations are maintained in a private repository under organizational access control.

---

## 1. Executive Summary

**Deus Drones ERP** is an industrial-grade enterprise inventory, assembly, and lifecycle traceability system engineered for high-throughput drone manufacturing workshops, avionics integration labs, and rapid maintenance facilities.

The platform addresses critical supply chain, security, and engineering bottlenecks in multi-tier hardware production:
- **Zero-Loss Part Traceability:** Strict forward and backward tracking of discrete avionics components (flight controllers, ESC stacks, VTX transmitters, optical payloads, motors) from inbound procurement to specific assembled platforms.
- **Atomic BOM Assembly (v2.2):** Transactional Bill of Materials (BOM) execution supporting default group-batch output, template-bound replenishment (`assembly_template_id`), cross-warehouse component picking, and personal-asset isolation within a single ACID transaction (`SELECT ... FOR UPDATE`).
- **Embedded AI Assistant ("Jarvis"):** Context-aware operational analytics assistant with multi-turn PII obfuscation, domain-separated Fernet encrypted chat history, and RBAC-scoped tool execution.
- **Zero-Trust Financial Isolation:** Strict serializer-level and endpoint-level masking of pricing, margins, unit costs, and procurement receipts from non-privileged roles (`worker`).
- **Resilient Operations & Mobile UX:** Incremental 100-item pagination across 9 registries, double-click idempotency guards, unified confirmation/prompt dialogs, client-authorized backup downloads, and Mobile WebKit OOM protections.

---

## 2. Core Functional Modules

### 2.1. Dual-Mode & Configurable Inventory Ledger
The inventory engine organizes equipment across **15+ configurable hardware domains** (managed via `app/routers/customization.py`) under two distinct mathematical accounting models:
- **Piece-wise Serialized Accounting (`PIECE`):** Unique serialization with individual unit records, dedicated cryptographic QR verification tokens, and strict 1-to-1 operational assignment.
- **Bulk Batch Accounting (`BULK`):** Grouped inventory managed by fractional decimal quantities, shared SKU/QR codes, and atomic deductions during assembly or maintenance.

### 2.2. Atomic Bill of Materials (BOM) Assembly Engine (v2.2)
- **Predefined Engineering Templates:** Standardized BOM recipes for fixed configurations with configurable pricing modes (`use_selling_price`) and 64-character specific inventory number matching.
- **Group-Batch & Template Replenishment:** Default group-batch output mode (`batch-mode-group`) with safe replenishment of existing finished goods validated against `assembly_template_id`.
- **Cross-Warehouse Component Picking & Ownership Isolation:** Automatic multi-warehouse stock aggregation during assembly while strictly isolating technician-owned personal components (`PERSONAL`) from general workshop builds unless explicitly authorized.
- **Referential Protection (`ON DELETE RESTRICT`):** Assembled platforms retain permanent relational links to all consumed sub-assemblies.

### 2.3. Order Orchestration & Order Services Journal (CRM)
- **Lifecycle Finite State Machine:** Deterministic progression through validated operational stages: `NEW` -> `IN_PROGRESS` -> `READY` -> `ISSUED`, with server-side transition guards blocking unauthorized rollbacks or unallocated completions.
- **Order Services Ledger (`order_services`):** Arbitrary per-order engineering services with independent performer payout tracking (`is_paid`) decoupled from client order settlement, feeding into period-filtered financial analytics.
- **Collision-Free Sequence Generation:** Transactional advisory locking (`pg_advisory_xact_lock`) eliminates order number race conditions across concurrent multi-user terminals.

### 2.4. Embedded AI Assistant & Governance (`app/routers/ai.py`, `app/ai/*`)
- **Multi-Turn PII Obfuscation:** Deterministic pseudonymization (`existing_token_map`) masks personnel names, customer identifiers, and sensitive entities across multi-turn conversation windows before external LLM invocation.
- **Encrypted Chat Persistence:** Conversation sessions (`ai_chat_sessions`, `ai_chat_messages`) are encrypted at rest via Fernet (AES-128-CBC + HMAC-SHA256) using a dedicated `CHAT_ENCRYPTION_KEY` isolated from JWT signing keys.
- **RBAC-Scoped Tool Execution:** AI analytics tools enforce caller role context, blocking procurement analytics and masking financial metrics when invoked by `worker` accounts.

### 2.5. Governance & Append-Only Audit Logging
- **Append-Only Audit Trail:** Detailed mutation logging (`admin`-scoped inspection) capturing actor ID, timestamp, trusted client IP, mutated entity, and full JSON state deltas.
- **Controlled Taxonomies:** Critical categorical attributes (`Readiness Class`, `Operational Condition`, `Completeness`) are strictly constrained to predefined database enums.

---

## 3. High-Level Architecture

The platform is designed as an enterprise **Modular Monolith** prioritizing transactional safety, zero-trust RBAC, and operational resilience.

```mermaid
graph TD
    subgraph Presentation ["Presentation Layer"]
        PWA["PWA Web Client (ES6+ / Obsidian & Paper Themes)"]
        SW["Service Worker (App Shell & Network-First Gateway)"]
        Scan["Hardware Camera QR Scanner (Html5-QRCode)"]
        UX["Pagination (100/page), Unified Confirm Engine & Double-Click Guard"]
    end

    subgraph Application ["Application & Zero-Trust Security Layer"]
        API["FastAPI REST API Gateway"]
        Auth["Security Provider (OAuth2 JWT / flock Ephemeral Sync / Trusted CIDR IP)"]
        RBAC["RBAC & Financial Masking Enforcement"]
        Audit["Append-Only Audit Logger"]
    end

    subgraph AI_Layer ["Embedded AI Orchestrator"]
        AISvc["AI Assistant Router & Service"]
        PII["Multi-Turn PII Obfuscator"]
        AIEnc["Fernet Chat Store (CHAT_ENCRYPTION_KEY)"]
        AITools["RBAC-Scoped Analytics Tools"]
    end

    subgraph Domain ["Domain Services Layer"]
        InvSvc["Inventory & Customization Service"]
        BOMSvc["Atomic BOM v2.2 & Cross-Warehouse Engine"]
        OrderSvc["Order Dispatch & Services Ledger"]
        FinSvc["Financial Valuation & Margin Engine"]
        OpSvc["Operational Movement & Repair Service"]
        SysSvc["System Backup & Client Export Service"]
        ExportSvc["Reporting & Export Service (OpenPyXL)"]
    end

    subgraph Persistence ["Data & Concurrency Layer"]
        ORM["SQLAlchemy 2.0 (Transactional Unit of Work)"]
        LockMgr["Row-Level (FOR UPDATE) & Advisory Lock Manager"]
        PG[("PostgreSQL Relational Engine (ACID, WAL)")]
    end

    PWA --> SW
    Scan --> PWA
    UX --> PWA
    SW --> API
    API --> Auth
    Auth --> RBAC
    RBAC --> Audit
    Audit --> AISvc
    AISvc --> PII
    AISvc --> AIEnc
    AISvc --> AITools
    AITools --> ORM
    Audit --> InvSvc
    Audit --> BOMSvc
    Audit --> OrderSvc
    Audit --> FinSvc
    Audit --> OpSvc
    Audit --> SysSvc
    Audit --> ExportSvc
    InvSvc --> ORM
    BOMSvc --> ORM
    OrderSvc --> ORM
    FinSvc --> ORM
    OpSvc --> ORM
    SysSvc --> ORM
    ExportSvc --> ORM
    ORM --> LockMgr
    LockMgr --> PG
```

---

## 4. Technical Stack

| Tier | Technology | Technical Purpose |
|---|---|---|
| **Backend Engine** | Python 3.12+, FastAPI, Starlette | High-performance asynchronous REST API framework |
| **ORM & Concurrency** | SQLAlchemy 2.0, PostgreSQL Driver | Declarative relational schema, session lifecycle, row & advisory locks |
| **Database Engine** | PostgreSQL (ACID, WAL enabled) | Relational storage with strict foreign keys, enums, and idempotent migrations |
| **Authentication & RBAC** | OAuth2 Password Bearer, signed JWT, CIDR proxy validation | Stateless cryptographic tokens, `flock` worker sync, role & field-level gating |
| **AI & Cryptography** | Google GenAI SDK, `cryptography` (Fernet) | PII-obfuscated analytics assistant with versioned encrypted chat storage |
| **Client UI Shell** | HTML5, CSS3 Variables (Dark/Light), Vanilla JS (ES6) | Framework-less responsive interface with WebKit OOM protections |
| **Mobile Integration** | Service Worker, Web App Manifest | Installable Progressive Web Application (PWA) |
| **Optical Identification** | Html5-QRCode, QRCode.js | Client-side cryptographic QR generation and camera decoding |
| **Document & CI/CD** | OpenPyXL, Docker (non-root `1000:1000`), GitHub Actions | Spreadsheet exports, GHCR image delivery, pre-deploy backups |

---

## 5. Role-Based Access Control (RBAC) & Financial Isolation

The system enforces the Principle of Least Privilege (PoLP) and zero-trust financial isolation across three standardized operational roles:

| Operational Capability | Worker (`worker`) | Lead Technician (`leader`) | Administrator (`admin`) |
|---|:---:|:---:|:---:|
| Read Inventory Registry & Search (Prices Masked for Worker) | Yes | Yes | Yes |
| Scan & Resolve Optical QR Tokens | Yes | Yes | Yes |
| Execute Assignment Check-out / Check-in | Yes | Yes | Yes |
| Create & Transition Assigned Orders (Lifecycle-Guarded) | Yes | Yes | Yes |
| Submit Workshop Repair Tickets | Yes | Yes | Yes |
| Query AI Assistant (Scoped to Non-Financial Operations) | Yes | Yes | Yes |
| Execute BOM Platform Assemblies & Cross-Warehouse Picks | No | Yes | Yes |
| Create / Retire Inventory SKUs & Customize Categories | No | Yes | Yes |
| Govern Order Quotations, Costs, Services & Margins | No | Yes | Yes |
| Inspect Financial Analytics & Purchase Receipts | No | Yes | Yes |
| Export Analytical Reports & Transfer Deeds | No | Yes | Yes |
| Inspect Append-Only Audit Trail Logs | No | No | Yes |
| Manage User Accounts & Roles | No | No | Yes |
| Trigger Database Backups & Client Downloads | No | No | Yes |

---

## 6. Reliability, CI/CD & Disaster Recovery Highlights

- **Concurrency Protection:** Row-level locks (`SELECT ... FOR UPDATE`) and advisory locks (`pg_advisory_xact_lock`) eliminate lost updates and sequence collisions.
- **Non-Root Containerization:** Docker runtime executes as unprivileged `appuser` (UID/GID `1000:1000`) with automated volume permission normalization and port isolation (`<APP_PORT>` / PostgreSQL `<DB_PORT>`).
- **Pre-Deploy Hot Backups & Rotation:** Automated compressed `pg_dump` snapshots before every deployment with 5-snapshot rolling retention and adaptive `/health` polling (with automatic container log diagnostics on failure).
- **Automated Verification:** 199+ `pytest` integration and security regression tests covering RBAC financial masking, AI PII obfuscation, BOM atomicity, and UI/API invariants.

---

## 7. Specifications & Documentation Index

- **[System Architecture Specification](ARCHITECTURE.md)** — IEEE 1016 SDD topology, ER model, embedded AI architecture, concurrency locking, and frontend UX engineering.
- **[Traceability & Hardware Lifecycle](TRACEABILITY_AND_LIFECYCLE.md)** — Dual-mode inventory models, G0–G3 readiness FSM, cross-warehouse BOM replenishment, and order service lifecycles.
- **[Security, Governance & Resilience](SECURITY_AND_RELIABILITY.md)** — STRIDE threat modeling, multi-turn AI PII obfuscation, zero-trust financial isolation, network hardening, and CI/CD recovery.
