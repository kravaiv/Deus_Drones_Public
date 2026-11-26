# System Architecture Specification (Deus Drones ERP)
> **Structured following IEEE 1016 SDD conventions**

---

## 1. Architectural Goals & Design Philosophy

The **Deus Drones ERP** architecture is designed around deterministic state management, transactional integrity, zero-trust financial isolation, and safe AI integration. High-throughput assembly and maintenance workshops require immediate real-time responsiveness with zero risk of concurrency-induced stock anomalies or unauthorized financial disclosure.

### Core Architectural Principles:
1. **Modular Monolith:** Co-locating presentation, domain services, AI orchestration, and persistence interfaces within a single cohesive deployment unit to eliminate network partitioning overhead while maintaining strict internal module boundaries.
2. **Strict Referential Integrity:** Foreign keys with explicit deletion rules (`ON DELETE RESTRICT` for assembled assets and consumed components; `ON DELETE SET NULL` for template references) guarantee permanent production genealogy.
3. **Database-Level Concurrency Isolation:** Critical inventory decrements and state transitions utilize pessimistic row-level locking (`SELECT ... FOR UPDATE`) and transactional advisory locks (`pg_advisory_xact_lock`) in PostgreSQL.
4. **Zero-Trust Role & Field Isolation:** Financial fields (`customer_price`, `selling_price`, `unit_cost`, service `cost`) and procurement receipts are stripped at the backend serialization boundary for non-privileged roles, with server-side preservation preventing client-form zeroing on `PUT` updates.
5. **Governed AI Integration:** The embedded AI assistant operates over anonymized multi-turn context with domain-separated encryption at rest and RBAC-scoped tool execution.

---

## 2. Layered System Decomposition

```mermaid
graph TD
    subgraph Presentation ["Client / Presentation Tier"]
        PWA["Responsive PWA Shell (ES6+ / Dark & Light Tokens)"]
        SW["Service Worker (Offline Shell & Cache-Busted Assets)"]
        Scanner["Camera Barcode Scanner (Html5-QRCode)"]
        UIEngine["100-Item Pagination, Unified Confirm Engine & Double-Click Guard"]
    end

    subgraph Transport ["Transport & Zero-Trust Security Tier"]
        FastAPI["FastAPI REST Router"]
        OAuth["JWT Auth + flock Ephemeral Secret Sync + CIDR Proxy IP"]
        RBAC["RBAC & Field-Level Financial Masking"]
        AuditMW["Append-Only Audit Logging Interceptor"]
    end

    subgraph AI ["Embedded AI Orchestration Tier"]
        AIRouter["AI Router (/api/v1/ai)"]
        PIIObf["Multi-Turn PII Obfuscator (existing_token_map)"]
        ChatEnc["3-Tier Fernet Encryption (CHAT_ENCRYPTION_KEY)"]
        AITools["RBAC-Scoped Analytics Tools"]
    end

    subgraph Domain ["Domain & Service Tier"]
        ItemService["Inventory & Customization Service"]
        BOMService["BOM v2.2 & Cross-Warehouse Engine"]
        OrderService["Order Dispatch & Services Ledger"]
        FinService["Financial Valuation & Performer Payout Engine"]
        AssignmentService["Operational Assignment Service (Issue/Return)"]
        RepairService["Maintenance & Overhaul Service"]
        BackupService["System Backup & Client Download Service"]
        ExportService["Document & Spreadsheet Generation Service"]
    end

    subgraph Persistence ["Data Persistence Tier"]
        UnitOfWork["SQLAlchemy 2.0 Session / Unit of Work"]
        Locking["Row (FOR UPDATE) & Advisory Lock Manager"]
        PostgreSQL[("PostgreSQL Relational Engine (15 Tables, ACID, WAL)")]
    end

    PWA --> SW
    Scanner --> PWA
    UIEngine --> PWA
    SW --> FastAPI
    FastAPI --> OAuth
    OAuth --> RBAC
    RBAC --> AuditMW
    AuditMW --> AIRouter
    AIRouter --> PIIObf
    AIRouter --> ChatEnc
    AIRouter --> AITools
    AITools --> UnitOfWork
    AuditMW --> ItemService
    AuditMW --> BOMService
    AuditMW --> OrderService
    AuditMW --> FinService
    AuditMW --> AssignmentService
    AuditMW --> RepairService
    AuditMW --> BackupService
    AuditMW --> ExportService
    ItemService --> UnitOfWork
    BOMService --> UnitOfWork
    OrderService --> UnitOfWork
    FinService --> UnitOfWork
    AssignmentService --> UnitOfWork
    RepairService --> UnitOfWork
    BackupService --> UnitOfWork
    ExportService --> UnitOfWork
    UnitOfWork --> Locking
    Locking --> PostgreSQL
```

