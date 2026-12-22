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

    Note over DD,Cat: COMPLIANCE CONTEXT<br/>Architecture: CIRPASS-2 D4.1 | Interop & APIs: EN 18222, EN 18223, EN 18216 (EDI/Peppol)<br/>Security & Auth: prEN 18239, prEN 18246 (Business Wallet) | Data Carriers: EN 18220

    Note over PM,Cat: PRE-CONDITIONS (S3)<br/>Product Model: GTIN baseline anchored in Eng1 (S1) & Cat updated<br/>Production: Batch & sGTIN items anchored in Eng2 with QR Codes (S2, or triggered upon order)

    rect rgba(37, 99, 235, 0.14)
        Note right of DS: STEP 1: CATALOG BROWSING, CONFIGURATION & DPP RETRIEVAL
        Note over DS,Cont: FUNCTION: Browse Manufacturer's Catalogue & Check Product Fit
        DS->>+Cat: FETCH Public DPP / Catalog Info (GTIN)
        Cat-->>-DS: Public DPP Data Returned

        opt If Private DPP Info Needed (AUTH - Business Wallet)
            DS->>+Eng1: FETCH Private Info from DPP (GTIN) under AUTH
            Note right of Eng1: prEN 18239 / prEN 18246:<br/>Access Rights & Business Confidentiality
            Eng1-->>-DS: Authenticated Private DPP Data Returned
        end

        Cont->>+MDM: Request Reference Data / Product Fit Verification (LCA)
        MDM-->>-Cont: Reference Product Data (DPP-like Minimum Content)
    end

    rect rgba(217, 119, 6, 0.15)
        Note right of DS: STEP 2: ORDERING, EDI TREATMENT & CATALOG OFFERING
        Note over DS,Cont: FUNCTION: Create Order List (GTIN x Qty)
        DS->>+ERP: Create EDI Order (GTIN x Qty)
        ERP->>+PM: SEND BIS ORDER (Peppol EDI - EN 18216)
        PM-->>-ERP: BIS ORDER-CONFIRMATION
        ERP-->>-DS: Order Confirmed

        Note over PM,Eng2: Note: If item is not yet in stock, Order Confirmation triggers GTIN (S1) & sGTIN (S2) production prior to dispatch.

        opt If Make-to-Stock (Distributor Catalogue & Latest DPP Sync)
            DS->>+Eng1: FETCH Public & Private DPP (GTIN) under AUTH (Latest Version)
            Eng1-->>-DS: Latest Governed GTIN DPP Returned
            Note over DS: FUNCTION: Create Catalogue & Price List in Own System for Offering
            DS->>+Cat: Publish Distributor Catalogue & Price List
            Cat-->>-DS: Distributor Offering Stored
        end
    end

    rect rgba(5, 150, 105, 0.15)
        Note right of PM: STEP 3: DISPATCH, DISTRIBUTOR RECEIPT & QR CONFORMITY CHECK
        Note over PM: FUNCTION: Prepare Delivery Note (DESADV) with sGTIN List & Warranty Start Date
        PM->>+ERP: Issue BIS Advanced Despatch Advice (DESADV) & BIS E-Invoice
        ERP-->>-DS: Deliver DESADV (sGTIN List) & BIS E-Invoice

        opt If Make-to-Stock (Delivery & Stocking at Distributor DS)
            PM->>+DS: Send Goods (Labeled with QR Codes - EN 18220)
            Note over DS: FUNCTION: Receive Goods & Scan QR Code on Delivery Note / Items
            DS->>+Eng2: UPDATE sGTIN Status ("Delivered to Store")
            Eng2->>+Eng1: FETCH GTIN DPP Data to Validate Order Conformity
            Eng1-->>-Eng2: GTIN Conformity Baseline Returned
            Eng2-->>-DS: sGTIN Status Updated & Order Conformity Validated

            DS->>+IMS: Register Verified sGTIN Items in Distributor Stock
            IMS-->>-DS: Distributor Inventory Updated
            DS-->>-PM: Store Goods Receipt Confirmed
        end
    end

    rect rgba(79, 70, 229, 0.15)
        Note right of Cont: STEP 4: SITE DELIVERY, VERIFICATION & WARRANTY ACTIVATION
        PM->>+ERP: Issue Site BIS DESADV & BIS E-Invoice
        ERP-->>-Cont: Deliver Site DESADV (Warranty Start Date) & E-Invoice

        PM->>+Cont: Deliver Physical Goods to Construction Site (Direct or via DS)
        Note over Cont: FUNCTION: Receive Goods & Verify Product via QR Code (EN 18220)
        Cont->>+Track: Log Site Delivery & Run Product Verification
        Track->>+Eng2: UPDATE sGTIN Status ("Delivered to Site" + Warranty Start Date)
        Eng2-->>-Track: sGTIN DPP Updated & Conformity Verified
        Track-->>-Cont: Site Delivery Verified
        Cont-->>-PM: Site Receipt Confirmed
    end

    Note over PM,Cat: POST-CONDITIONS (S3)<br/>EDI / Procurement: BIS Order, Order-Confirmation, DESADV & E-Invoice exchanged<br/>If Make-to-Stock: DS Catalogue & IMS stock updated, sGTIN = "Delivered to Store", GTIN conformity validated<br/>Site Delivery: sGTIN = "Delivered to Site" + Warranty Start Date anchored in Eng2 & logged in Track<br/>Next Phase (S6): Physical sGTIN items ready for On-Site Installation & "sGTIN / GLN" spatial coupling

```
