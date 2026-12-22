# Understanding the DPP - Phase 2: Product Production

## The Big Picture
Once the digital "recipe" (the GTIN model) has been created in Phase 1, the factory can start manufacturing real physical products—like 500 windows or 10 custom concrete beams.

During the **Product Production Phase**, each batch and each individual item receives its own digital passport and a **physical QR code** printed on the product. Think of it as moving from the *car model brochure* to the *unique chassis number stamped on each car* leaving the factory.

## Step-by-Step: From Factory Line to QR Code

**1. Batch Production (For standard products made in series)**
When a factory produces standard items in series (e.g., a production run of bricks or paint), it first creates a **Batch Passport** linked to that specific manufacturing run (date, factory line, batch number).
- *Note for custom-made items:* A one-of-a-kind custom beam made for a single building skips this batch step and goes straight to Step 2.

**2. Individual Serial Number & Smart Inheritance (`sGTIN`)**
Next, each individual item gets its own unique serial number (combining the model's barcode `GTIN` + a unique `Serial Number` = **`sGTIN`**).
- **No useless copying:** The factory does *not* copy the entire 50-page technical file onto every single window. Instead, the item's passport simply points back to its Batch and its Model Recipe from Phase 1. All shared information (carbon footprint, technical specs, certificates) flows down automatically!

**3. Printing the QR Code (The Data Carrier)**
The manufacturer attaches a physical **QR code** (following European standards) directly onto the product or its label. When scanned with a smartphone or tablet on the construction site, this QR code instantly opens that exact item's Digital Product Passport.

**4. The European Registry Question (Pending EU Rules)**
Just like in Phase 1, Europe is still deciding whether its grand central Registry needs a "signpost" for every single batch and individual item produced, or only for the main product model (`GTIN`). If required by future EU regulations, the manufacturer's DPP server will automatically send those extra search keys to the EU Registry as well.

**5. Ready for the Construction Site**
The product is now built, digitally registered, and labeled with its QR code. It is ready to leave the factory and be scanned on the construction site, where the contractor will link *this exact product* to *the exact room or wall* where it gets installed.

*➔ Next step: Transporting the product and linking it to its exact location on the building site. (See Phase 3: Logistics & On-Site Installation).*
