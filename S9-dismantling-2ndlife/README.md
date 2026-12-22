# DPP - Dismantling & 2nd Life Phase (S9)

**Sequence diagram:** [`S9-dismantling-2ndlife.md`](S9-dismantling-2ndlife.md) | **Plain-language guide:** [`Phase9-Understanding.md`](Phase9-Understanding.md) | [Back to overview](../README.md)

## What happens in this phase?
When a building is renovated or reaches end-of-life, products do not simply become anonymous waste.  
In **Dismantling & 2nd Life (S9)**, **2nd Life Stakeholders (`2LS`)** (deconstruction operators, waste managers, PROs, and reuse/requalification specialists) use existing asset records and DPPs to **audit materials, sort contaminated vs. recyclable vs. reusable items, requalify reusable products, and issue a brand-new 2nd-Life DPP** before placing them back on the market.

---

## One Unified Circular Flow
All dismantled products follow **one unified end-of-life and circularity flow**: pre-demolition audit, safety and substance checking, selective sorting (treatment, recycling, or careful dismantling), and—for reused/remanufactured items—new DPP issuance (`Eng1` / `Eng2`) and registration in the EU Registry (`EU`).

---

## Who is involved?
* **`2LS` (2nd Life Stake Holders — Deconstruction, Waste Managers, PRO, Reuse Specialists):** Runs pre-demolition audits, checks restricted substances, sorts materials, carefully dismantles reusable items, performs remanufacturing/requalification, and provides data for the new DPP.
* **`Own` & `Cont` (Owners & Contractors):** Support site organization, handover of operational logbooks, and safe deconstruction coordination.
* **`PM` (Responsible Economic Operator — Manufacturer / Owner / PRO / Reuse Actor):** Places the requalified/reused product back on the market with updated compliance responsibility.
* **`DPPS` (DPP Service):** Orchestrates new 2nd-Life DPP issuance across `Eng1`, `Eng2`, and `EU`.
* **`Auth` & `FM` (PIM & Facility Management / DBL):** Provide asset lists, demolition safety data, maintenance/condition history, and linked DPP URIs.
* **`Eng1` & `Eng2` (DPP Info Systems):** Supply original lifecycle & substance records, then anchor the **new 2nd-Life DPP** (`model / batch / item`).
* **`EU` (EU DPP Registry):** Registers the new **`DPPID / PRODUCT ID`** metadata keys and URI.

*(All 7 UMB stakeholders and 11 tools are declared in the diagram to keep every phase visually aligned.)*

---

## Step-by-Step Flow
1. **Dismantling — Audit, Safety & Selective Sorting *(Emerald Green)*:** `2LS` fetches the Asset List and DPP links from `Auth` (PIM) and `FM` (DBL) for a pre-demolition audit and safety assessment, and checks restricted substances in `Eng2`/`Eng1`.
   - *Contaminated items* → dedicated treatment channel (checked via DPP).
   - *Clean non-reusable items* → recycling channel (DPP shared with PRO / waste manager for acceptance).
   - *Reusable items* → carefully dismantled after collecting reuse operators' interest.
2. **2nd Life — Collect History & Requalify *(Blue)*:** The reuse requalification specialist (`2LS`) retrieves maintenance, operation, and condition history from `FM` and `Eng2`, performs remanufacturing/requalification, and provides updated technical/performance data to `DPPS` & `PM`.
3. **New DPP Issuance & EU Registration *(Violet)*:** The responsible economic operator (`PM` / `2LS`) via `DPPS` issues a **new DPP (`model / batch / item`)** in `Eng1` & `Eng2` (with new unique IDs & QR code) and registers the new **`DPPID / PRODUCT ID`** in `EU`.

---

## Standards Used
* **CIRPASS-2 D4.1** (Circular DPP lifecycle & re-issuance architecture)
* **CEN/CLC EN 18216, EN 18219 & EN 18220** (Exchange protocols, new unique IDs & QR Data Carriers)
* **CEN/CLC EN 18222 & EN 18223** (APIs, searchability & system interoperability)
* **CEN/CLC EN 18221, EN 18239 & EN 18246** (Persistence, access rights & integrity of requalified data)

---

## Input → Output
* **Input:** Complete operational, maintenance & condition history in `FM` (DBL) and `Eng2` (S8).
* **Output:**
  * Safe sorting & documented acceptance across treatment, recycling, and reuse channels.
  * Requalified product with updated technical, performance & traceability data.
  * **New 2nd-Life DPP (`model / batch / item`)** anchored in `Eng1` / `Eng2` and **`DPPID / PRODUCT ID`** registered in `EU` — **re-entering the market cycle (S3 / S4).**
