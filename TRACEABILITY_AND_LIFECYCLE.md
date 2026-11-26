# Hardware Traceability, Taxonomy & Lifecycle Specification (Deus Drones ERP)

---

## 1. Domain Scope & Inventory Classification

Managing hardware assembly and operational maintenance for autonomous drone platforms requires strict separation between discrete serialized assets and consumable batch commodities. **Deus Drones ERP** organizes inventory across **15+ standardized and customizable hardware domains** (`app/routers/customization.py`), mapping each to a deterministic prefix and an accounting paradigm:

| Category Domain | SKU Prefix | Accounting Type | Primary Inventory Classification |
|---|:---:|:---:|---|
| **Antennas & RF** | `ANT` | `BULK` | Telemetry & Video Transceiver Antennas |
| **Cabling & Wire** | `CAB` | `BULK` | Power harnesses, silicon wiring, signal leads |
| **Optical Fiber** | `FIB` | `BULK` | High-bandwidth tethering and optical spools |
| **3D Printing Equipment** | `3DP` | `PIECE` | Additive manufacturing stations, custom enclosures |
| **Multirotor Platforms** | `FPV` | `PIECE` / `BULK` | High-speed multirotor platforms (configurable batch output) |
| **Multirotor Components** | `FPC` | `BULK` | Motors, ESC speed controllers, flight controllers, VTX modules |
| **Heavy Multirotors** | `BIG` | `PIECE` | Heavy payload multirotors and logistics platforms |
| **Survey & Inspection Platforms** | `REC` | `PIECE` | Long-endurance fixed-wing or aerial inspection platforms |
| **Ground Systems** | `NRK` | `PIECE` | Autonomous ground vehicles (AGV/UGV) and mobile relay units |
| **Avionics & Optics** | `ELE` | `BULK` | Thermal sensors, FPV cameras, GPS compass modules |
| **Workshop Tooling** | `TLS` | `BULK` | Precision soldering stations, calibration benches, torque drivers |
| **Raw Materials** | `MAT` | `BULK` | Carbon sheets, heat shrink, thread-lockers, structural solder |
| **Station Equipment** | `EQP` | `PIECE` | Lab oscilloscopes, benchtop power units, radio spectrum analyzers |
| **General Ancillary** | `OTH` | `BULK` | Packaging, protective transport cases, mounting hardware |

---

## 2. Dual-Mode Accounting & Group-Batch Assembly

```mermaid
graph LR
    subgraph AccountingModes ["Inventory Accounting Modes"]
        Piece["PIECE (Piece-wise Accounting)"]
        Bulk["BULK (Batch Group Accounting)"]
    end

    subgraph PieceBehavior ["PIECE Lifecycle Constraints"]
        P1["Quantity strictly locked to 1.00"]
        P2["Unique Serial Number & Dedicated QR Token"]
        P3["Direct 1-to-1 Operational Assignment"]
        P4["Individual Maintenance History & Lifecycle FSM"]
    end

    subgraph BulkBehavior ["BULK & Group-Batch Constraints"]
        B1["Fractional or Integer Batch Quantities"]
        B2["Shared Category SKU & Batch QR Code"]
        B3["Default Group-Batch Assembly Output (v2.2)"]
        B4["Template-Bound Replenishment (assembly_template_id)"]
    end

    Piece --> P1
    Piece --> P2
    Piece --> P3
    Piece --> P4

    Bulk --> B1
    Bulk --> B2
    Bulk --> B3
    Bulk --> B4
```

### Deterministic Identifier Generation
Inventory numbers are generated dynamically on insertion using an atomic category-scoped sequence:
$$\text{InventoryNumber} = \text{Prefix} - \text{PadZeroes}(\text{SequenceNumber}, 4)$$

---

## 3. Readiness Classification Finite State Machine (FSM)

Hardware deployed in active workshop operations is evaluated across two orthogonal parameters: **Operational Status** and **Readiness Class (`G0`–`G3`)**.

### 3.1. Readiness Classes (`readiness_class`)
- **`G0` (Operational):** Platform or sub-assembly passes 100% of functional bench diagnostics, telemetry checks, and RF power output validation. Ready for immediate deployment.
- **`G1` (Minor Servicing):** Hardware functional but requires minor scheduled inspection, propeller balancing, firmware configuration updates, or cosmetic adjustments.
- **`G2` (Workshop Repair):** Hardware unserviceable due to component failure, wear damage, or electronic fault. Requires workbench diagnostics and component replacement.
- **`G3` (Retired / Donor):** Hardware damaged beyond economically viable repair. Retained strictly as a donor source for salvageable sub-components.

