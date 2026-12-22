```mermaid
sequenceDiagram
    autonumber

    box "STAKE HOLDER" #dbeaff
        actor PM as Product Manufacturers
        actor DS as Distributor / Supplier
        actor DPPS as DPP Service
        actor Des as Designers
        actor Cont as Contractors
        actor Own as Owners
        actor 2LS as 2nd Life Stake Holders
    end

    box "TOOLS" #dbeaff
        participant DD as DATA DICTIONARY
        participant EU as EU DPP REGISTRY
        participant Eng1 as "DPP INFO SYSTEM & RESOLVER (GTIN Level)"
        participant Eng2 as "DPP INFO SYSTEM & RESOLVER (Batch & sGTIN)"
        participant MDM as Master Data Management
        participant Auth as Design Authoring Tool
        participant FM as Facility Management Tool
        participant ERP as ERP / Procurement System
        participant Track as Installation Tracking System
        participant IMS as Inventory Management System
        participant Cat as Product Catalog System
    end

    Note over DD,Cat: GLOBAL COMPLIANCE CONTEXT (CIRPASS-2 D4.1)<br/>IDs & Carriers: EN 18219, EN 18220 | APIs, Interop & EDI: EN 18222, EN 18223, EN 18216<br/>Security, Persistence & Integrity: prEN 18239, prEN 18221, prEN 18246

    Note over PM,Cat: INITIAL PRE-CONDITIONS<br/>Data Dictionary: Product semantic templates (ETIM, bSDD, CPR / DoPC) available in DD<br/>Lifecycle State: Ready to initiate Product Flow & Project Flow

    rect rgba(147, 51, 234, 0.14)
        Note right of PM: S1: PRODUCT CONCEPTION (Model / GTIN Level)
        PM->>+DD: [S1] Fetch / Sync Semantic Definition (Manual or MDM API)
        DD-->>-PM: Schema & Rules Returned
        PM->>+MDM: Compile Product JSON-LD (GTIN, GMN, ETIM/bSDD, GLN)
        MDM-->>-PM: Governed JSON-LD Ready
        PM->>+Cat: Publish Public Catalog (Standard) or Private PIM (Custom)
        Cat-->>-PM: Catalog Record Stored
        PM->>+Eng1: Anchor GTIN DPP Backbone (SHACL Validation)
        Eng1-->>-PM: Data Carrier URI (GS1 Digital Link) Returned
        Eng1->>+EU: Register GTIN Metadata (Keys & URI Only)
        EU-->>-Eng1: GTIN Metadata Acknowledged
    end

    rect rgba(217, 119, 6, 0.15)
        Note right of PM: S2: PRODUCT PRODUCTION (Batch & sGTIN Serialization)
        opt If Standard Batch Production
            PM->>+Eng2: [S2] Send Batch JSON-LD (/01/GTIN/10/Batch - D4.1 Inheritance)
            Eng2-->>-PM: Batch DPP Anchored
        end
        PM->>+Eng2: Create sGTIN DPP (/01/GTIN/21/Serial) & Apply QR Code (EN 18220)
        Eng2-->>-PM: sGTIN Confirmation Ref Returned
        opt Pending EU Granularity Regulation
            Eng2->>+EU: Register Batch / sGTIN Metadata Keys & URI
            EU-->>-Eng2: Metadata Acknowledged
        end
    end

    rect rgba(5, 150, 105, 0.15)
        Note right of DS: S3: PRODUCT DISTRIBUTION & DELIVERY
        DS->>+Cat: [S3] Browse Public Catalog & Sync Offering
        Cat-->>-DS: Public Product Info Returned
        DS->>+ERP: Send BIS Order (Peppol EDI) to Manufacturer
        ERP->>+PM: Forward BIS Order
        PM-->>-ERP: BIS Order-Confirmation & DESADV
        ERP-->>-DS: EDI Documents Confirmed
        opt If Make-to-Stock (Distributor Warehousing)
            PM->>+DS: Ship QR-Labeled Goods to Distributor
            DS->>+Eng2: Scan QR & Update sGTIN Status ("Delivered to Store")
            Eng2-->>-DS: GTIN Conformity Validated
            DS->>+IMS: Log Verified sGTIN Items in Distributor Stock
            IMS-->>-DS: Distributor Stock Updated
            DS-->>-PM: Store Receipt Confirmed
        end
    end

    rect rgba(37, 99, 235, 0.14)
        Note right of Des: S4: PROJECT CONCEPTION (BIM & LOIN Specification)
        Des->>+DD: [S4] Fetch Semantic Templates for Project Classes
        DD-->>-Des: Dictionary Templates Returned
        Des->>+Eng1: Fetch Matching GTIN DPP List (with Cat / MDM)
        Eng1-->>-Des: Matching DPP Options Returned
        Des->>+FM: Create Project Level Information Requirements (LOIN)
        FM-->>-Des: LOIN Stored
        Des->>+PM: Align Performance / GMN Spec (Triggers S1/S2 if Bespoke)
        PM-->>-Des: Spec / GTIN Alignment Confirmed
        Des->>+Auth: Update 1 or X BIM Instances with Specs & DPP Links
        Auth-->>-Des: Design / PIM Model Updated
    end

    rect rgba(71, 85, 105, 0.14)
        Note right of Cont: S5: PROJECT PROCUREMENT (Tendering, Ordering & Site Receipt)
        Cont->>+Auth: [S5] Fetch BIM Model Elements (1 or X Instances)
        Auth-->>-Cont: Element List Returned
        Cont->>+FM: Create & Link Asset Records to GTIN DPPs (Eng1)
        FM-->>-Cont: Asset Records Linked
        Cont->>+ERP: Send Project BIS Order (to DS or Direct PM)
        ERP->>+DS: Route Order & Receive DESADV (Warranty Start) + BIS Invoice
        DS-->>-ERP: DESADV & BIS Invoice Issued
        ERP-->>-Cont: Order & Delivery Docs Confirmed
        Cont->>+Track: Log Site Receipt, Verify sGTIN (Eng2) & Update Asset Model (FM)
        Track-->>-Cont: Site Delivery Verified (Warranty Active)
    end

    rect rgba(79, 70, 229, 0.15)
        Note right of Cont: S6: CONSTRUCTION & INSTALLATION (Spatial Coupling sGTIN / GLN)
        Cont->>+Track: [S6] Scan Installed Product QR (sGTIN) & Location ID (GLN)
        Track->>+Eng2: Record Installation Event & Spatial Coupling (sGTIN + GLN)
        Eng2-->>-Track: Item DPP Updated with Install Event
        Track->>+FM: Connect Asset Model (DBL Digital Twin) to Item DPP
        FM-->>-Track: Digital Twin Updated
        Track-->>-Cont: Installation & Coupling Recorded
        Cont->>+Auth: Update As-Built PIM with Item DPP Links & Install Data
        Auth-->>-Cont: As-Built PIM Consolidated for Handover
    end

    rect rgba(5, 150, 105, 0.15)
        Note right of Cont: S7: PROJECT HANDOVER (DBL & Access Rights Transfer)
        Cont->>+Eng2: [S7] Sync & Persist Final Building Positions per sGTIN
        Eng2-->>-Cont: Final Positions Persisted
        Cont->>+Own: Handover Consolidated Asset Model, Permit & Authority Docs
        Own->>+Eng2: Verify DPP Integrity & Transfer Owner Access Rights
        Eng2-->>-Own: Owner Access Rights Active
        Own-->>-Cont: Information Delivery Validated & Handover Accepted
        Own->>+FM: Populate Digital Building Logbook (DBL) with Verified Product Data
        FM-->>-Own: DBL Archived for Operation & Maintenance
    end

    rect rgba(217, 119, 6, 0.15)
        Note right of Own: S8: FACILITY MANAGEMENT (Operation & Maintenance)
        Own->>+Eng2: [S8] Scan Product QR & Fetch Item DPP + Maintenance Guidelines
        Eng2-->>-Own: Authenticated Lifecycle DPP Returned
        Own->>+Cat: Check Manufacturer Offering (Spare Parts & Upgrades)
        Cat-->>-Own: Compatible Parts & Manuals Returned
        Own->>+Eng2: Record Maintenance, Repair or Upgrade Event in sGTIN DPP
        Eng2-->>-Own: Lifecycle Event Persisted
        Own->>+FM: Sync Maintenance & Lifecycle Changes in DBL (Digital Twin)
        FM-->>-Own: DBL Operational State Archived
    end

    rect rgba(147, 51, 234, 0.14)
        Note right of 2LS: S9: DISMANTLING & 2ND LIFE (Circular Loop)
        2LS->>+FM: [S9] Fetch Asset List, Safety Data & Condition History (with Auth / Eng2)
        FM-->>-2LS: Pre-Demolition Audit & Lifecycle History Returned
        Note over 2LS,Cont: Selective Dismantling: Contaminated -> Treatment | Clean -> Recycling | Reusable -> Careful Dismantling
        2LS->>+DPPS: Provide Requalification Data for New 2nd Life DPP Issuance
        DPPS->>+PM: Coordinate Market Placement (Owner / PRO / Reuse Actor / Manufacturer)
        PM-->>-DPPS: New Product Placement Approved (New EN 18219 ID)
        DPPS->>+Eng1: Issue New 2nd Life Model DPP
        Eng1-->>-DPPS: New Model DPP Anchored
        DPPS->>+Eng2: Issue New Batch / sGTIN DPP (Linked to Prior Lifecycle + New QR)
        Eng2-->>-DPPS: New Item DPP Anchored
        DPPS->>+EU: Register New 2nd Life DPPID / Product ID
        EU-->>-DPPS: New DPPID Acknowledged
        DPPS-->>-2LS: New 2nd Life DPP Published (Circular Loop Complete)
    end

    Note over PM,Cat: GLOBAL POST-CONDITIONS (End-to-End Lifecycle S1 -> S9)<br/>Traceability Chain: DD -> MDM -> Eng1 (GTIN) -> Eng2 (Batch/sGTIN) -> ERP/IMS -> Auth (PIM) -> Track (sGTIN/GLN) -> FM (DBL) -> 2LS<br/>Circularity: Requalified 2nd Life products re-enter the market (S3/S4) with a new EN 18219 ID, EN 18220 QR Code & EU registration

```
