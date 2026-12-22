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

    Note over PM,Cat: PRE-CONDITIONS (S2)<br/>GTIN_DPP_Backbone: Validated JSON-LD anchored in Eng1 (GTIN level)<br/>DataCarrier_URI & EU_Metadata_Registry: GTIN baseline registered<br/>Product Flow Status: Entering Serialized Manufacturing Phase

    rect rgba(217, 119, 6, 0.15)
        Note right of PM: SCENARIO 1: BATCH LEVEL PRODUCTION
        opt If Standard Product (Batch Production)
            PM->>+Eng2: SEND DATA (Batch JSON-LD Event)
            Note right of PM: Payload identified by Digital Link URI:<br/>/01/{GTIN}/10/{Batch}
            Note right of Eng2: Semantic Inheritance (D4.1):<br/>Links new Batch Record to GTIN Model (Eng1)
            Eng2-->>-PM: Batch Level DPP Record Created (Confirmation)
        end
    end

    rect rgba(37, 99, 235, 0.14)
        Note right of PM: SCENARIO 2: ITEM LEVEL PRODUCTION (Serialization)
        Note over PM: FUNCTION: Physical Labeling with Data Carrier (QR Code - EN 18220)

        alt Standard Product (From Batch)
            PM->>+Eng2: CREATE (sGTIN Level JSON-LD)
            Note right of PM: Matches GS1 AI: (01) GTIN + (21) Serial<br/>URI: /01/{GTIN}/21/{SerialNumber}
        else Custom-Made Product (Direct to Item)
            PM->>+Eng2: CREATE (sGTIN Level JSON-LD)
            Note right of PM: Matches GS1 AI: (01) + (21)<br/>URI: /01/{GTIN}/21/{SerialNumber} + Project ID
        end

        Note right of Eng2: [dpp-validator]: Inherited fields remain empty<br/>Detailed product data cascades from Batch (Eng2) & GTIN (Eng1)
        Eng2-->>-PM: FETCH Confirmation Ref (Item successfully anchored)
    end

    rect rgba(79, 70, 229, 0.15)
        Note right of PM: REGULATORY GATE: EU REGISTRY METADATA
        opt Pending EU Regulation on Granularity
            Note right of Eng2: [dpp-data-extractor]: Extract Batch/sGTIN Search Keys
            Eng2->>+EU: REGISTER METADATA (Batch/sGTIN Keys & URI)?
            Note right of EU: EU DPP Registry (Metadata only)
            EU-->>-Eng2: Registration Acknowledged (If required)
        end
    end

    Note over PM,Cont: PREPARING FOR "ON SITE" EXECUTION (Convergence)<br/>Product Flow has generated a physical serialised product (sGTIN).<br/>It is now ready for the "Couple ID Product (sGTIN) / ID Location (GLN)" event<br/>to link the physical item to its spatial room/zone in the building.

    Note over PM,Cat: POST-CONDITIONS (S2)<br/>Batch_DPP: Anchored in Eng2 (/01/{GTIN}/10/{Batch}) if Standard Product<br/>sGTIN_DPP: Anchored in Eng2 (/01/{GTIN}/21/{SerialNumber}) with D4.1 inheritance<br/>EU_Metadata_Registry: Batch/sGTIN metadata registered via Eng2 (optional/pending regulation)<br/>PhysicalProduct & DataCarrier: QR Code (EN 18220) instantiated, ready for scanning & sGTIN/GLN coupling

```
