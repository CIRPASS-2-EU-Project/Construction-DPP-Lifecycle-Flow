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

    Note over DD,Cat: COMPLIANCE CONTEXT<br/>Architecture: CIRPASS-2 D4.1 | APIs & Search: EN 18222 | Interop: EN 18223<br/>Access Rights & Security: prEN 18239 | Storage & Persistence: prEN 18221

    Note over PM,Cat: PRE-CONDITIONS (S8)<br/>DBL_Asset_Model (FM): Handover completed, Asset records updated with product & DPP data (S7)<br/>sGTIN_DPP (Eng2) & Ownership: Building positions persisted, Owner access rights active (prEN 18239)

    rect rgba(37, 99, 235, 0.14)
        Note right of Own: STEP 1: SCAN QR CODE & ACCESS DPP / DIGITAL TWIN
        Note over Own: FUNCTION: Scan QR Code on Product During Operation or Maintenance
        Own->>+FM: Locate Asset in DBL (Product Digital Twin) & Check Service History
        FM-->>-Own: Asset Record & Linked sGTIN URI Returned

        Own->>+Eng2: FETCH Item DPP & Maintenance Guidelines (EN 18222 / prEN 18239)
        Eng2->>+Eng1: Inherit Model Specs & Maintenance Baseline (D4.1)
        Eng1-->>-Eng2: GTIN Maintenance Baseline Returned
        Eng2-->>-Own: Authenticated Item DPP & Lifecycle History Returned
    end

    rect rgba(217, 119, 6, 0.15)
        Note right of Own: STEP 2: ACCESS SPARE PARTS, UPGRADES & MANUFACTURER OFFERING
        Note over Own,PM: FUNCTION: Check Manufacturer Offering on Spare Parts, Repairs & Upgrades
        Own->>+Cat: Follow DPP Link to Manufacturer Spare Parts & Upgrades Offering (EN 18223)
        Cat-->>-Own: Compatible Spare Parts, Upgrades & Service Manuals Returned

        opt If Spare Part or Upgrade Component Ordered
            Own->>+ERP: Create Spare Part / Upgrade Order
            ERP->>+PM: Send Spare Part / Upgrade Request
            PM-->>-ERP: Compatible Part & Updated DPP Reference Supplied
            ERP-->>-Own: Component Order Confirmed
        end
    end

    rect rgba(5, 150, 105, 0.15)
        Note right of Own: STEP 3: RECORD MAINTENANCE & LIFECYCLE CHANGES
        Note over Own: FUNCTION: Record Maintenance / Changes to Product Throughout Lifecycle
        Own->>+Eng2: UPDATE Item DPP (sGTIN) with Maintenance, Repair or Upgrade Event (prEN 18221)
        Eng2-->>-Own: Lifecycle Event Persisted in Item DPP

        Own->>+FM: UPDATE Asset Record in DBL (Product Digital Twin) with Lifecycle Changes
        FM-->>-Own: Asset Record & Operational Log Updated
    end

    rect rgba(79, 70, 229, 0.15)
        Note right of Own: STEP 4: VALIDATE INFORMATION DELIVERY & PERSISTENCE
        Note over Own,FM: FUNCTION: Validate Information Delivery & Sync DBL with Item DPP
        Own->>+FM: Validate Information Completeness & Persistence Check (prEN 18221 / prEN 18239)
        FM->>+Eng2: Verify Sync Between DBL Asset Record & Item DPP (EN 18223)
        Eng2-->>-FM: Operational DPP State Verified & Archived
        FM-->>-Own: Operational Digital Twin Validated (Ready for Next Cycle or End-of-Life)
    end

    Note over PM,Cat: POST-CONDITIONS (S8)<br/>sGTIN_DPP (Eng2): Updated with all maintenance, repair, spare-part & upgrade events throughout lifecycle<br/>DBL_Asset_Model (FM): Synchronized Product Digital Twin archived with full operational history (prEN 18221)<br/>Next Phase (S9): Complete lifecycle traceability ready for End-of-Life & Reuse assessment (2LS)

```
