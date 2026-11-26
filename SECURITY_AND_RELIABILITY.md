# Security, Governance & Reliability Architecture (Deus Drones ERP)

---

## 1. Threat Modeling (STRIDE Methodology)

Workshop inventory, financial margins, and AI-assisted analytics platforms are exposed to unauthorized reconnaissance, privilege escalation, PII leakage, and IP/IP-header spoofing. The system implements mitigations structured according to the **STRIDE** model:

| Threat Category | Potential Attack Vector | Architectural Mitigation |
|---|---|---|
| **Spoofing** | Forged technician identity or `X-Forwarded-For` IP spoofing behind reverse proxy | Adaptive password hashing, signed JWTs, `--forwarded-allow-ips` restriction, and CIDR `TRUSTED_PROXY_IPS` validation. |
| **Tampering** | Unauthorized status rollback (`IN_PROGRESS -> NEW`) or price zeroing via client PUT | Server-side lifecycle transition guards, RBAC dependency injection, and backend preservation of masked price fields. |
| **Repudiation** | Operator denies issuing, modifying, or writing off equipment | Append-only (application-level) `AuditLog` (`admin`-only inspection) capturing actor ID, timestamp, trusted client IP, and JSON state diffs. |
| **Information Disclosure** | Scraping inventory via QR URLs, worker viewing margins/receipts, or LLM PII leakage | 128-bit opaque QR tokens, serializer-level financial masking, owner-scoped receipt downloads, and multi-turn AI PII obfuscation. |
| **Denial of Service** | Concurrent request flood or double-click duplicate mutations | Connection pooling, row-level lock timeouts, 100-item pagination, and client-side double-click idempotency guards. |
| **Elevation of Privilege** | Low-privilege `worker` invoking BOM mutations or financial AI tools | Endpoint-level `require_role` checks and `current_user` RBAC propagation into AI tool executors. |

---

## 2. Zero-Trust Financial Data Isolation

To protect commercial margins, supplier pricing, and procurement records from unauthorized internal disclosure:
1. **Serializer-Level Masking:** `serialize_order`, inventory endpoints, low-stock alerts, and assembly consumption logs set `customer_price`, `selling_price`, `unit_cost`, and service `cost` to `None` for `worker` accounts and scrub financial amounts from audit strings.
2. **Update Preservation Safeguard:** When a `worker` updates technical comments or status on an order (`PUT /api/v1/orders/{id}`), the backend preserves original persisted prices and service costs from the database rather than overwriting them with masked client form values.
3. **Scoped Receipt & Service Access:** Purchase receipts (`receipt_PUR_*`) are blocked for `worker`; order receipts and service details (`/journals/services/{id}`) are accessible only to the explicitly assigned technician or leadership roles.

---

## 3. AI Security & Multi-Turn PII Governance

1. **Multi-Turn PII Obfuscation (`app/ai/obfuscation.py`):**
   - Both the current prompt and rolling conversation history (`chat_history[-6:]`) are obfuscated using a stable `existing_token_map` before external LLM calls.
   - Real personnel names, customer entities, and contact strings never leave the trusted boundary.
2. **Domain-Separated Chat Encryption (`app/ai/encryption.py`):**
   - Chat history is encrypted via Fernet using `CHAT_ENCRYPTION_KEY` (isolated from `JWT_SECRET_KEY` via SHA-256 domain separation `v2 -> v1 -> legacy`).
3. **RBAC-Scoped AI Tooling (`app/ai/tools.py`):**
   - Analytical tools (`execute_orders_analytics`, `execute_operations_analytics`) enforce `current_user` role boundaries, blocking procurement queries and masking financial columns for `worker` callers.

---

## 4. Network, Worker & QR Token Hardening

### 4.1. Cryptographic QR Tokenization
Every physical asset receives a 128-bit URL-safe random token (`secrets.token_urlsafe(16)`), eliminating sequential asset enumeration.

