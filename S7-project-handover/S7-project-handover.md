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

    Note over DD,Cat: COMPLIANCE CONTEXT<br/>Architecture: CIRPASS-2 D4.1 | APIs & Search: EN 18222 | Persistence: prEN 18221<br/>Access Rights & Security: prEN 18239 | Authentication & Integrity: prEN 18246

    Note over PM,Cat: PRE-CONDITIONS (S7)<br/>Spatial_Coupling: Physical sGTIN linked to building Location ID (GLN) in Eng2 & FM (S6)<br/>PIM_BIM (Auth) & DBL (FM): As-built elements & consolidated Asset Model ready for Handover (S6)

    rect rgba(147, 51, 234, 0.14)
        Note right of Cont: STEP 1: SYNC POSITIONS & UPDATE sGTIN DPP
        Note over Cont,Des: FUNCTION: Fetch GTIN Positions, Sync sGTIN List & Update Final Building Positions
        Cont->>+Auth: FETCH List of Positions for GTIN (from PIM)
        Auth-->>-Cont: Position List Returned

        Cont->>+Des: SYNC Possible Positions / Possible DPP (sGTIN List)
        Des-->>-Cont: Position & Instance Mapping Confirmed

        Cont->>+Eng2: UPDATE List of Possible Positions to Each DPP sGTIN (EN 18222 / prEN 18221)
        Eng2-->>-Cont: sGTIN Position Mapping Persisted
    end

    rect rgba(37, 99, 235, 0.14)
        Note right of Cont: STEP 2: FORMAL HANDOVER, AUTHORITY DOCS & VALIDATION
        Note over Cont,Own: FUNCTION: Handover Consolidated Asset Data, Permit Docs & Validate Information Delivery
        Cont->>+Track: Retrieve As-Built Handover Package & Authority / Permit Docs (prEN 18246)
        Track-->>-Cont: Consolidated Handover Package Ready

        Cont->>+Own: Project Handover (Asset Model + Product Verification & Authority Docs)
        Own->>+Eng2: Verify DPP Integrity & Transfer Owner Access Rights (prEN 18239)
        Eng2-->>-Own: Access Rights & DPP Integrity Confirmed
        Own-->>-Cont: Information Delivery Validated & Handover Accepted
    end

    rect rgba(217, 119, 6, 0.15)
        Note right of Own: STEP 3: FETCH PIM ASSET LIST & INFORMATION REQUIREMENTS
        Note over Own: FUNCTION: Retrieve PIM Asset List (with DPP Links) & Class Information Requirements
        Own->>+Auth: FETCH Asset List from PIM with DPP Links for Corresponding Products
        Auth-->>-Own: Asset List & Linked DPP URIs Returned

        Own->>+FM: FETCH Information Requirements for Corresponding Product Classes (LOIN)
        FM-->>-Own: Class Information Requirements Returned
    end

    rect rgba(5, 150, 105, 0.15)
        Note right of Own: STEP 4: UPDATE ASSET RECORDS IN DIGITAL BUILDING LOGBOOK (DBL)
        Note over Own,FM: FUNCTION: Populate & Persist Asset Records in DBL (Product Digital Twin)
        Own->>+Eng1: FETCH Validated Model / Product Data (EN 18222)
        Eng1-->>-Own: Governed Product Data Returned

        Own->>+FM: UPDATE Asset Records with New Product Data (DPP in DBL - prEN 18221)
        FM-->>-Own: Asset Records Updated & Archived (Ready for Operation & Maintenance)
    end

    Note over PM,Cat: POST-CONDITIONS (S7)<br/>sGTIN_Positions (Eng2): Final building positions synced & persisted per sGTIN<br/>Ownership & Authority Compliance: Handover validated, owner access rights active (prEN 18239), permit docs verified<br/>DBL_Asset_Model (FM): Asset records updated with full product & DPP data (Product Digital Twin)<br/>Next Phase (S8): Building ready for Operation & Maintenance (FM / Tandem)

```
