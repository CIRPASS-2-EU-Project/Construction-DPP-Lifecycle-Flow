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

    Note over DD,Cat: COMPLIANCE CONTEXT<br/>Architecture: CIRPASS-2 D4.1 | APIs & Search: EN 18222 | Interop: EN 18223<br/>Access Rights & Confidentiality: prEN 18239 | EDI Catalogue: Peppol BIS Catalogue

    Note over PM,Cat: PRE-CONDITIONS (S4)<br/>Product Dictionary: Semantic templates (Identifiers, hEN / CPR / DoPC, National & Owner properties) exist in DD<br/>Market & Project Context: Construction project initiated (Des, Own, Cont), GTIN DPPs available in Eng1 / Cat or ready for GMN specification

    rect rgba(147, 51, 234, 0.14)
        Note right of Des: STEP 1: IDENTIFY NEED & FETCH SEMANTIC DEFINITIONS
        Note over Des: FUNCTION: Identify Need for a Product & Align Concept (with Own, Cont, PM)
        Des->>+DD: FETCH Data Definitions for Required Product Classes
        Note right of DD: Identifiers, hEN / CPR / DoPC + Add info,<br/>National properties, Owners / voluntary properties
        DD-->>-Des: Dictionary Data Template Returned
    end

    rect rgba(37, 99, 235, 0.14)
        Note right of Des: STEP 2: EXPLORE PRODUCT MARKET & DPP OPTIONS
        Note over Des: FUNCTION: Explore Product Market to Understand Options
        Des->>+Cat: Browse Catalog & Request Product Options (Peppol BIS Catalogue)
        Cat-->>-Des: Serve up Product Information to Designer

        Des->>+Eng1: FETCH DPP List Based on Required Specification (EN 18222 / prEN 18239)
        Eng1-->>-Des: Matching GTIN DPP List Returned

        Des->>+MDM: Request Reference / Variant Config & Product Fit (if needed)
        MDM-->>-Des: Reference Product Data Returned
    end

    rect rgba(217, 119, 6, 0.15)
        Note right of Des: STEP 3: SPECIFY PERFORMANCE & PROJECT REQUIREMENTS
        Note over Des,Cont: FUNCTION: Specify Performance / Specific Product & Level Of Information Need (LOIN)
        Des->>+FM: CREATE Project Level Information Requirement(s) (LOIN)
        FM-->>-Des: Project Information Requirements Stored

        Des->>+PM: Share Project Performance / Generic Model Requirements (GMN)
        Note right of PM: Aligns Project Flow with Product Flow (triggers S1 if bespoke GTIN design needed)
        PM-->>-Des: Matching Product Spec / GTIN Alignment Confirmed
    end

    rect rgba(5, 150, 105, 0.15)
        Note right of Des: STEP 4: UPDATE DESIGN / BIM MODEL
        Note over Des: FUNCTION: Update Design Model to Include Product Info / Spec
        Des->>+Auth: UPDATE 1 or X Instance(s) in Project Model with Spec
        Auth->>+Eng1: Link BIM Object(s) to GTIN DPP Reference (EN 18223)
        Eng1-->>-Auth: DPP Spec / Resolver Link Confirmed
        Auth-->>-Des: Project Design Model Updated (1 or X Instances)
    end

    Note over PM,Cat: POST-CONDITIONS (S4)<br/>Project_LOIN: Project Level Information Requirement(s) created in FM<br/>Product_Options: Product info served by Cat, matching DPP List fetched from Eng1 & reference config checked in MDM<br/>Project_Product_Alignment: Generic Model (GMN) / performance spec aligned with PM (links to S1 if custom-made)<br/>BIM_Model (Auth): 1 or X project instance(s) updated with product specs & DPP links, ready for procurement (S5)

```