```mermaid
sequenceDiagram
    autonumber
    actor Tech as Workshop Operator
    participant Cam as Mobile Camera / Scanner
    participant Router as SPA Hash Router
    participant API as Protected Endpoint
    participant DB as PostgreSQL

    Tech->>Cam: Scans physical label QR
    Cam->>Router: Decodes URL (/#/item/OPAQUE_TOKEN)

    alt User Not Authenticated
        Router->>Router: Store target in sessionStorage
        Router->>Tech: Redirect to login
        Tech->>Router: Enters credentials & authenticates
    end

    Router->>API: Resolve token (Bearer JWT)
    API->>DB: Query item record by token
    DB-->>API: Returns Role-Filtered Asset DTO
    API-->>Router: Item Data & Assembly Genealogy
    Router-->>Tech: Renders Detailed Asset Card
```

### 4.2. Reverse Proxy IP & Multi-Worker Secret Synchronization
- **Anti-Spoofing IP Resolution:** Uvicorn restricts `--forwarded-allow-ips` to loopback (`127.0.0.1,::1`), and `_get_client_ip` validates proxy hops against `TRUSTED_PROXY_IPS` CIDR ranges so rate limiters cannot be bypassed via forged `X-Forwarded-For` headers.
- **Ephemeral Secret Coordination:** When `JWT_SECRET_KEY` is dynamically generated in dev environments, `fcntl.flock` synchronizes `.jwt_secret_ephemeral` (`0600`) across parallel Uvicorn workers.

---

## 5. Role-Based Access Control (RBAC) Matrix

| Operational Capability | `worker` | `leader` | `admin` |
|---|:---:|:---:|:---:|
| User Authentication & Session Verification | Yes | Yes | Yes |
| Read Inventory Registry (Prices Masked for Worker) | Yes | Yes | Yes |
| Resolve Item by QR Token | Yes | Yes | Yes |
| Check-out / Check-in Asset Assignment | Yes | Yes | Yes |
| Create & Transition Assigned Production Orders | Yes | Yes | Yes |
| Submit & Close Assigned Workshop Repair Tickets | Yes | Yes | Yes |
| Query AI Assistant (Role-Scoped Tools) | Yes | Yes | Yes |
| Govern Order Costs, Pricing, Services & Margins | No | Yes | Yes |
| Inspect Financial Analytics & Purchase Receipts | No | Yes | Yes |
| Execute BOM Platform Assembly & Cross-Warehouse Picks | No | Yes | Yes |
| Create / Edit Inventory SKUs, Templates & Categories | No | Yes | Yes |
| Asset Scrapping & Inbound Procurement | No | Yes | Yes |
| Inspect Append-Only Audit Trail Logs | No | No | Yes |
| User Account Administration & Role Management | No | No | Yes |
| Trigger Database Backups & Client Downloads | No | No | Yes |

---

## 6. CI/CD, Backup Resilience & Automated Verification

```mermaid
graph TD
    subgraph CI ["CI/CD Pipeline (GitHub Actions)"]
        Build["Build Non-Root Image (UID/GID 1000:1000)"]
        Push["Push to GHCR"]
    end

    subgraph Deploy ["Production Deployment Protocol"]
        Backup["Pre-Deploy Hot pg_dump Backup (5-Snapshot Rotation)"]
        Prune["Prune Stale Images & Pull Latest"]
        Up["Compose Up + Normalize Volume Permissions"]
        Health["Adaptive /health Poll (2s interval, >=30s timeout)"]
        Diag["On Failure: Dump docker ps & tail 100 logs"]
    end

    Build --> Push --> Backup --> Prune --> Up --> Health
    Health -->|Timeout| Diag
```

- **Recovery Targets:** RPO $< 24$ hours via automated nightly and pre-deploy logical backups; RTO $< 15$ minutes via automated restore pipelines; client-authorized backup downloads via `/api/v1/system`.
- **Automated Verification:** 199+ `pytest` tests verifying RBAC financial isolation, AI multi-turn PII obfuscation, BOM locking, lifecycle guards, and syntax compilation (`py_compile`, `node --check`).

---

## 7. Related Technical Specifications

- [System Landing & Project Overview](README.md)
- [System Architecture Specification](ARCHITECTURE.md)
- [Traceability & Hardware Lifecycle](TRACEABILITY_AND_LIFECYCLE.md)
