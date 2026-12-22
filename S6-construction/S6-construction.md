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

    Note over DD,Cat: COMPLIANCE CONTEXT<br/>Architecture: CIRPASS-2 D4.1 | APIs: EN 18222 | Persistence: prEN 18221 | Interop: EN 18223<br/>IDs & Carriers: EN 18219 (Instance IDs), EN 18220 (QR) | Security & Integrity: prEN 18239, prEN 18246

    Note over PM,Cat: PRE-CONDITIONS (S6)<br/>BIM_PIM (Auth): Project instances updated with product specs & GTIN links (S4)<br/>Asset_Records (FM) & Site_Delivery (Track): Physical sGTIN goods delivered on site, verified & logged (S5)

    rect rgba(147, 51, 234, 0.14)
        Note right of Cont: STEP 1: FETCH PIM INSTANCES & EXPECTED DPP REQUIREMENTS
        Note over Cont: FUNCTION: Retrieve Planned Instances, Installation Dates & Required DPP Specs
        Cont->>+Auth: FETCH Asset / Instance List from PIM
        Auth-->>-Cont: Asset / Instance List Returned

        Cont->>+Track: Provide List of Instances & Installation Dates
        Track->>+Eng1: FETCH DPP for Corresponding Products (GTIN Level - EN 18222 / prEN 18239)
        Eng1-->>-Track: Linked GTIN DPP Requirements Returned
        Track-->>-Cont: Display Details of Product Requirements from Linked DPP
    end

    rect rgba(37, 99, 235, 0.14)
        Note right of Cont: STEP 2: ON-SITE INSTALLATION, QR SCAN & SPATIAL COUPLING (sGTIN / GLN)
        Note over Cont: FUNCTION: Install Product, Scan QR Code (EN 18220) & Couple sGTIN to Location (GLN)
        Cont->>+Track: Scan Item QR Code (sGTIN) & Location ID (GLN - EN 18219)
        Track->>+Eng2: FETCH DPP for Corresponding Scanned Product (sGTIN Level)
        Eng2-->>-Track: Item-Level DPP & Inherited Properties Returned

        Track->>+Eng2: RECORD Installation Event & Spatial Coupling (sGTIN + GLN - prEN 18221 / prEN 18246)
        Eng2-->>-Track: Item DPP Updated with Install Info & Location

        Track->>+FM: CONNECT Asset Model (DBL) with Item DPP (sGTIN) & Record Installation Event
        FM-->>-Track: Asset Model Connected to Item DPP (Digital Twin Updated)
        Track-->>-Cont: sGTIN Connected & Installation Event Recorded
    end

    rect rgba(5, 150, 105, 0.15)
        Note right of Cont: STEP 3: UPDATE PIM / BIM MODEL WITH DPP LINKS & AS-BUILT DATA
        Note over Cont: FUNCTION: Update Asset / Element in PIM with DPP Link, Properties & Install Data
        Cont->>+Auth: UPDATE Asset / Element in PIM with DPP Link + Corresponding Properties (EN 18223)
        Auth-->>-Cont: PIM Element Linked to Item DPP

        Cont->>+Auth: UPDATE Asset / Element in PIM with Installation Data (Date, GLN Location, Checks)
        Auth-->>-Cont: As-Built PIM / BIM Model Updated
    end

    rect rgba(79, 70, 229, 0.15)
        Note right of Cont: STEP 4: VALIDATE DELIVERY & CONSOLIDATE ASSET MODEL FOR HANDOVER
        Note over Cont,FM: FUNCTION: Validate Information Delivery & Consolidate Asset Model (DBL)
        Cont->>+FM: Consolidate As-Built Asset Model (DPP in DBL - Product Digital Twin)
        FM-->>-Cont: Consolidated Asset Model Ready for Handover

        opt If Installation Milestone Invoicing Applies (Peppol BIS Invoice)
            DS->>+ERP: Issue BIS Invoice upon Verified Installation (EN 18216)
            ERP-->>-Cont: BIS Invoice Delivered to Contractor
        end
    end

    Note over PM,Cat: POST-CONDITIONS (S6)<br/>Spatial_Coupling: Physical sGTIN linked to building Location ID (GLN) in Eng2 & FM<br/>sGTIN_DPP (Eng2): Updated with permanent Installation Event, install date & location<br/>PIM_BIM (Auth): As-built elements updated with item DPP links, properties & installation data<br/>DBL_Asset_Model (FM): Consolidated Digital Twin ready for Handover (S7)

```
