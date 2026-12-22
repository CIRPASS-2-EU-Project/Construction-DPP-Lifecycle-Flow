# DPP - Project Procurement Phase (S5)

**Sequence diagram:** [`S5-project-procurement.md`](S5-project-procurement.md) | **Plain-language guide:** [`Phase5-Understanding.md`](Phase5-Understanding.md) | [Back to overview](../README.md)

## What happens in this phase?
Once the building's design model is updated with product specs (**S4 — Project Conception**), the **Contractor (`Cont`)** purchases the real products needed for the construction site.  
In **Project Procurement (S5)**, the Contractor extracts quantities from the BIM model (`Auth`), sets up **Asset Records (`FM`)**, places electronic **Peppol BIS** orders (`ERP`), receives the serialized goods (`sGTIN`), checks DPP conformity, and records the delivery event in the building's **Asset Model**.

---

## One Unified Flow (Stock & Custom-Made Combined)
This workflow handles all project purchases in **one continuous sequence**:
* Orders flow through standardized **Peppol BIS** messages (`Order`, `Order-Confirmation`, `DESADV`, `Invoice`) to the Supplier (`DS` or directly `PM` for bespoke items).
* When goods come from a **Distributor's warehouse**, stock is updated in `IMS`. When bespoke items are ordered, `sGTIN` records are created/assigned in `Eng2` upon order confirmation.

---

## Who is involved?
* **`Cont` (Contractor):** Extracts BIM quantities, creates asset records, places orders, receives goods on site, verifies DPPs, and updates the Asset Model.
* **`DS` / `PM` (Supplier / Manufacturer):** Receives the order, assigns/creates `sGTIN` DPP records, updates delivery status, ships goods, and issues `DESADV` & `BIS Invoice`.
* **`Auth` (Design Authoring Tool):** Supplies the `1 or X` project model elements from S4.
* **`FM` (Facility Management / Asset Model):** Stores Asset Records, links GTIN DPPs, and logs the final site delivery event.
* **`Eng1` & `Eng2` (DPP Info Systems):** Provide GTIN DPP records/conformity checks (`Eng1`) and manage `sGTIN` creation & delivery events (`Eng2`).
* **`MDM` (Master Data Management):** Supports product fit / LCA verification during tendering if needed.
* **`ERP` (ERP / Procurement System):** Handles standardized **Peppol BIS** orders, despatch advice, and invoices.
* **`IMS` (Inventory Management System):** Tracks stock deduction when supplied from a Distributor's store.
* **`Track` (Installation Tracking System):** Logs physical receipt and verifies `sGTIN` items on site.

*(All 7 UMB stakeholders and 11 tools are declared in the diagram to keep every phase visually aligned.)*

---

## Step-by-Step Flow
1. **Extract BIM & Create Asset Records *(Violet)*:** `Cont` pulls `1 or X` elements from `Auth`, creates Asset Records in `FM`, reads DPP records from `Eng1` (linking GTIN DPPs to Asset Records), and updates `FM` with project specs.
2. **Tender Check & Electronic Ordering *(Blue)*:** `Cont` fetches specific GTIN DPP details (`Eng1`), checks product fit/LCA (`MDM`) if needed, and sends a `BIS Order` via `ERP` to the Supplier (`DS` / `PM`), receiving `BIS Order-Confirmation`.
3. **Supplier sGTIN Prep & Dispatch *(Emerald Green)*:** The Supplier creates/assigns `sGTIN` DPP records in `Eng2` (updating `IMS` if picked from distributor stock), records the delivery event in `Eng2`, issues `BIS DESADV` (with warranty start date) & `BIS Invoice`, and ships the goods.
4. **Site Receipt, Verification & Asset Model Update *(Indigo)*:** `Cont` receives the goods, fetches GTIN conformity data (`Eng1`), verifies `sGTIN` items via `Track` & `Eng2`, updates the **Delivery Event in `FM` (Asset Model)**, and confirms receipt.

---

## Standards Used
* **CIRPASS-2 D4.1** (Decentralized DPP architecture & Asset linkage)
* **CEN/CLC EN 18216** (Data exchange protocols — Peppol BIS EDI)
* **CEN/CLC EN 18219** (Unique identifiers — `GTIN`, `sGTIN`)
* **CEN/CLC EN 18222** (APIs for DPP lifecycle & searchability)
* **CEN/CLC EN 18239 & EN 18246** (Access rights, security, data authentication & integrity)

---

## Input → Output
* **Input:** BIM model elements (`1 or X` instances) updated in `Auth` (S4); GTIN/sGTIN DPPs ready in `Eng1`/`Eng2`.
* **Output:**
  * Asset Records created in `FM`, linked to GTIN DPPs, and updated with Delivery Event & Warranty Start Date.
  * `BIS Order`, `Order-Confirmation`, `DESADV` & `BIS Invoice` completed (`ERP`).
  * `sGTIN` records created/updated in `Eng2` and verified on site via `Track`.
  * **Ready for On-Site Installation & `sGTIN / GLN` Spatial Coupling (S6).**
