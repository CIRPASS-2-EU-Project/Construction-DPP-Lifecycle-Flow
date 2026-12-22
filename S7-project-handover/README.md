# DPP - Project Handover Phase (S7)

**Sequence diagram:** [`S7-project-handover.md`](S7-project-handover.md) | **Plain-language guide:** [`Phase7-Understanding.md`](Phase7-Understanding.md) | [Back to overview](../README.md)

## What happens in this phase?
Once all products are installed on site (**S6 — Construction Phase**), the **Contractor (`Cont`)** formally hands over the completed building and its digital records to the **Owner (`Own`)**.  
In **Project Handover (S7)**, building positions are synced against serialized `sGTIN` DPPs (`Eng2`), regulatory/authority documentation and information delivery are validated, and the **Owner** populates the building's **Asset Management Tool / Digital Building Logbook (`FM` / DBL)** with verified product and DPP data.

---

## One Unified Flow (Standard & Custom-Made Combined)
At handover, all installed products—whether standard or custom-made—go through **one unified handover sequence**: position reconciliation, integrity/compliance verification, access-rights transfer, and long-term archiving inside the Owner's **Digital Building Logbook (`FM`)**.

---

## Who is involved?
* **`Cont` (Contractor):** Syncs GTIN/sGTIN building positions, compiles the as-built handover package & authority/permit documentation, and delivers it to the Owner.
* **`Des` (Designer):** Confirms alignment between planned design positions (`PIM`) and installed `sGTIN` lists.
* **`Own` (Owner):** Validates information delivery, takes over DPP access rights, retrieves PIM asset lists & class requirements, and updates the permanent Asset Records (`DBL`).
* **`Auth` (Design Authoring Tool / PIM):** Provides GTIN position lists and the final Asset List with linked DPP URIs.
* **`Track` (Installation Tracking System):** Supplies the consolidated as-built construction package and compliance/permit records.
* **`Eng1` & `Eng2` (DPP Info Systems):** Store finalized `sGTIN` building positions (`Eng2`), transfer Owner access rights (`EN 18239`), verify integrity (`EN 18246`), and provide governed GTIN data (`Eng1`).
* **`FM` (Facility Management / DBL):** Supplies class Information Requirements (`LOIN`) and archives updated Asset Records (`Product Digital Twin`).

*(All 7 UMB stakeholders and 11 tools are declared in the diagram to keep every phase visually aligned.)*

---

## Step-by-Step Flow
1. **Sync Positions & Update sGTIN DPP *(Violet)*:** `Cont` fetches GTIN positions from `Auth`, syncs the possible positions / `sGTIN` list with `Des`, and updates each `sGTIN` DPP in `Eng2` with its finalized building position (`EN 18222` / `EN 18221`).
2. **Formal Handover & Validation *(Blue)*:** `Cont` pulls the as-built package and authority/permit documentation from `Track` and delivers it to `Own`. `Own` verifies DPP integrity (`EN 18246`), activates Owner access rights (`EN 18239`), and validates information delivery.
3. **Fetch Asset List & Requirements *(Amber)*:** `Own` fetches the Asset List with DPP links from `Auth` (PIM) and retrieves the Information Requirements (`LOIN`) for each product class from `FM`.
4. **Update Digital Building Logbook *(Emerald Green)*:** `Own` pulls governed product data (`Eng1`) and updates the Asset Records in `FM` (`DPP in DBL — Product Digital Twin`) for long-term persistence (`EN 18221`).

---

## Standards Used
* **CIRPASS-2 D4.1** (Decentralized DPP lifecycle & Digital Building Logbook integration)
* **CEN/CLC EN 18222** (APIs for DPP lifecycle management & searchability)
* **CEN/CLC EN 18221** (Data storage, long-term archiving & persistence)
* **CEN/CLC EN 18239** (Access rights management, security & business confidentiality)
* **CEN/CLC EN 18246** (Data authentication, reliability & integrity)

---

## Input → Output
* **Input:** `sGTIN / GLN` spatial coupling completed (S6); consolidated PIM (`Auth`) & Asset Model (`FM`) ready for handover.
* **Output:**
  * Final building positions synced and persisted on each `sGTIN` DPP (`Eng2`).
  * Information delivery validated, authority/permit docs verified, and Owner access rights active.
  * Asset Records updated with product & DPP data in `FM` (**Digital Building Logbook**).
  * **Ready for Operation & Maintenance (S8).**
