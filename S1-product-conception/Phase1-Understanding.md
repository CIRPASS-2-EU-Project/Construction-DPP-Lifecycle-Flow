# Understanding the DPP - Phase 1: Product Conception

## The Big Picture
The Digital Product Passport (DPP) is a true "digital identity card" that follows a product throughout its entire lifecycle.

Before a physical product (like a window, a pump, or a concrete beam) is manufactured, it must be designed and defined digitally. This is the **Product Conception Phase**.

Think of it as writing the ultimate "recipe" or "blueprint" for a product. In the context of European regulations, this blueprint must contain environmental data, technical specifications, and manufacturer evidence.

## Step-by-Step: How the Digital Blueprint is Created

**1. The Starting Point (Off-the-shelf or Custom-made?)**
Everything starts with a manufacturing decision:
- Either the manufacturer creates a standard product for their catalog (e.g., a classic brick).
- Or an architect (the Designer) has a very specific need for a particular construction site (e.g., a custom beam for a bridge). The architect sends their general requirement, and the manufacturer designs an exact solution.

**2. The European "Dictionary" (The rules of the game)**
Before creating the passport, the manufacturer must know what Europe requires. Either manually or automatically via their IT system, they query a central dictionary: *"What information must I obligatorily provide for a window?"* The dictionary replies: *"I need its thermal insulation, its carbon footprint, and proof that it is lead-free."*

**3. The Identity & Catalog (The product's model number)**
The manufacturer assigns a globally unique identifier to this model: this is the **GTIN** (the equivalent of a barcode).
- If this model is drastically improved next year, it will need a new GTIN (a brand-new passport). If it is only a minor modification, it keeps the same identifier and updates the existing passport.
- Standard products are then published in a **public catalog** for anyone to see, whereas custom-made products stay in a **private internal system**.

**4. Assembling the File (Data compilation)**
The manufacturer's IT system (often called MDM — Master Data Management) gathers all the information scattered across the company: technical specs, carbon footprints, supplier proofs, and ISO certificates. It assembles all of this into a universal computing format (`JSON-LD`) that any computer in the world can read.

**5. Official Registration & QR Web Link**
The file is automatically checked, validated, and securely stored on the manufacturer's DPP server. In return, the system generates the official **web address (URI)** that will later power the product's QR code. Finally, the DPP server sends a "signpost" (a search key) to the grand European Registry. Thus, Europe does not store all the heavy data, but it knows exactly which server to look in.

*➔ Next step: Once the digital recipe is officially saved, the factory can start building real physical items and printing their QR codes. (See Phase 2: Product Production).*
