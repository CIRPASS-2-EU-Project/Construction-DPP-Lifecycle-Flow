# Digital Product Passport (DPP) — End-to-End Construction Lifecycle (S1–S9)

## Overview

This repository models the **complete end-to-end lifecycle of a Digital Product Passport (DPP)** in the construction sector—from initial product design and factory serialization to building installation, facility management, and second-life reuse.

Built on the **CIRPASS-2 D4.1 Reference Architecture**, the **UMB (Unified Modeling Builder)** framework extended with **Master Data Management (`MDM`)**, and **CEN/CENELEC JTC 24** standards, every workflow integrates both **Make-to-Stock (off-the-shelf)** and **Make-to-Order (custom-made)** pathways into unified, easy-to-follow sequences.

---

## Global Architecture Diagram
> **Diagram Title:** *End-to-End Construction DPP Lifecycle — Unified Sequence Diagram (S1–S9)*  
> See [`S0-global-lifecycle.md`](S0-global-lifecycle.md) for the consolidated macro-sequence connecting all 9 phases, 7 stakeholders, and 11 tools.

### How Identifiers & Data Flow Across the Lifecycle
```text
[S1] Product Model (GTIN) + Data Carrier URI (Eng1) + Metadata Keys (EU)
  │
  ▼  (D4.1 Semantic Inheritance)
[S2] Batch (/10/) & Serialized Item (/21/ sGTIN) + QR Code (Eng2)
  │
  ▼  (Peppol BIS Order / DESADV / Invoice)
[S3] Distribution, Warehouse Stocking (IMS) & Site Delivery
  │
  ├──► [S4] Project BIM/PIM (1..X Instances) & LOIN Requirements (Auth / FM)
  │       │
  │       ▼  (Bespoke GMN -> S1/S2 | Standard -> S5)
[S5] Project Procurement, Asset Records & Warranty Start Date (FM / ERP / Track)
  │
  ▼  (On-Site QR Scan & Spatial Coupling)
[S6] Physical Product (sGTIN) Coupled to Building Location (GLN) -> As-Built PIM
  │
  ▼  (Access Rights Transfer & Authority Docs)
[S7] Project Handover -> Consolidated Digital Building Logbook (DBL / FM)
  │
  ▼  (Operational Decades)
[S8] Facility Management: Maintenance, Spare Parts & Upgrades (Eng2 + FM)
  │
  ▼  (Pre-Demolition Audit, Sorting & Requalification)
[S9] Dismantling & 2nd Life -> New 2nd-Life DPPID Registered in EU (Back to S3/S4)
```

---

## Repository Index (Phases S1 → S9)

Each phase includes **three synchronized artifacts**:
1. **Mermaid Sequence Diagram** (Markdown file with a Mermaid block, rendered by GitHub; 7 stakeholders + 11 tools).
2. **Technical README** (concise workflow, standards, and Input → Output summary).
3. **Non-Technical Guide** (*"Understanding the DPP"* — plain-language walkthrough with real-world analogies).

