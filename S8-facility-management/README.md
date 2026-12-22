# DPP - Facility Management / Operation & Maintenance Phase (S8)

**Sequence diagram:** [`S8-facility-management.md`](S8-facility-management.md) | **Plain-language guide:** [`Phase8-Understanding.md`](Phase8-Understanding.md) | [Back to overview](../README.md)

## What happens in this phase?
After handover (**S7 — Project Handover**), the building enters its long-term operational life.  
In **Facility Management (S8)**, the **Owner / Facility Manager (`Own`)** scans product QR codes on site to inspect equipment, accesses manufacturer **spare parts and upgrades**, and continuously records **maintenance, repairs, and replacements** in both the item DPP (`Eng2`) and the building's **Digital Building Logbook (`FM` / DBL)**.

---

## One Unified Flow (Standard & Custom-Made Combined)
During operation and maintenance, all installed assets—whether originally standard or custom-made—follow **one unified lifecycle loop**: QR code scan, authenticated DPP retrieval, optional spare-part/upgrade sourcing, and synchronized lifecycle logging across `Eng2` and `FM`.

---

## Who is involved?
* **`Own` (Owner / Facility Manager):** Scans QR codes on installed products, consults manufacturer spare-part/upgrade offerings, performs/oversees maintenance, and records lifecycle changes.
* **`PM` (Product Manufacturer):** Supplies compatible spare parts, upgrade options, and updated DPP references when parts are ordered.
* **`FM` (Facility Management Tool / DBL):** Hosts the building's **Product Digital Twin**, tracks asset maintenance history, and archives validated operational records.
* **`Eng1` & `Eng2` (DPP Info Systems):** Provide inherited model maintenance guidelines (`Eng1`) and store item-level (`sGTIN`) maintenance, repair, and upgrade events (`Eng2`).
* **`Cat` (Product Catalog System):** Exposes manufacturer offerings for compatible spare parts, upgrades, and service manuals.
* **`ERP` (ERP / Procurement System):** Handles spare-part or upgrade orders when replacement components are needed.

*(All 7 UMB stakeholders and 11 tools are declared in the diagram to keep every phase visually aligned.)*

---

## Step-by-Step Flow
1. **Scan QR Code & Access DPP *(Blue)*:** `Own` scans the QR code on an installed product, locates the asset in `FM` (DBL), and fetches the authenticated item DPP (`Eng2`) along with inherited maintenance baseline data (`Eng1`).
2. **Check Spare Parts & Upgrades *(Amber)*:** `Own` follows the DPP link to `Cat` to check manufacturer offerings for compatible spare parts, upgrades, and manuals *(and optionally orders parts from `PM` via `ERP`)*.
3. **Record Maintenance & Changes *(Emerald Green)*:** `Own` records every maintenance action, repair, or part replacement in both the item DPP (`Eng2`) and the Asset Record (`FM` / DBL).
4. **Validate & Archive *(Indigo)*:** `Own` validates information delivery and verifies synchronization between `FM` (DBL) and `Eng2` for long-term persistence (`EN 18221`).

---

## Standards Used
* **CIRPASS-2 D4.1** (Decentralized DPP lifecycle updates & DBL integration)
* **CEN/CLC EN 18222** (APIs for DPP lifecycle management & searchability)
* **CEN/CLC EN 18223** (System interoperability between `FM`, `Cat`, and DPP systems)
* **CEN/CLC EN 18221** (Data storage, archiving & long-term persistence)
* **CEN/CLC EN 18239** (Access rights management, security & business confidentiality)

---

## Input → Output
* **Input:** Consolidated DBL Asset Model in `FM` (S7); active Owner access rights & `sGTIN` positions in `Eng2`.
* **Output:**
  * `sGTIN` DPP (`Eng2`) enriched with full maintenance, repair & upgrade history.
  * Building Digital Twin (`FM` / DBL) kept synchronized and archived for the long term.
  * **Ready for End-of-Life & Reuse Assessment (S9).**
