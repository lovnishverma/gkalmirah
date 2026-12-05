# Automated Order PDF Generation and Email Delivery Workflow

This document details the exact, verified implementation of **G.K. Almirah's** post-order PDF invoice generation, styling, email attachment, SMTP transport, and customer access workflow.

---

## 1. End-to-End Architecture

G.K. Almirah combines **WooCommerce**, **PDF Invoices & Packing Slips for WooCommerce (`v5.16.3`, DOMPDF)**, **database-persisted sequential invoice numbering**, **custom theme CSS/font hooks (`functions.php`)**, and **authenticated SSL PHPMailer SMTP delivery** to ensure every confirmed order receives a branded, readable A4 PDF invoice automatically.

```mermaid
flowchart TD
    A[Customer Places Order via Checkout / CartFlows] --> B[Custom Checkout Validation: 10-digit Phone & WhatsApp, 6-digit PIN]
    B --> C[Order Created with _billing_whatsapp Meta & Guest-to-Account Email Link]
    C --> D{Payment / Order Status Event}
    D -->|Order Paid / Confirmed: Processing| E1[Customer Processing Order Email]
    D -->|Order Placed: Admin Alert| E2[Admin New Order Email]
    D -->|Order Fulfilled: Completed| E3[Customer Completed Order Email]
    D -->|Manual Resend: Customer Invoice| E4[Customer Invoice Email]

    E1 & E2 & E3 & E4 --> F[woocommerce_email_attachments Hook Triggered]
    F --> G[Assign Sequential Invoice # GK/INV/XXXX in wp_wcpdf_invoice_number]
    G --> H[Apply Custom Theme Hooks: wpo_wcpdf_custom_styles & font_subsetting=0]
    H --> I[DOMPDF Renders A4 PDF Invoice from Live Order Data]
    I --> J[Attach PDF to Outgoing WooCommerce Email]
    J --> K[PHPMailer SSL SMTP Port 465 Dispatch]
    K --> L[Customer & Admin Receive Email with PDF Attachment]
    I --> M[Logged-in Customer Downloads PDF Anytime via My Account -> Orders]
```

---

## 2. Detailed Event & Trigger Breakdown

### What Triggers PDF Generation?
Database order metadata (`_wcpdf_invoice_creation_trigger = 'email_attachment'`) and plugin hook inspection (`Main::attach_document_to_email()` on `woocommerce_email_attachments` at priority `99`) confirm that PDF generation is **event-driven at email dispatch time**—not pre-rendered on checkout form submission alone.

Specifically, the invoice is configured (`wpo_wcpdf_documents_settings_invoice`) to attach automatically to **four WooCommerce email events**:

1. **`customer_processing_order`** — Sent automatically to the customer when an order enters *Processing* (e.g., after online payment confirmation or confirmed COD placement).
2. **`customer_completed_order`** — Sent automatically to the customer when an order is marked *Completed*.
3. **`new_order`** — Sent automatically to the store administrator (`contact@gkalmirah.com`) when a new order arrives.
4. **`customer_invoice`** — Sent to the customer when an invoice email is triggered manually from WooCommerce Admin.

### Invoice Numbering & Persistence
- **Format:** `GK/INV/` prefix with 4-digit zero-padded numbering (e.g., `GK/INV/0001`, `GK/INV/0005`, `GK/INV/0006`).
- **Storage:** Sequential numbers are persisted in the dedicated `wp_wcpdf_invoice_number` database table alongside order meta (`_wcpdf_invoice_number`, `_wcpdf_invoice_date`, `_wcpdf_invoice_creation_trigger`).
- **Packing Slips:** Also enabled (`wpo_wcpdf_documents_settings_packing-slip`) for internal fulfillment and dispatch teams.

---

## 3. Dynamic PDF Content & Custom Theme Formatting

