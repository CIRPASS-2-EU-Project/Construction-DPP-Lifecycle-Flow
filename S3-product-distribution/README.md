# DPP - Product Distribution & Delivery Phase (S3)

**Sequence diagram:** [`S3-product-distribution.md`](S3-product-distribution.md) | **Plain-language guide:** [`Phase3-Understanding.md`](Phase3-Understanding.md) | [Back to overview](../README.md)

## What happens in this phase?
Once products are designed (S1) and manufactured with a QR code (S2), they are **ordered, shipped, verified, and delivered** to the construction site.  
This phase connects catalogs, electronic ordering (**Peppol EDI**), optional **Distributor (`DS`)** warehousing (for Make-to-Stock items), and final delivery verification by the **Contractor (`Cont`)**—including starting the product warranty.

---

## One Unified Flow (+ Make-to-Stock Handling)
Instead of splitting the workflow in two, S3 follows **one continuous supply chain flow**.  
When a product is **Make-to-Stock** (sold off-the-shelf through a Distributor), two additional handling blocks apply:
1. The Distributor syncs the latest GTIN passport and publishes its own catalog & price list.
2. On warehouse receipt, the Distributor scans the QR codes to update status to `"Delivered to Store"`, verifies order conformity, and logs stock in `IMS`.

*(If an ordered item is not yet manufactured in stock, Order Confirmation triggers S1 GTIN anchoring & S2 `sGTIN` production before dispatch.)*

---

## Who is involved?
* **`PM` (Product Manufacturer):** Confirms orders, prepares delivery notes (`DESADV` with `sGTIN` lists), ships goods, and issues invoices.
* **`DS` (Distributor / Supplier):** Browses catalogs, places orders, publishes distributor offerings, and (in Make-to-Stock) receives/stocks verified items.
* **`Cont` (Contractor):** Checks product fit/LCA, receives goods on site, verifies QR codes, and activates the warranty start date.
* **`Cat` (Product Catalog System):** Shares public datasheets and stores distributor offerings.
* **`Eng1` & `Eng2` (DPP Info Systems):** Provide private authenticated DPP data (`Eng1` via Business Wallet) and track `sGTIN` delivery status & conformity (`Eng2`).
* **`MDM` (Master Data Management):** Provides reference product data and LCA/fit verification.
* **`ERP` (ERP / Procurement System):** Exchanges standardized **Peppol BIS** EDI messages (`Order`, `Order-Confirmation`, `DESADV`, `E-Invoice`).
* **`IMS` (Inventory Management System):** Tracks verified `sGTIN` stock in the Distributor's warehouse (Make-to-Stock).
* **`Track` (Installation Tracking System):** Logs site deliveries and product verification for the Contractor.

*(All 7 UMB stakeholders and 11 tools are declared in the diagram to keep every phase visually aligned.)*

---

## Step-by-Step Flow
1. **Catalog, Config & DPP Retrieval *(Blue)*:** `DS` fetches public catalog info (`Cat`) and, if needed, private DPP data from `Eng1` using a **Business Wallet** (`AUTH`). `Cont` checks reference data and product fit (`MDM`).
2. **Ordering, EDI & Distributor Offering *(Amber)*:** `DS` sends a `BIS Order` via `ERP` and receives a `BIS Order-Confirmation` from `PM`. *(If Make-to-Stock: `DS` pulls the latest DPP from `Eng1` and publishes its own catalog & price list in `Cat`.)*
3. **Dispatch & Distributor Receipt *(Emerald Green)*:** `PM` issues the `BIS DESADV` (listing `sGTIN`s and warranty start date) and `BIS E-Invoice` via `ERP`. *(If Make-to-Stock: `PM` ships goods to `DS`; `DS` scans the QR codes, sets `sGTIN` status to `"Delivered to Store"` in `Eng2`, checks conformity against `Eng1`, and updates stock in `IMS`.)*
4. **Site Delivery & Warranty Activation *(Indigo)*:** Goods arrive at the construction site (direct or via `DS`). `Cont` scans the QR code via `Track`, which updates `sGTIN` status in `Eng2` to `"Delivered to Site"` with the **Warranty Start Date**, and confirms receipt to `PM`.

---

## Standards Used
* **CIRPASS-2 D4.1** (Decentralized DPP architecture & GTIN/sGTIN conformity links)
* **CEN/CLC EN 18216** (Data exchange protocols — Peppol BIS EDI)
* **CEN/CLC EN 18220** (QR Code Data Carriers scanned on receipt)
* **CEN/CLC EN 18222 & EN 18223** (APIs & system interoperability)
* **CEN/CLC EN 18239 & EN 18246** (Access rights, Business Wallet authentication & data integrity)

---

## Input → Output
* **Input:** GTIN model anchored in `Eng1` (S1) and serialized `sGTIN` items with QR codes in `Eng2` (S2, or triggered on order).
* **Output:**
  * `BIS Order`, `Order-Confirmation`, `DESADV` & `E-Invoice` exchanged (`ERP`).
  * *(If Make-to-Stock)*: Distributor catalog & `IMS` stock updated; `sGTIN` marked `"Delivered to Store"`.
  * Physical items delivered to site, logged in `Track`, and marked `"Delivered to Site"` with **Warranty Start Date** in `Eng2`.
  * **Ready for On-Site Installation & `sGTIN / GLN` Spatial Coupling (S6).**
