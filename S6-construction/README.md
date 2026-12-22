# DPP - Construction & Installation Phase (S6)

**Sequence diagram:** [`S6-construction.md`](S6-construction.md) | **Plain-language guide:** [`Phase6-Understanding.md`](Phase6-Understanding.md) | [Back to overview](../README.md)

## What happens in this phase?
Once verified products are delivered on site (**S5 — Project Procurement**), the **Contractor (`Cont`)** installs them in the building and connects the **physical item (`sGTIN`)** to its **exact building location (`GLN`)** and digital twin.  
In **Construction Phase (S6)**, the Contractor retrieves the planned instances and DPP requirements, scans each product's QR code upon installation, updates the item DPP (`Eng2`), updates the **Project Information Model (`Auth` / PIM)** with as-built data, and consolidates the **Asset Model / Digital Building Logbook (`FM` / DBL)** for handover.

---

## One Unified Flow (Standard & Custom-Made Combined)
Whether a product was supplied from stock or custom-made for the project, on-site installation follows **one single unified workflow**: every installed item is scanned via its **Data Carrier (`EN 18220`)**, coupled to its building location (`GLN`), recorded in `Eng2`, and synced across `Track`, `Auth` (PIM), and `FM` (DBL).

---

## Who is involved?
* **`Cont` (Contractor):** Retrieves planned instances, installs products, scans QR codes (`sGTIN`) + locations (`GLN`), updates the PIM, and consolidates the Asset Model for handover.
* **`DS` (Distributor / Supplier):** Optionally triggers milestone `BIS Invoice` via `ERP` once installation is verified.
* **`Auth` (Design Authoring Tool / PIM):** Provides the planned asset/instance list and receives as-built `sGTIN` DPP links, properties, and installation data.
* **`Track` (Installation Tracking System):** Displays installation dates and DPP requirements, captures QR scans (`sGTIN`), and orchestrates installation event updates.
* **`Eng1` & `Eng2` (DPP Info Systems):** Supply GTIN requirement baselines (`Eng1`) and store item-level `sGTIN` installation events & `GLN` couplings (`Eng2`).
* **`FM` (Facility Management / Asset Model / DBL):** Connects the Asset Model to item-level DPPs (`Product Digital Twin`) and consolidates the as-built record for Handover.
* **`ERP` (ERP / Procurement System):** Handles optional milestone `BIS Invoice` settlement.

*(All 7 UMB stakeholders and 11 tools are declared in the diagram to keep every phase visually aligned.)*

---

## Step-by-Step Flow
1. **Fetch Planned Instances & Requirements *(Violet)*:** `Cont` pulls the Asset/Instance list from `Auth` (PIM), provides installation dates to `Track`, and fetches GTIN DPP requirements from `Eng1` so installers see exact product requirements.
2. **Install, Scan QR & Spatial Coupling *(Blue)*:** `Cont` installs the item, scans its QR code (`sGTIN`) and location (`GLN`) via `Track`, retrieves item DPP details from `Eng2`, records the **Installation Event** in `Eng2`, and connects the Asset Model (`FM` / DBL) to the item DPP.
3. **Update PIM / BIM with As-Built Data *(Emerald Green)*:** `Cont` updates the elements in `Auth` (PIM) with the item-level **DPP Link**, corresponding properties, and as-built **Installation Data** (date, location, checks).
4. **Consolidate for Handover *(Indigo)*:** `Cont` validates information delivery and consolidates the **As-Built Asset Model (DBL — Digital Twin)** in `FM` for **Handover (S7)** *(with optional `BIS Invoice` settlement via `ERP`)*.

---

## Standards Used
* **CIRPASS-2 D4.1** (Decentralized DPP architecture & Digital Twin / DBL integration)
* **CEN/CLC EN 18219 & EN 18220** (Unique instance IDs `sGTIN` / `GLN` & QR Code Data Carriers)
* **CEN/CLC EN 18222 & EN 18223** (APIs & interoperability across `Track`, `Auth`, `FM`, and `Eng1`/`Eng2`)
* **CEN/CLC EN 18221, EN 18239 & EN 18246** (Long-term persistence, access rights, authentication & integrity)

---

## Input → Output
* **Input:** Project instances in `Auth` (S4); verified `sGTIN` products delivered on site in `Track` & `FM` (S5).
* **Output:**
  * Physical `sGTIN` coupled to building location `GLN` in `Eng2` & `FM`.
  * `sGTIN` DPP updated with permanent **Installation Event**.
  * PIM/BIM (`Auth`) updated with item DPP links, properties & installation data.
  * **Consolidated Asset Model / DBL (`FM`) ready for Handover (S7).**
