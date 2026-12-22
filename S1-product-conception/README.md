# DPP - Product Conception Phase (S1)

**Sequence diagram:** [`S1-product-conception.md`](S1-product-conception.md) | **Plain-language guide:** [`Phase1-Understanding.md`](Phase1-Understanding.md) | [Back to overview](../README.md)

## What happens in this phase?
Before manufacturing begins, the **Product Manufacturer (`PM`)** creates the product's digital identity (**GTIN level**).  
The goal is to collect the right product data, validate it, save it in the DPP system (`Eng1`), and register its public search keys in the EU Registry (`EU`).

---

## Two Pathways: Standard vs. Custom-Made
* **Standard Product (Make-to-Stock):** Built for the general market. Gets a standard `GTIN` and is published in the public catalog.
* **Custom-Made Product (Make-to-Order):** Requested by a **Designer (`Des`)** for a specific building project (`GMN`). Gets a project-linked `GTIN` and stays private.

---

## Who is involved?
* **`PM` (Product Manufacturer):** Leads the conception and submits product data.
* **`Des` (Designer):** Sends project requirements (`GMN`) for custom-made products.
* **`DD` (Data Dictionary):** Provides official product property templates (`ETIM` / `bSDD`).
* **`MDM` (Master Data Management):** Syncs templates and compiles the product data into a single `JSON-LD` file.
* **`Cat` (Product Catalog):** Stores public datasheets (Standard) or private records (Custom-Made).
* **`Eng1` (DPP Info System - GTIN Level):** Validates and stores the product model passport, and creates the QR link.
* **`EU` (EU DPP Registry):** Stores search keys and links only (not the full product data).

*(All 7 UMB stakeholders and 11 tools are shown in the diagram to keep all phases visually aligned.)*

---

## Step-by-Step Flow
1. **Trigger *(Violet)*:** `PM` starts a new market product, or accepts a custom request (`GMN`) from `Des`.
2. **Get Templates *(Blue)*:** `PM` (manually) or `MDM` (via API) pulls the required product properties from `DD`.
3. **GTIN & Versioning *(Amber)*:** `PM` decides whether to create a **new GTIN** (new product, major change, or custom-made) or **keep the existing GTIN** (minor update).
4. **Update Catalog *(Grey)*:** `PM` publishes standard products publicly or saves custom products privately in `Cat`.
5. **Compile Data *(Green)*:** `MDM` gathers `GMN`, `GTIN`, `ETIM/bSDD` specs, and supplier `GLN` into one governed `JSON-LD` file.
6. **Validate & Register *(Indigo)*:** `Eng1` checks the file (`SHACL`), saves the GTIN passport, sends the **QR Link (`Data Carrier URI`)** back to `PM`, and registers the metadata keys in `EU`.

---

## Standards Used
* **CIRPASS-2 D4.1** (Decentralized DPP architecture, `AAS/RDF` `JSON-LD`)
* **CEN/CLC EN 18219 & EN 18220** (GS1 Digital Link URI identifiers & Data Carriers)
* **ETIM / bSDD** & **GS1 Rules** (Semantic properties & GTIN versioning)

---

## Input → Output
* **Input:** Product definition is available in `DD`.
* **Output:**
  * GTIN passport is validated and saved in `Eng1`.
  * `PM` has the official **QR Link (`Data Carrier URI`)**.
  * Search metadata is registered in `EU`.
  * **Ready for Product Production (S2).**
