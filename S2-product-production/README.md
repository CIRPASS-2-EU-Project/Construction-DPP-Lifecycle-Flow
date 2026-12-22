# DPP - Product Production Phase (S2)

**Sequence diagram:** [`S2-product-production.md`](S2-product-production.md) | **Plain-language guide:** [`Phase2-Understanding.md`](Phase2-Understanding.md) | [Back to overview](../README.md)

## What happens in this phase?
Once the product model (`GTIN`) is ready in S1, the **Product Manufacturer (`PM`)** produces real physical items, links them to the digital passport (`Eng2`), and prints a **QR Code** on each product so it can be scanned on the construction site.

---

## Key Idea: Smart Data Inheritance
Serialized items do **not** copy all the technical specs from the product model.  
Instead, `Eng2` links each **Batch** and **Individual Item (`sGTIN`)** back to the parent **GTIN model (`Eng1`)**. All shared product data is inherited automatically.

## Two Pathways: Standard vs. Custom-Made
* **Standard Product:** Model (`GTIN`) → **Batch** (`/10/{Batch}`) → **Item** (`/21/{SerialNumber}`).
* **Custom-Made Product:** Model (`GTIN`) → **Item directly** (`/21/{SerialNumber}` + `Project ID`), skipping the batch step.

---

## Who is involved?
* **`PM` (Product Manufacturer):** Sends batch/item production data and prints QR codes on products.
* **`Eng2` (DPP Info System - Batch & sGTIN):** Stores batch and individual item passports, and links them to `Eng1`.
* **`Eng1` (DPP Info System - GTIN Level):** Holds the parent product model created in S1.
* **`EU` (EU DPP Registry):** Optionally records Batch/`sGTIN` search keys (depending on final EU rules).
* **`Cont` (Contractor):** Next actor in line, who will scan the QR code on site.

*(All 7 UMB stakeholders and 11 tools are shown in the diagram to keep all phases visually aligned.)*

---

## Step-by-Step Flow
1. **Batch Creation *(Amber — Standard products only)*:** `PM` sends the batch data (`/01/{GTIN}/10/{Batch}`) to `Eng2`, which links it to the GTIN model in `Eng1`.
2. **Item Creation & QR Labeling *(Blue)*:** `PM` puts a physical QR Code (`EN 18220`) on each item and registers its unique `sGTIN` (`/01/{GTIN}/21/{SerialNumber}`) in `Eng2` (linked to the Batch, or directly to `Project ID` if custom-made). `Eng2` validates and confirms.
3. **EU Registry Gate *(Indigo — Optional)*:** If required by EU regulation, `Eng2` sends the Batch/`sGTIN` search keys to `EU`.
4. **Handoff to Site:** The physical product (`sGTIN`) is ready for the **Contractor (`Cont`)** to scan on site and link to a building location (`GLN`).

---

## Standards Used
* **CIRPASS-2 D4.1** (Semantic inheritance across `GTIN` → `Batch` → `sGTIN`)
* **CEN/CLC EN 18219 & EN 18220** (Unique IDs, QR Code Data Carriers, GS1 Digital Link URI)

---

## Input → Output
* **Input:** Validated GTIN passport anchored in `Eng1` (from S1).
* **Output:**
  * Batch passport saved in `Eng2` (for standard products).
  * Serialized item passport (`sGTIN`) saved in `Eng2`.
  * Physical product labeled with a scannable **QR Code (`EN 18220`)**.
  * **Ready for On-Site Coupling (`sGTIN` Product ID ↔ `GLN` Building Location).**
