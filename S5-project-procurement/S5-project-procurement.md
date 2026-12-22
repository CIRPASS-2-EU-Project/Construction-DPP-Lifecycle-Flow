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

    Note over DD,Cat: COMPLIANCE CONTEXT<br/>Architecture: CIRPASS-2 D4.1 | APIs: EN 18222 | Unique IDs: EN 18219<br/>Security & Integrity: prEN 18239, prEN 18246 | Data Exchange (EDI/Peppol): EN 18216

    Note over PM,Cat: PRE-CONDITIONS (S5)<br/>BIM_Model (Auth): 1 or X project instance(s) updated with product specs & DPP links (S4)<br/>Product_DPPs: GTIN DPPs anchored in Eng1 (S1) and sGTIN items ready in Eng2 or triggered on order (S2 / S3)

    rect rgba(147, 51, 234, 0.14)
        Note right of Cont: STEP 1: EXTRACT BIM ELEMENTS & CREATE ASSET RECORDS
        Note over Cont: FUNCTION: Extract List of Elements from Design Model & Link Asset Records
        Cont->>+Auth: FETCH Model Elements (1 or X Instances)
        Auth-->>-Cont: BIM Element List & Specs Returned

        Cont->>+FM: CREATE Asset Records
        FM-->>-Cont: Asset Records Created

        Cont->>+Eng1: READ DPP Records (EN 18222 / prEN 18239)
        Eng1->>+FM: Link DPP (GTIN Level) to Asset Records
        FM-->>-Eng1: GTIN Link Confirmed
        Eng1-->>-Cont: DPP Records Returned

        Cont->>+FM: UPDATE Asset Records with Project Specs
        FM-->>-Cont: Asset Records Updated
    end

    rect rgba(37, 99, 235, 0.14)
        Note right of Cont: STEP 2: TENDERING, DPP CHECK & ORDERING
        Note over Cont: FUNCTION: Create Order for List of GTIN x Qty (or Configured Spec)
        Cont->>+Eng1: FETCH DPP Info for Specific GTIN(s) (EN 18219 / EN 18222)
        Eng1-->>-Cont: Specific GTIN DPP Info Returned

        Cont->>+MDM: Request Reference / Product Fit Verification (LCA) if Needed
        MDM-->>-Cont: Reference / LCA Fit Confirmed

        Cont->>+ERP: Create Project Purchase Order (GTIN x Qty)
        ERP->>+DS: SEND BIS ORDER (Peppol EDI - EN 18216) to Supplier (DS or Direct PM)
        DS-->>-ERP: BIS ORDER-CONFIRMATION
        ERP-->>-Cont: Project Order Confirmed
    end

    rect rgba(5, 150, 105, 0.15)
        Note right of DS: STEP 3: SUPPLIER sGTIN PREPARATION, INVENTORY & DISPATCH
        Note over DS,PM: FUNCTION: Receive Order, Prepare sGTIN DPP Records & Dispatch Goods
        DS->>+Eng2: CREATE or Assign DPP Record (sGTIN Level - EN 18219)
        Eng2-->>-DS: sGTIN DPP Record Ready

        opt If Supplied from Distributor Stock (IMS Update)
            DS->>+IMS: Update Distributor Inventory (Pick Dispatched sGTINs)
            IMS-->>-DS: Distributor Inventory Updated
        end

        DS->>+Eng2: UPDATE Delivery Status & RECORD Delivery Event (sGTIN)
        Eng2-->>-DS: Delivery Event Recorded in DPP

        DS->>+ERP: Issue BIS Advanced Despatch Advice (DESADV) & BIS Invoice
        ERP-->>-Cont: Deliver DESADV (sGTIN List & Warranty Start Date) & BIS Invoice

        DS->>+Cont: Send Physical Goods (Labeled with Data Carriers)
    end

    rect rgba(79, 70, 229, 0.15)
        Note right of Cont: STEP 4: SITE RECEIPT, DPP VERIFICATION & ASSET MODEL UPDATE
        Note over Cont: FUNCTION: Receive Goods, Verify DPP Conformity & Update Asset Model
        Cont->>+Eng1: FETCH List of DPP (GTIN Level) & Verify Integrity (prEN 18246)
        Eng1-->>-Cont: GTIN DPP Conformity Baseline Returned

        Cont->>+Track: Log Site Receipt & Verify Delivered sGTIN Items
        Track->>+Eng2: Verify sGTIN DPP & Update Site Receipt Status
        Eng2-->>-Track: sGTIN Conformity & Warranty Start Date Confirmed
        Track-->>-Cont: Site Receipt Verified

        Cont->>+FM: UPDATE Delivery Status & RECORD Delivery Event (Asset Model)
        FM-->>-Cont: Asset Model Updated (Ready for On-Site Installation)

        Cont-->>-DS: Project Goods Receipt Confirmed
    end

    Note over PM,Cat: POST-CONDITIONS (S5)<br/>Asset_Records (FM): Created, linked to GTIN DPPs, and updated with Delivery Event & Warranty Start Date<br/>EDI_Orders (ERP): BIS Order, Order-Confirmation, DESADV & BIS Invoice completed<br/>sGTIN_DPP (Eng2): Created/assigned at sGTIN level and updated with delivery event<br/>Next Phase (S6): Verified physical sGTIN goods on site, ready for Installation & "sGTIN / GLN" coupling

```