| Phase | Name | Focus | Sequence Diagram | Technical README | Non-Technical Guide |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **S0** | **Global Overview** | Macro sequence S1 → S9 | [`S0-global-lifecycle.md`](S0-global-lifecycle.md) | *This root README* | [`S0-Understanding.md`](S0-Understanding.md) |
| **S1** | **Product Conception** | Semantic templates, GTIN strategy, MDM JSON-LD, SHACL & EU anchoring | [`S1-product-conception.md`](S1-product-conception/S1-product-conception.md) | [`S1-product-conception/README.md`](S1-product-conception/README.md) | [`Phase1-Understanding.md`](S1-product-conception/Phase1-Understanding.md) |
| **S2** | **Product Production** | Batch (`10`) & Item (`21` `sGTIN`) inheritance + QR labeling | [`S2-product-production.md`](S2-product-production/S2-product-production.md) | [`S2-product-production/README.md`](S2-product-production/README.md) | [`Phase2-Understanding.md`](S2-product-production/Phase2-Understanding.md) |
| **S3** | **Product Distribution** | Catalogs, Business Wallet auth, Peppol EDI, Distributor stock (`IMS`) & delivery | [`S3-product-distribution.md`](S3-product-distribution/S3-product-distribution.md) | [`S3-product-distribution/README.md`](S3-product-distribution/README.md) | [`Phase3-Understanding.md`](S3-product-distribution/Phase3-Understanding.md) |
| **S4** | **Project Conception** | BIM selection, `LOIN`, `GMN ↔ GTIN` alignment & `1..X` model instances | [`S4-project-conception.md`](S4-project-conception/S4-project-conception.md) | [`S4-project-conception/README.md`](S4-project-conception/README.md) | [`Phase4-Understanding.md`](S4-project-conception/Phase4-Understanding.md) |
| **S5** | **Project Procurement** | BIM extraction, Asset Records, `BIS Order/DESADV/Invoice` & site receipt | [`S5-project-procurement.md`](S5-project-procurement/S5-project-procurement.md) | [`S5-project-procurement/README.md`](S5-project-procurement/README.md) | [`Phase5-Understanding.md`](S5-project-procurement/Phase5-Understanding.md) |
| **S6** | **Construction & Installation** | On-site QR scan, **`sGTIN / GLN` spatial coupling** & As-Built PIM | [`S6-construction.md`](S6-construction/S6-construction.md) | [`S6-construction/README.md`](S6-construction/README.md) | [`Phase6-Understanding.md`](S6-construction/Phase6-Understanding.md) |
| **S7** | **Project Handover** | Position sync, permit/authority docs, rights transfer & **DBL** population | [`S7-project-handover.md`](S7-project-handover/S7-project-handover.md) | [`S7-project-handover/README.md`](S7-project-handover/README.md) | [`Phase7-Understanding.md`](S7-project-handover/Phase7-Understanding.md) |
| **S8** | **Facility Management** | QR inspection, manufacturer spare parts/upgrades & lifecycle maintenance logs | [`S8-facility-management.md`](S8-facility-management/S8-facility-management.md) | [`S8-facility-management/README.md`](S8-facility-management/README.md) | [`Phase8-Understanding.md`](S8-facility-management/Phase8-Understanding.md) |
| **S9** | **Dismantling & 2nd Life** | Pre-demolition audit, selective sorting, requalification & **New 2nd-Life DPP** | [`S9-dismantling-2ndlife.md`](S9-dismantling-2ndlife/S9-dismantling-2ndlife.md) | [`S9-dismantling-2ndlife/README.md`](S9-dismantling-2ndlife/README.md) | [`Phase9-Understanding.md`](S9-dismantling-2ndlife/Phase9-Understanding.md) |

---

## Ecosystem Actors & Tools (7 Stakeholders + 11 Tools)

Every sequence diagram declares the full ecosystem split into two groups (**`STAKE HOLDER`** left, **`TOOLS`** right) to guarantee visual consistency across all phases:

### Stakeholders (7)
* **`PM` — Product Manufacturers:** Designs products, anchors GTIN/Batch/sGTIN DPPs, fulfills orders, supplies spare parts, and supports 2nd-life placement.
* **`DS` — Distributor / Supplier:** Sources products, manages distributor catalogs & stock (`IMS`), and fulfills project orders.
* **`DPPS` — DPP Service:** Orchestrates DPP services and 2nd-life DPP issuance across registries and info systems.
* **`Des` — Designers:** Defines building needs (`GMN`, `LOIN`), selects products from catalogs/DPPs, and updates BIM models (`Auth`).
* **`Cont` — Contractors:** Procures project materials, verifies site deliveries, performs `sGTIN / GLN` installation coupling, and hands over the building.
* **`Own` — Owners:** Validates handover, holds operational access rights, manages the Digital Building Logbook (`FM`), and logs O&M events.
* **`2LS` — 2nd Life Stake Holders:** Conducts pre-demolition audits, selective dismantling, waste/PRO sorting, requalification, and remanufacturing.

