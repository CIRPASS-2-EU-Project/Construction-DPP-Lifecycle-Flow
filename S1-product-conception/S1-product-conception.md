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

    Note over DD,Cat: COMPLIANCE CONTEXT<br/>Architecture: CIRPASS-2 D4.1 Reference Architecture<br/>Data: AAS/RDF Convergence (JSON-LD)<br/>Identifiers & Carriers: CEN/CLC EN 18219 & EN 18220 -> GS1 Digital Link URI

    Note over PM,Cat: PRE-CONDITIONS (S1)<br/>Product Dictionary: Definition exists in DD<br/>Product Flow: Ready to match Project Flow requirements

    rect rgba(147, 51, 234, 0.14)
        Note right of PM: PHASE 0: PROJECT FLOW vs PRODUCT FLOW (Trigger)
        alt Make-to-Stock (Standard Product)
            Note over PM: FUNCTION: Initiate Product Flow (Market R&D)
        else Make-to-Order (Project-Specific)
            Des->>+PM: Project Flow: Send Generic Requirements
            Note right of Des: Designer targets a Generic Model Level (GMN)<br/>for spaces/structures needs
            PM-->>-Des: Accept & initiate specific GTIN design (Product Flow)
        end
    end

    rect rgba(37, 99, 235, 0.14)
        Note right of PM: PHASE 1: SEMANTIC RETRIEVAL
        alt Option A: Low Maturity
            PM->>+DD: FETCH DEFINITION (Manual Search)
            DD-->>-PM: Definition Returned
        else Option B: High Maturity (MDM Integrated)
            MDM->>+DD: SYNC DEFINITION (API)
            DD-->>-MDM: Schema & Rules Synced
        end
    end

    rect rgba(217, 119, 6, 0.15)
        Note right of PM: PHASE 2: GTIN & VERSIONING STRATEGY
        alt 1. NEW STANDARD PRODUCT
            Note over PM: FUNCTION: Generate NEW GTIN -> CREATE New DPP
        else 2. MAJOR UPDATE (Standard - GS1 Rules Triggered)
            Note over PM: FUNCTION: Generate NEW GTIN -> CREATE New DPP (New Entity)
        else 3. MINOR UPDATE (Standard - No GS1 Trigger)
            Note over PM: FUNCTION: Keep SAME GTIN -> UPDATE Existing DPP
        else 4. CUSTOM-MADE PRODUCT
            Note over PM: FUNCTION: Generate NEW GTIN (Matches Designer's GMN)<br/>CREATE New DPP (Linked to Project ID)
        end
    end

    rect rgba(71, 85, 105, 0.14)
        Note right of PM: CATALOG SYNCHRONIZATION
        opt If Standard Product
            PM->>+Cat: Publish to Public Product Catalog
            Cat-->>-PM: Public Datasheet Stored
        end
        opt If Custom-Made Product
            PM->>+Cat: Store in Private PIM/ERP (Bypass Public)
            Cat-->>-PM: Private Record Created
        end
    end

    rect rgba(5, 150, 105, 0.15)
        Note right of PM: PHASE 3: PAYLOAD COMPILATION (MDM)
        PM->>+MDM: Request DPP Payload Compilation
        Note right of MDM: MDM consolidates JSON-LD (RDF):<br/>- Project Generic Model (GMN) mapping<br/>- Specific Product Data (GTIN)<br/>- Tech/Sustain (ETIM/bSDD)<br/>- Supplier Evidence (GLN)
        MDM-->>-PM: JSON-LD Instance Ready
    end

    Note over PM,Eng2: INHERITANCE STRATEGY (D4.1)<br/>Current phase establishes the GTIN baseline.<br/>Will inherit to Batch/sGTIN levels later in Production (S2).

    rect rgba(79, 70, 229, 0.15)
        Note right of PM: PHASE 4: CIRPASS-2 EXECUTION & ANCHORING
        PM->>+Eng1: SEND GOVERNED DATA (JSON-LD)

        Note right of Eng1: [dpp-validator]: Check against SHACL
        opt If CREATE Strategy
            Note right of Eng1: Anchor NEW Validated Backbone
        end
        opt If UPDATE Strategy
            Note right of Eng1: Anchor UPDATED Validated Backbone
        end

        Eng1-->>-PM: Return DATA CARRIER URI (Resolver Doorway)

        Note right of Eng1: [dpp-data-extractor]: Extract Search Keys
        Eng1->>+EU: REGISTER METADATA (GTIN Keys & URI)
        Note right of EU: EU DPP Registry (Metadata only)
        EU-->>-Eng1: Registration Acknowledged
    end

    Note over PM,Cat: POST-CONDITIONS (S1)<br/>GTIN_DPP_Backbone: Validated JSON-LD anchored in Eng1 (GTIN level)<br/>DataCarrier_URI: GS1 Digital Link URI returned to PM<br/>EU_Metadata_Registry: GTIN Keys & URI registered (Metadata only)<br/>Project Flow Alignment: Specific GTIN ready to answer GMN requirement (if Make-to-Order)

```