---

## 3. Relational Schema & Entity-Relationship Model

The PostgreSQL database encompasses **15 relational tables** enforcing strict foreign-key and check constraints:

```mermaid
erDiagram
    User ||--o{ Item : "responsible_person"
    User ||--o{ IssueReturn : "issued_by"
    User ||--o{ AuditLog : "performed_by"
    User ||--o{ AssemblyLog : "assembled_by"
    User ||--o{ AIChatSession : "owns"

    AIChatSession ||--o{ AIChatMessage : "contains (CASCADE)"

    Item ||--o{ IssueReturn : "item_id"
    Item ||--o{ Repair : "item_id"
    Item ||--o{ WriteOff : "item_id"
    Item ||--o{ Purchase : "item_id"
    Item ||--o{ AssemblyConsumedItem : "consumed_item_id"

    BOMTemplate ||--o{ BOMItem : "template_id"
    BOMTemplate ||--o{ AssemblyLog : "template_id"
    BOMTemplate ||--o{ Item : "assembly_template_id (SET NULL)"

    AssemblyLog ||--|{ AssemblyConsumedItem : "assembly_log_id (RESTRICT)"
    AssemblyLog ||--|| Item : "created_item_id (RESTRICT)"

    Order ||--o{ OrderService : "order_id (CASCADE)"

    User {
        int id PK
        string username UK
        string full_name
        enum role "admin, leader, worker"
        boolean is_active
        datetime created_at
    }

    Item {
        int id PK
        string inventory_number UK
        string category
        enum accounting_type "PIECE, BULK"
        string name
        string model
        decimal quantity
        enum readiness_class "G0, G1, G2, G3"
        enum status "OPERATIONAL, INCOMPLETE, IN_REPAIR, DONOR, NEW, WRITTEN_OFF"
        enum ownership_type "GENERAL, PERSONAL"
        int assembly_template_id FK "SET NULL"
        decimal selling_price
        datetime created_at
        datetime updated_at
    }

    BOMTemplate {
        int id PK
        string name UK
        string target_category
        decimal default_selling_price
        boolean is_active
    }

    BOMItem {
        int id PK
        int template_id FK
        string component_category
        string specific_inventory_number "VARCHAR(64)"
        decimal default_quantity
        boolean use_selling_price
    }

    Order {
        int id PK
        string order_number UK
        string customer
        string status "NEW, IN_PROGRESS, READY, ISSUED"
        string priority "LOW, NORMAL, URGENT, CRITICAL"
        string assigned_to
        decimal cost_price
        decimal customer_price
        text items_json
        datetime created_at
    }

    OrderService {
        int id PK
        int order_id FK "CASCADE"
        string service_name
        string performer
        decimal cost
        boolean is_paid
        datetime created_at
    }

    AIChatSession {
        int id PK
        int user_id FK
        string title
        datetime created_at
    }

    AIChatMessage {
        int id PK
        int session_id FK "CASCADE"
        string role "user, assistant"
        text encrypted_content
        datetime created_at
    }
```

---

## 4. Embedded AI Assistant Architecture (`app/ai/*`)

The platform embeds an operational AI assistant ("Jarvis") capable of querying live inventory, order statuses, and operational metrics without leaking sensitive personnel data or bypassing RBAC:

