# Release Notes

## Version 1.23.11.0 - Date 20/12/2023

### New Features

#### POS → Payment → E-Receipt

- **NewPaymentUserControl:** Added functionality to send the receipt via email to a registered contact with an email.
- **MainPosForm:** Checking the new parameter StoreSetup PosEReceiptEnabled to enable the new functionality.
- **EpsonFiscalPrinterIntelligent & EpsonFiscalPrinterIntelligentRT:** Added validations for the e-Receipt.

### New Form

#### BO → Catalog → Optical Products

**Description:**
The Optical Products Form allows users to efficiently retrieve information about Frames, Contact Lenses, Pre-assembled Glasses, Accessories, and Ophthalmic Lenses.

1. **Product Search and Display:**
   - Added functionality for searching and displaying product details.
   - Barcode, product ID, or product code can be entered for quick lookup.

2. **Product Selector:**
   - Introduced 5 buttons for quick access to major product categories (Frames, Contact Lenses, Pre-assembled Glasses, Accessories, Ophthalmic Lenses).
   - Each button opens a specific selector for the chosen product type.

3. **Product Details:**
   - In the middle of the form, all characteristics of the selected product are displayed based on its type.
   - For contact lenses, variations are also presented.

4. **Grids for Sales, Orders, and Movements:**
   - Added 3 grid controls to display information about sales, orders, and movements of the selected product.
   - Information is updated in real-time based on the selected product.

## Version 1.23.10.3 - Date 07/12/2023

### New Form

#### BO → Catalog → Optical Products

**Description:**
The Optical Products Form allows users to efficiently retrieve information about Frames, Contact Lenses, Pre-assembled Glasses, Accessories, and Ophthalmic Lenses.

1. **Product Search and Display:**
   - Added functionality for searching and displaying product details.
   - Barcode, product ID, or product code can be entered for quick lookup.

2. **Product Selector:**
   - Introduced 5 buttons for quick access to major product categories (Frames, Contact Lenses, Pre-assembled Glasses, Accessories, Ophthalmic Lenses).
   - Each button opens a specific selector for the chosen product type.

3. **Product Details:**
   - In the middle of the form, all characteristics of the selected product are displayed based on its type.
   - For contact lenses, variations are also presented.

4. **Grids for Sales, Orders, and Movements:**
   - Added 3 grid controls to display information about sales, orders, and movements of the selected product.
   - Information is updated in real-time based on the selected product.

### Changes

#### POS
- **ApplyNxMEffects:** Renamed to Promo N x M.

#### BO
- **Facit - FACIT - Error Credit Note for BUONO REGALO + Resources → 'Voucher manuale':** Resolved error of credit note for Gift Voucher.
- **BuyerPlan:** Blocking editing as certified (from the list).