### Tools (11)
* **`DD` — DATA DICTIONARY:** Provides standardized semantic templates (`ETIM`, `bSDD`, `CPR / DoPC`).
* **`EU` — EU DPP REGISTRY:** Central European metadata registry storing search keys and resolver URIs only.
* **`Eng1` — DPP INFO SYSTEM & RESOLVER (GTIN Level):** Validates (`SHACL`), anchors, and resolves model-level DPPs.
* **`Eng2` — DPP INFO SYSTEM & RESOLVER (Batch & sGTIN):** Anchors batch/item DPPs, handles D4.1 inheritance, installation, O&M, and 2nd-life history.
* **`MDM` — Master Data Management:** Syncs templates via API, compiles `JSON-LD` payloads, and provides variant/LCA reference configs.
* **`Auth` — Design Authoring Tool:** BIM/CAD authoring platform (PIM / `1..X` product instances and as-built specs).
* **`FM` — Facility Management Tool:** Stores `LOIN`, Asset Records, and the **Digital Building Logbook (DBL / Product Digital Twin)**.
* **`ERP` — ERP / Procurement System:** Automates **Peppol BIS** electronic exchanges (`Order`, `Order-Confirmation`, `DESADV`, `Invoice`).
* **`Track` — Installation Tracking System:** Construction platform capturing deliveries, QR scans, and `sGTIN / GLN` installation events.
* **`IMS` — Inventory Management System:** Manages distributor warehouse stock (`Make-to-Stock`).
* **`Cat` — Product Catalog System:** Exposes public datasheets, private internal records, distributor offerings, and spare-part catalogs.

---

## Standards & Compliance Matrix

| Standard / Framework | Scope in This Architecture | Primary Phases |
| :--- | :--- | :--- |
| **CIRPASS-2 D4.1** | Decentralized DPP Information Systems, Resolvers, AAS/RDF (`JSON-LD`) & inheritance | S1–S9 |
| **CEN/CLC EN 18219** | Unique identifiers (`GMN`, `GTIN`, `Batch`, `sGTIN`, `GLN`, `DPPID`) via GS1 Digital Link URI | S1–S9 |
| **CEN/CLC EN 18220** | Data carriers (QR Codes) for physical scanning on production, delivery, site & reuse | S1–S3, S6, S8–S9 |
| **CEN/CLC EN 18222** | APIs for DPP lifecycle management and searchability | S3–S9 |
| **CEN/CLC EN 18223** | System interoperability across BIM, PIM, DBL, catalogs, and DPP resolvers | S3–S4, S6, S8–S9 |
| **CEN/CLC EN 18216** | Data exchange protocols (**Peppol BIS** EDI: Catalogue, Order, DESADV, Invoice) | S3, S5–S6, S9 |
| **CEN/CLC EN 18221** | Long-term data storage, archiving, and persistence | S6–S9 |
| **CEN/CLC EN 18239** | Access rights management, Business Wallet security, and business confidentiality | S3–S9 |
| **CEN/CLC EN 18246** | Data authentication, reliability, and integrity | S3, S5–S9 |

---

## Visual Color Legend (Mermaid Diagrams)
All sequence diagrams use a high-contrast, light/dark-mode compatible color palette to distinguish functional stages:
* **Violet:** Triggers, project conception, semantic definitions & 2nd-life DPP issuance
* **Amber:** GTIN strategy, batch production, ordering/tendering & spare parts
* **Emerald Green:** Payload compilation (`MDM`), catalog/dispatch, as-built updates, DBL & dismantling
* **Blue:** Semantic retrieval, item serialization (`sGTIN`), market exploration & O&M inspection
* **Indigo:** Anchoring (`Eng1`/`Eng2`), EU Registry gates, site verification & operational validation
* **Slate Grey:** Catalog synchronization & project procurement execution

---

## Licence

© CIRPASS-2 Consortium, 2024-2027

Except where otherwise noted, the content of this repository is licensed under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) licence. See [`LICENSE`](LICENSE).

## Funding acknowledgement

Funded by the European Union under the GA No 101158775. Views and opinions expressed are however those of the author(s) only and do not necessarily reflect those of the European Union or the European Health and Digital Executive Agency (HADEA). Neither the European Union nor the granting authority can be held responsible for them.
