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

    Note over DD,Cat: COMPLIANCE CONTEXT<br/>Architecture: CIRPASS-2 D4.1 | APIs: EN 18222 | Interop: EN 18223 | Exchange: EN 18216<br/>IDs & Carriers: EN 18219, EN 18220 | Security, Persistence & Integrity: prEN 18239, prEN 18221, prEN 18246

    Note over PM,Cat: PRE-CONDITIONS (S9)<br/>DBL_Asset_Model (FM) & PIM (Auth): Operational, maintenance & upgrade history recorded (S8)<br/>sGTIN_DPP (Eng2): Full lifecycle traceability & restricted substance records persisted (prEN 18221)

    rect rgba(5, 150, 105, 0.15)
        Note right of 2LS: PART 1: DISMANTLING - PRE-DEMOLITION AUDIT, SAFETY & SORTING
        Note over 2LS,Own: FUNCTION: Pre-Demolition Audit, Safety Check & Selective / Careful Dismantling
        2LS->>+Auth: FETCH Asset List from PIM with DPP Links (Pre-Demolition Audit)
        Auth-->>-2LS: Asset List & Linked DPP URIs Returned

        2LS->>+FM: FETCH Asset List & Records to Assess Demolition Safety Measures (EN 18222 / EN 18223)
        FM-->>-2LS: Safety & Material Records Returned

        2LS->>+Eng2: FETCH Product DPPs (Check Restricted Substances & Integrity - prEN 18246 / EN 18219)
        Eng2->>+Eng1: Resolve Inherited Substance & Model Baseline (D4.1)
        Eng1-->>-Eng2: Substance & Model Data Returned
        Eng2-->>-2LS: Item DPPs Returned

        Note over 2LS,Cont: Sorting & Sharing Strategy (with Waste Managers, PRO & Reuse Operators):<br/>1) Contaminated -> Dedicated Treatment | 2) Clean Non-Reusable -> Recycling Channel | 3) Reusable -> Careful Dismantling
    end

    rect rgba(37, 99, 235, 0.14)
        Note right of 2LS: PART 2: 2ND LIFE - COLLECT HISTORY, REMANUFACTURE & REQUALIFY
        Note over 2LS: FUNCTION: Receive Product & DPP, Scan QR (EN 18220) & Perform Requalification
        2LS->>+FM: FETCH Product Maintenance, Operation, Condition & Asset DPP Info (EN 18222 / prEN 18239)
        FM-->>-2LS: Operational & Maintenance Logbook History Returned

        2LS->>+Eng2: FETCH Full Item Lifecycle Traceability (sGTIN - prEN 18246)
        Eng2-->>-2LS: Lifecycle & Condition History Returned

        Note over 2LS: FUNCTION: Perform Remanufacturing / Requalification & Compile New Technical Data
        2LS->>+DPPS: PROVIDE Information Relevant to New DPP Issuance (EN 18216)
        DPPS->>+PM: Coordinate Reused Product Placement (Owner / PRO / Reuse Actor / Manufacturer)
        PM-->>-DPPS: Market Placement & New Identifiers Approved (EN 18219)
        DPPS-->>-2LS: New DPP Issuance Initiated
    end

    rect rgba(147, 51, 234, 0.14)
        Note right of PM: PART 3: NEW 2ND LIFE DPP ISSUANCE & EU REGISTRATION
        Note over PM,2LS: FUNCTION: Issue New DPP (Model / Batch / Item) & Register DPPID / Product ID
        PM->>+DPPS: Trigger New 2nd Life DPP Issuance (Updated Technical, Performance & Traceability Data)

        DPPS->>+Eng1: Issue a New DPP - Model Level (prEN 18221 / prEN 18239)
        Eng1-->>-DPPS: New Model DPP Anchored

        DPPS->>+Eng2: Issue a New DPP - Batch / Item Level (Linked to Prior Lifecycle & New QR - EN 18220)
        Eng2-->>-DPPS: New Batch / Item DPP Anchored

        DPPS->>+EU: Register DPPID / PRODUCT ID (Metadata Keys & URI - EN 18222)
        EU-->>-DPPS: New DPPID Registration Acknowledged

        DPPS-->>-PM: New 2nd Life DPP Published & Ready for Re-Market
    end

    Note over PM,Cat: POST-CONDITIONS (S9)<br/>Selective_Dismantling: Contaminated items treated, clean items recycled (PRO/Waste Manager verified), reusable items preserved<br/>Requalification (2LS): Remanufacturing completed with updated technical, performance & traceability data<br/>New_2ndLife_DPP (Eng1 / Eng2): New DPP (model / batch / item) anchored with new EN 18219 ID & EN 18220 QR Code<br/>EU_Metadata_Registry (EU): New DPPID / Product ID registered, closing the circular loop (ready for S3 / S4)

```