### 3.2. FSM State Transition Workflow

```mermaid
stateDiagram-v2
    [*] --> NEW: Inbound Procurement
    NEW --> G0_OPERATIONAL: Functional Bench Acceptance Test

    state "G0: Fully Operational" as G0_OPERATIONAL
    state "G1: Routine Servicing" as G1_SERVICING
    state "G2: Workshop Maintenance" as G2_REPAIR
    state "G3: Donor Storage" as G3_DONOR
    state "Written Off / Disposed" as SCRAPPED

    G0_OPERATIONAL --> ISSUED: Check-out (Assignment Transfer)
    ISSUED --> G0_OPERATIONAL: Return (Nominal Inspection)
    ISSUED --> G1_SERVICING: Return (Minor Anomalies)
    ISSUED --> G2_REPAIR: Return (Malfunction / Electronic Failure)

    G1_SERVICING --> G0_OPERATIONAL: Routine Servicing Complete

    G2_REPAIR --> G0_OPERATIONAL: Repair Complete & Bench Verified
    G2_REPAIR --> G3_DONOR: Major Damage Exceeds Repair Threshold

    G3_DONOR --> SCRAPPED: Component Stripping Complete
    SCRAPPED --> [*]
```

### 3.3. State Mutation & Assembly Rules
1. **Append-Only Historical Records:** Status transitions create append-only journal entries (`IssueReturn`, `Repair`, `WriteOff`, `AssemblyLog`) without overwriting history.
2. **Readiness Constraints on Assembly:** A platform cannot be built using components in `G2`, `G3`, or `IN_REPAIR` status.
3. **Personal Ownership Isolation:** Components tagged `PERSONAL` cannot be consumed in general production runs unless explicitly flagged by an authorized technician.
4. **Cross-Warehouse Allocation:** Bulk components can be drawn sequentially across multiple storage locations within a single atomic assembly transaction.

---

## 4. End-to-End Component Genealogy (Digital Platform Passport)

Every assembled platform retains a permanent relational genealogy linking the finished asset (or replenished group batch via `assembly_template_id`) to its exact consumed sub-components:

```mermaid
graph TD
    subgraph Platform ["Assembled Platform: DRN-2026-081"]
        AF["DRN-2026-081 (Class: G0, Status: OPERATIONAL)"]
    end

    subgraph Genealogy ["Captured Sub-Assembly Genealogy"]
        FC["Flight Controller: FPC-0142"]
        ESC["4-in-1 ESC Stack: FPC-0089"]
        VTX["Video Transmitter: FPC-0215"]
        RX["Radio Receiver: FPC-0199"]
        CAM["Optical Payload: ELE-0044"]
        MTR["Brushless Motors x4: FPC-0310"]
    end

    AF --> FC
    AF --> ESC
    AF --> VTX
    AF --> RX
    AF --> CAM
    AF --> MTR
```

### Traceability Applications:
- **Forward Impact Analysis (Recall Blast Radius):**
  $$\text{AffectedUnits} = \Pi_{\text{created\_item\_id}}\left(\sigma_{\text{consumed\_item\_id} = \text{target\_id}}(\text{AssemblyConsumedItem})\right)$$
- **Backward Forensic Analysis:** Technicians inspect the assembly log modal to extract exact consumed component batches, unit costs (role-gated), assembly timestamps, and responsible operators.

---

## 5. Production Request, Lifecycle Guards & Order Services (CRM FSM)

```mermaid
stateDiagram-v2
    [*] --> NEW: Production / Operational Order Created
    NEW --> IN_PROGRESS: Parts Allocated & Bench Assembly Initiated
    IN_PROGRESS --> READY: Platform QA Tested & Assigned Readiness Class G0
    READY --> ISSUED: Transferred to Operating Unit (Issue/Return Linked)
    ISSUED --> [*]
```

### Lifecycle Integrity & Services Governance:
1. **Transition Guards:** The backend blocks `worker` accounts from reverting `IN_PROGRESS` orders back to `NEW` (preventing inventory allocation desynchronization) and blocks direct closure of unassigned orders without passing through `IN_PROGRESS`.
2. **Order Services Ledger (`order_services`):** Orders can attach arbitrary engineering/calibration services with assigned performers, costs (masked for `worker`), and independent payout flags (`is_paid`) tracked in the Services Journal.

---

## 6. Related Technical Specifications

- [System Landing & Project Overview](README.md)
- [System Architecture Specification](ARCHITECTURE.md)
- [Security, Governance & Resilience](SECURITY_AND_RELIABILITY.md)