1. **Multi-Turn PII Obfuscation (`app/ai/obfuscation.py`):**
   - Before any prompt or conversation history slice (`chat_history[-6:]`) is transmitted to the external LLM provider, personal identifiers (technician names, customer names, phone numbers) are replaced with deterministic pseudonyms.
   - Passing `existing_token_map` across turns guarantees stable token consistency within a session without exposing real PII.
2. **Domain-Separated Chat Encryption (`app/ai/encryption.py`):**
   - Chat messages are encrypted at rest using Fernet symmetric encryption.
   - The encryption key is derived via SHA-256 domain separation (`CHAT_ENCRYPTION_KEY` -> `v2` key, with backward-compatible `v1` -> `legacy` fallback chain), ensuring JWT signing keys and chat encryption keys remain cryptographically isolated.
3. **RBAC-Scoped Tool Calls (`app/ai/tools.py`):**
   - Tool executors (`execute_orders_analytics`, `execute_operations_analytics`) receive the authenticated `current_user` dependency.
   - For `worker` accounts, procurement analytics are blocked and selling prices / service costs are masked before reaching the model context.

---

## 5. Concurrency Control & Atomic BOM Execution

### 5.1. Pessimistic Row-Level & Advisory Locking
All mutating inventory operations acquire exclusive row locks via SQLAlchemy `with_for_update()` in PostgreSQL, while sequential order numbers (`ORD-YYYY-XXXX`) are serialized via `SELECT pg_advisory_xact_lock(:lock_id)`.

### 5.2. Cross-Warehouse Assembly & Template Replenishment
- **Cross-Warehouse Picking:** When a single storage location lacks sufficient bulk stock, the BOM engine aggregates available general-stock (`GENERAL`) quantities across warehouses within the same ACID transaction.
- **Personal Asset Guard:** Components tagged as technician personal property (`PERSONAL`) are excluded from general production builds unless explicitly authorized.
- **Template-Bound Replenishment:** Operators can replenish existing group-batch finished goods (`batch-mode-group`), validated against `assembly_template_id` (with model/category fallback for legacy items) to preserve BOM lineage.

---

## 6. Frontend Performance, UX & Mobile Stability

1. **Incremental Registry Pagination (`PAGE_SIZE = 100`):** All 9 operational tables (Inventory, Orders, Repairs, Write-Offs, Purchases, Order Journal, Services, Assemblies, Audit Logs) load in deterministic 100-row slices with synchronized counters and collapsible filter bars with active-filter badges.
2. **Double-Click Idempotency Guard:** Mutating form submissions and action buttons enforce client-side in-flight locks preventing duplicate POST/PUT mutations under rapid taps or unstable mobile networks.
3. **Unified Confirmation & Prompt Engine:** Native browser `alert`/`confirm`/`prompt` dialogs are replaced by a single promise-based, concurrency-safe modal controller with proper listener cleanup and keyboard/ARIA accessibility.
4. **Mobile WebKit OOM Protection:** On viewports `<= 768px`, desktop data tables are excluded from active rendering in favor of single-column mobile cards, and inactive modal overlays are fully hidden (`display: none`) to release GPU compositor layers.

---

## 7. Environmental Independence & Deployment Architecture

1. **Zero Hardcoded Host Paths:** Dynamic directory resolution uses `pathlib.Path(__file__).resolve().parent`.
2. **Multi-Worker Ephemeral Secret Sync:** When no static `JWT_SECRET_KEY` is provided in development, `_load_or_create_ephemeral_jwt_secret()` coordinates workers via `fcntl.flock` (`0600` file permissions) to prevent token desynchronization across Uvicorn workers.
3. **Non-Root Containerization & Port Isolation:** Production containers run as `appuser` (`1000:1000`) with trusted proxy IP resolution (`--forwarded-allow-ips`) and isolated port allocation (`<APP_PORT>` / PostgreSQL `<DB_PORT>`).

---

## 8. Related Technical Specifications

- [System Landing & Project Overview](README.md)
- [Traceability & Hardware Lifecycle](TRACEABILITY_AND_LIFECYCLE.md)
- [Security, Governance & Resilience](SECURITY_AND_RELIABILITY.md)