### Information Included in Each Generated Invoice
Rendered dynamically from the `WC_Order` object on **A4 paper** (`wpo_wcpdf_settings_general`):
- **Header & Brand Identity:** G.K. Almirah logo (`2.5cm` height), shop name (`G.K. ALMIRAH`), factory/showroom address in Saurikh, Kannauj (UP - `209728`), support phone/WhatsApp (`+91 96820 21084`), support email, website URL, and **GSTIN / State code** (`extra_1`).
- **Customer & Order Metadata:** Billing address, shipping address (`always` displayed), billing email, billing phone, formatted invoice number (`GK/INV/XXXX`), order number, order date, and payment method.
- **Line Items & Totals:** Itemized products, SKUs/weights/variation metadata (when present), quantities, line prices, subtotal, shipping, and grand total.
- **Footer:** Brand durability/warranty statement and support contact number.

### Custom Theme Enhancements (`functions.php`)
Default DOMPDF templates frequently suffer from missing Indian Rupee (`₹`) glyphs or inconsistent spacing when font subsetting is enabled. Two custom hooks in `gkalmirah-theme/functions.php` resolve this:
- `wpo_wcpdf_custom_styles` (`gk_pdf_custom_styles`, priority `999`): Enforces `'DejaVu Sans'` typography across document elements, applies `#1b1b1b` dark table headers with white text, tightens `order-data-addresses` and `order-details` cell spacing, and explicitly binds `.wcpdf-currency-symbol` to `'DejaVu Sans', 'Currencies'`.
- `wpo_wcpdf_general_settings` filter: Forces `$settings['font_subsetting'] = 0` so full font glyphs embed cleanly.

---

## 4. Automated Email Delivery & Custom SMTP Pipeline

### Standard WooCommerce Email Layer vs. Custom Theme Layer
- **Standard WooCommerce Emails:** Order lifecycle emails (`New order`, `Processing order`, `Completed order`, `Customer invoice`) use WooCommerce's email templates and recipient settings.
- **Custom PHPMailer SSL SMTP Transport (`functions.php`):**
  - Overrides `wp_mail_from`, `wp_mail_from_name` (`G.K. Almirah`), and `phpmailer_init` (priority `999`) to route all WordPress and WooCommerce mail (including PDF-attached invoices, wishlist emails, and admin lead alerts) over authenticated **SSL SMTP on port `465`** with a `20s` timeout and credentials isolated via `wp-config.php` constants (`GK_SMTP_*`).
- **WhatsApp Number Injection (`inc/wc-hooks.php`):**
  - Hooks `woocommerce_email_customer_details_fields` (`gk_add_whatsapp_to_emails`) to include the customer's custom **WhatsApp Number** inside WooCommerce order notification emails.

---

## 5. Website Download Access & Storage Hygiene

- **My Account Downloads:** `my_account_buttons` is set to `'available'`, which hooks `woocommerce_my_account_my_orders_actions` in `Frontend.php` to display an **Invoice** download button on **My Account → Orders** whenever an invoice exists for the order. Access is restricted to authenticated owners (`document_link_access_type = 'logged_in'`).
- **Guest-to-Account Continuity (`inc/wc-hooks.php`):** Even if a shopper checks out as a guest, custom hooks (`gk_link_order_if_user_exists`, `gk_link_past_orders_to_user`, `gk_link_orders_on_login`) automatically bind orders matching their billing email to their account on checkout, registration, or login—making past orders and PDF invoices accessible in **My Account → Orders**.
- **Thank You Page Setting (Flagged for Verification):** The database option `wpo_wcpdf_documents_settings_invoice` includes `thank_you_page = 1`, though the active free plugin `Frontend.php` renders download links via My Account actions and the `[wcpdf_download_invoice]` shortcode rather than an automatic `woocommerce_thankyou` hook.
- **Automated Temp Cleanup:** `enable_cleanup = 1` (`cleanup_days = 7`) purges temporary generated PDF files from disk after 7 days while keeping order invoice metadata intact for on-demand regeneration.
