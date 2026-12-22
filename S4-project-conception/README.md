# DPP - Project Conception Phase (S4)

**Sequence diagram:** [`S4-project-conception.md`](S4-project-conception.md) | **Plain-language guide:** [`Phase4-Understanding.md`](Phase4-Understanding.md) | [Back to overview](../README.md)

## What happens in this phase?
While **Product Conception (S1)** prepares a manufacturer's product, **Project Conception (S4)** is where the **Designer (`Des`)** (architect/engineer) selects and specifies products for a **specific building project**.  
The Designer checks official data templates, explores available products and Digital Product Passports, defines the project's information requirements (**LOIN**), and embeds the chosen product specs into the **BIM / Design Model (`Auth`)**.

---

## One Unified Flow (Off-the-Shelf & Custom-Made Combined)
This sequence handles both standard and project-specific products in a **single flow**:
* When matching standard products already exist, the Designer retrieves their info directly from catalogs (`Cat`) and the DPP system (`Eng1`).
* When a custom or configured solution is needed, the Designer aligns performance and Generic Model (`GMN`) requirements directly with the **Manufacturer (`PM`)** (which connects to S1) and reference configurators (`MDM`).

---

## Who is involved?
* **`Des` (Designer):** Identifies product needs, explores market options, defines requirements (`LOIN`), and updates the BIM design model.
* **`PM` (Product Manufacturer):** Aligns on product concepts and custom/performance requirements (`GMN`).
* **`Cont` & `Own` (Contractor & Owner):** Contribute to concept choices, owner/voluntary properties, and performance specifications.
* **`DD` (Data Dictionary):** Supplies standardized product data templates (`Identifiers`, `hEN/CPR/DoPC`, national & owner properties).
* **`Cat` (Product Catalog System):** Serves up product information to the Designer (`Peppol BIS Catalogue`).
* **`Eng1` (DPP Info System - GTIN Level):** Provides matching GTIN DPP lists via standardized APIs and access controls, and links specs to BIM objects.
* **`MDM` (Master Data Management):** Supplies reference/variant configuration data when needed.
* **`FM` (Facility Management / Requirement Repository):** Stores the **Project Level Information Requirement(s) (`LOIN`)**.
* **`Auth` (Design Authoring Tool — e.g., BIM/Revit):** Updates `1 or X` product instances in the project design model with product specs and DPP links.

*(All 7 UMB stakeholders and 11 tools are declared in the diagram to keep every phase visually aligned.)*

---

## Step-by-Step Flow
1. **Identify Need & Get Definitions *(Violet)*:** `Des` identifies the need for a product (aligning concept with `Own`, `Cont`, `PM`) and fetches official product templates from `DD`.
2. **Explore Market & DPP Options *(Blue)*:** `Cat` serves up product options to `Des`, `Eng1` returns matching GTIN DPP lists (`EN 18222` / `EN 18239`), and `MDM` provides variant/fit reference data if needed.
3. **Specify Performance & Project Requirements *(Amber)*:** `Des` (with `Cont`) saves the **Project Level Information Requirement(s) (`LOIN`)** in `FM` and shares generic/performance requirements (`GMN`) with `PM` to confirm product alignment.
4. **Update Design Model *(Emerald Green)*:** `Des` updates `1 or X` instances in `Auth` (the BIM model), linking the building objects to the validated `GTIN` DPP references in `Eng1`.

---

## Standards Used
* **CIRPASS-2 D4.1** (Decentralized DPP architecture)
* **CEN/CLC EN 18222** (APIs for DPP lifecycle management & searchability)
* **CEN/CLC EN 18223** (System interoperability between BIM tools and DPP systems)
* **CEN/CLC EN 18239** (Access rights, security, and business confidentiality)
* **Peppol BIS Catalogue** & **LOIN / CPR / DoPC** (Construction specification & data templates)

---

## Input → Output
* **Input:** Product templates exist in `DD`; market `GTIN` DPPs exist in `Eng1`/`Cat` (or project is ready for bespoke `GMN` specification).
* **Output:**
  * Project `LOIN` requirements stored in `FM`.
  * Matching DPP options retrieved (`Cat`, `Eng1`, `MDM`) and aligned with `PM`.
  * `1 or X` instances updated in the BIM model (`Auth`) with specs and DPP links.
  * **Ready for Tendering, Procurement & Delivery (S5).**
