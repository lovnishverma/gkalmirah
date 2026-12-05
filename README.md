# G.K. Almirah — Enterprise E-Commerce & Custom Automation Platform

![WordPress](https://img.shields.io/badge/WordPress-6.x-21759B?style=for-the-badge&logo=wordpress&logoColor=white)
![WooCommerce](https://img.shields.io/badge/WooCommerce-HPOS%20Enabled-96588A?style=for-the-badge&logo=woocommerce&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.2%2B-777BB4?style=for-the-badge&logo=php&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B%20%2F%20AJAX-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![DOMPDF](https://img.shields.io/badge/PDF%20Engine-DOMPDF%20%2B%20SMTP-D32F2F?style=for-the-badge)
![WebRTC AR](https://img.shields.io/badge/Spatial%20AR-WebRTC%20%2B%20GLB%2FUSDZ-B69A64?style=for-the-badge)

---

## 1. Project Introduction

**G.K. Almirah** is a production e-commerce web application engineered for an established Indian steel wardrobe, locker, and modular storage manufacturer based in Saurikh, Kannauj, Uttar Pradesh.

Beyond standard storefront and catalog setup, this project implements **custom business workflows, automated post-order PDF invoice generation and email attachment delivery, authenticated SSL SMTP routing, guest-to-account order synchronization, live spatial AR room visualization, custom checkout validation, and integrated operations/lead management** inside a bespoke WordPress/WooCommerce architecture.

> **Protected Archive Notice:** To protect proprietary source code and commercial configuration, the full backup archive ([`UpdraftPlus Backup.zip`](./UpdraftPlus%20Backup.zip)) is stored in this repository via Git LFS as a **password-protected archive**, alongside public technical documentation.

---

## 2. Live Website

- **Production Storefront:** [https://gkalmirah.com/](https://gkalmirah.com/)
- **Key Public Routes:**
  - Product Catalogue: [https://gkalmirah.com/shop/](https://gkalmirah.com/shop/)
  - Live Order Tracking Portal: [https://gkalmirah.com/track-order/](https://gkalmirah.com/track-order/)
  - Room Visualizer (Live AR): [https://gkalmirah.com/room-visualizer/](https://gkalmirah.com/room-visualizer/)
  - Warranty Activation: [https://gkalmirah.com/activate-warranty/](https://gkalmirah.com/activate-warranty/)
  - Distributorship Enquiry: [https://gkalmirah.com/become-a-distributor/](https://gkalmirah.com/become-a-distributor/)

---

## 3. Project Overview

While WordPress and WooCommerce provide the foundational CMS and commerce engine, **G.K. Almirah** relies heavily on custom application development inside a dedicated child theme (`gkalmirah-theme`), custom WooCommerce template overrides, a defensive must-use plugin (`gk-plugin-guard.php`), and modular PHP/JavaScript workflows.

| Layer | Standard Platform / Plugin Foundation | Custom Engineering Developed for G.K. Almirah |
| :--- | :--- | :--- |
| **Storefront & UX** | Astra parent theme & WooCommerce catalog | Custom child theme templates, dual-image "View Inside" hover/tap cards, dynamic color swatches, live SKU/category AJAX search, `localStorage` wishlist + HTML emailer |
| **Checkout & Payments** | WooCommerce checkout, CartFlows, Razorpay & COD plugins | Dedicated `_billing_whatsapp` field, 10-digit mobile/WhatsApp & 6-digit Indian PIN code validation, CartFlows `address_2` optionality filters, Kannauj (`2097xx`) free-delivery label logic, direct "Buy Now" redirect |
| **Post-Order PDF & Email** | WooCommerce transactional emails & PDF Invoices & Packing Slips (DOMPDF engine) | Custom DOMPDF CSS & `font_subsetting = 0` for Indian Rupee (`₹`) glyph rendering, sequential `GK/INV/XXXX` invoicing, authenticated SSL PHPMailer SMTP transport, WhatsApp number injection into order emails |
| **Customer Continuity** | WooCommerce My Account & Orders | Auto-linking guest orders to accounts on checkout, registration, and login; custom 4-stage factory/delivery Track Order portal |
| **Spatial Visualization** | Standard WordPress pages | Custom WebRTC live camera AR Room Visualizer with `1:1` scaling, 6 ft human guide, `.glb`/`.usdz` 3D model metadata, and transient-cached catalog feeds |
| **Operations & SEO** | WordPress CPT system | 7 Custom Post Types (warranties with file uploads, distributors, careers/jobs, contact leads, wishlist leads, reward trips), anti-bot honeypot protection, JSON-LD schema suite |

Detailed documentation is available in [`docs/`](./docs/):
- [Project Overview](./docs/project-overview.md)
- [Feature Catalog](./docs/features.md)
- [Technical Implementation](./docs/technical-implementation.md)
- [Automated Order PDF & Email Workflow](./docs/order-pdf-workflow.md)
- [Development Notes & Verification](./docs/development-notes.md)
- [UpdraftPlus Restore & Import Guide](./docs/updraftplus-restore-guide.md)

---

## 4. My Role and Contribution

- **Confirmed Role:** **Project Developer** | **Web Application Developer**

As the Project Developer and Web Application Developer, my responsibilities covered end-to-end engineering across backend WordPress/WooCommerce customization, frontend interactivity, automated document/email pipelines, database-backed admin tooling, and pre-launch technical audits:

- Architected and developed the custom `gkalmirah-theme` PHP module suite (`inc/*.php`) and WooCommerce template overrides (`woocommerce/`).
- Configured and extended the automated order-to-PDF invoice generation and SSL SMTP email delivery pipeline (`wpo_wcpdf_*` hooks + `phpmailer_init`).
- Implemented custom checkout fields, server-side Indian phone/WhatsApp/PIN validation, coupon abuse/re-apply safeguards, and guest-to-account order synchronization.
- Built custom AJAX endpoints (live search, mini-cart quantity/fragments, wishlist emailer, visualizer product feed, lead submissions) and vanilla JS frontend modules.
- Designed 7 Custom Post Types with custom admin columns, meta boxes, file upload handling, and store-manager dashboards (New Arrivals Manager, Hero Slider Admin, Promotional Pop-up Manager).
- Implemented JSON-LD structured data (`inc/schema.php`), transient caching with lifecycle invalidation, and defensive MU-plugin error protection (`gk-plugin-guard.php`).

---

## 5. Key Features

### Customer-Facing Features
- **Automated Order PDF Generation & Email Delivery:** Every confirmed order triggers dynamic A4 PDF tax invoice generation (`GK/INV/XXXX`) with GSTIN/brand details, attached automatically to order emails and downloadable from **My Account → Orders**.
- **Custom Checkout with WhatsApp & PIN Validation:** Captures and validates a dedicated WhatsApp number (`_billing_whatsapp`), 10-digit calling number, and 6-digit Indian PIN code; displays destination-aware delivery labels (`Free Delivery (Kannauj)` for `2097xx` PIN codes).
- **Self-Service Track Order Portal:** Customers verify orders via Order ID + Billing Email or Phone/WhatsApp to view a 4-stage fabrication & logistics timeline (`Order Confirmed` → `Factory CNC & QC` → `Dispatched / In Transit` → `Delivered & Installed`), itemized costs, and 1-click WhatsApp support.
- **Guest-to-Account Order Synchronization:** Automatically connects guest orders placed with a matching email address whenever a customer checks out, registers, or signs in.
- **Live AR & Room Spatial Visualizer:** WebRTC camera studio supporting front/rear camera switching, `1:1` scale reset, `6.0 ft` human height guide, drag/pinch positioning, snapshot capture, and `.glb`/`.usdz` 3D AR model fields.
- **Dual-Image "View Inside" Product Cards & Dynamic Swatches:** Crossfades exterior steel finishes with open interior layouts (shelves, lockers, drawers) and swaps variation imagery/pricing live.
- **No-Login `localStorage` Wishlist with HTML Email Export:** Shoppers save items without logging in and can email themselves a branded HTML wishlist summary.

### Business & Admin Features
- **7 Custom Post Type Workflows:** Dedicated admin pipelines for Warranty Activations (with Media Library invoice/card photo uploads), B2B Distributor Applications, Job Openings & Candidate Tracking, Contact Inquiries, Wishlist Leads, and Reward Trips.
- **Store Manager Tools:** 1-click AJAX "New Arrival" toggling in the WooCommerce Products table, Hero Slider Dashboard (up to 6 slides with LiteSpeed cache purge), and Frequency-Capped Promotional Pop-up Manager.
- **Coupon Safeguards:** Enforces first-time-buyer validation for `WELCOME*` coupons across both user ID and billing email, and prevents plugins from auto-reapplying coupons a shopper manually removed.

---

## 6. Automated PDF Generation and Email Delivery

**Business Value:** Eliminates manual invoice creation by store staff and ensures customers immediately receive a formatted, GSTIN-branded PDF invoice in their inbox and account dashboard after order confirmation.

### Customer Journey & Technical Workflow

1. **Order Placement & Validation:** At checkout, custom validation (`woocommerce_checkout_process`) verifies the customer's 10-digit phone, 10-digit WhatsApp number, and 6-digit PIN code. The WhatsApp number is saved to `_billing_whatsapp` order meta (`woocommerce_checkout_create_order`) and injected into WooCommerce emails via `woocommerce_email_customer_details_fields`.
2. **Event-Driven PDF Trigger (`email_attachment`):** When WooCommerce triggers an order lifecycle email—specifically **`customer_processing_order`** (order/payment confirmation), **`customer_completed_order`** (order completed), **`new_order`** (admin alert), or **`customer_invoice`** (manual resend)—the `woocommerce_email_attachments` filter invokes PDF generation.
3. **Sequential Invoice Numbering & DOMPDF Rendering:**
   - Assigns an incremental invoice number formatted as `GK/INV/0001` (4-digit zero-padded, stored in `wp_wcpdf_invoice_number` and order meta).
   - Dynamically populates A4 layout with the G.K. Almirah logo, Kannauj factory/showroom address, GSTIN & state code, billing & shipping addresses, order/payment metadata, itemized products, and totals.
   - Custom theme hooks (`wpo_wcpdf_custom_styles` and `wpo_wcpdf_general_settings` with `font_subsetting = 0`) enforce `DejaVu Sans` typography and dark `#1b1b1b` headers so Indian Rupee (`₹`) symbols and tabular layouts render cleanly in DOMPDF.
4. **Authenticated SSL SMTP Delivery:** All transactional emails and attached PDFs are dispatched through the theme's custom `phpmailer_init` SSL SMTP pipeline (Port `465`, TLS/SSL, `wp_mail_from` / `wp_mail_from_name`).
5. **Website Access & Storage Cleanup:** Logged-in customers can re-download their invoice anytime from **My Account → Orders** (`document_link_access_type = logged_in`), while temporary PDF files on disk are automatically purged after 7 days (`cleanup_days = 7`).

```mermaid
flowchart TD
    A[Customer Completes Checkout] --> B[Custom Validation: 10-Digit Phone/WhatsApp & 6-Digit PIN]
    B --> C[Order Saved with _billing_whatsapp & Account Email Link]
    C --> D{WooCommerce Order Email Triggered}
    D -->|Processing / Paid| E1[Customer Processing Order Email]
    D -->|Completed| E2[Customer Completed Order Email]
    D -->|New Order| E3[Admin Notification Email]
    D -->|Manual Resend| E4[Customer Invoice Email]

    E1 & E2 & E3 & E4 --> F[woocommerce_email_attachments Hook]
    F --> G[Assign Sequential Invoice # GK/INV/XXXX in wp_wcpdf_invoice_number]
    G --> H[Apply Custom Theme CSS & font_subsetting=0 for ₹ Glyph]
    H --> I[DOMPDF Generates A4 PDF Invoice from Live Order Data]
    I --> J[Attach PDF to Email & Inject WhatsApp Contact Field]
    J --> K[PHPMailer SSL SMTP Dispatch Port 465]
    K --> L[Customer Receives Email with PDF Invoice Attached]
    I --> M[Logged-in Customer Downloads PDF via My Account -> Orders]
```

> Full technical details: [`docs/order-pdf-workflow.md`](./docs/order-pdf-workflow.md)

---

## 7. Order Processing Workflow

**Business Value:** Bridges guest checkout behavior, Indian logistics communication (WhatsApp + PIN-based delivery), and self-service fabrication tracking to reduce "Where is my order?" support overhead.

```mermaid
flowchart LR
    A[Cart / Buy Now Fast-Track] --> B[Checkout + Coupon & Address Validation]
    B --> C{Existing Account Email?}
    C -->|Yes| D[Auto-Link Order to User ID on Checkout]
    C -->|No - Guest| E[Order Created as Guest]
    E --> F[Later Sign-Up or Login Matches Billing Email]
    F --> G[Retroactively Link Past Guest Orders to Account]
    D & G --> H[My Account -> Orders + PDF Invoice Download]
    C --> I[Self-Service Track Order Portal]
    I --> J[Verify Order ID + Email or Phone/WhatsApp]
    J --> K[4-Stage Timeline: Confirmed -> CNC & QC -> Dispatched -> Delivered]
```

---

## 8. Custom Business Logic

- **First-Order Coupon Enforcement & Removal Guard (`inc/wc-hooks.php`):** Prevents returning customers (checked by both `user_id` and `billing_email`) from redeeming `welcome*` or `_gk_first_order_only` coupons, and tracks manually removed coupons in `WC()->session` so auto-apply plugins cannot re-inject them against the customer's choice.
- **Kannauj Local Free Delivery Logic (`woocommerce_package_rates`):** Evaluates destination PIN codes against `/^2097\d{2}$/` to label free shipping as `Free Delivery (Kannauj)` locally and `Standard Doorstep Delivery` elsewhere.
- **Warranty Activation with Document Upload (`inc/form-handlers.php`):** Validates product serial numbers, dealer details, and customer info via AJAX, uploads invoice/warranty card scans safely via `media_handle_upload()`, stores records in `gk_warranty`, and dispatches admin notifications.
- **Wishlist Lead Capture & Branded HTML Mailer (`gk_handle_email_wishlist`):** Converts client-side `localStorage` wishlist IDs into an HTML product summary email sent to the shopper while recording a remarketing lead in `gk_wishlist_lead`.
- **Anti-Bot Form Protection:** Public AJAX forms (`warranty`, `distributor`, `contact`, `career`) validate a hidden honeypot field (`gk_website_url_hp`) alongside an interactive robot check token (`gk_verify_robot_submission()`).

---

## 9. Technical Architecture

- **Architecture Pattern:** Modular WordPress child theme (`gkalmirah-theme` extending Astra) + WooCommerce HPOS + Must-Use safety plugin (`gk-plugin-guard.php`).
- **Backend Organization:**
  - `functions.php` — Core theme setup, SMTP transport, DOMPDF hooks, Buy Now handler, transient-cached catalog/swatch helpers, page loader.
  - `inc/` — 12 focused PHP modules (`wc-hooks.php`, `form-handlers.php`, `ar-models.php`, `live-search.php`, `new-arrivals-manager.php`, `hero-slider-admin.php`, `popup-manager.php`, `rewards-experiences.php`, `schema.php`, `whatsapp.php`, `customizer.php`, `shop-fixes.php`).
  - `woocommerce/` — Custom overrides for shop archives, product cards, single product, variable swatches, quantity steppers, cart, mini-cart drawer, and checkout layout.
  - `page-*.php` — 12 purpose-built page templates (`track-order`, `room-visualizer`, `activate-warranty`, `become-distributor`, `bespoke`, `careers`, `office`, `rewards`, `wishlist`, `collections`, `about`, `contact`).
- **Frontend & Performance:**
  - Modular vanilla JavaScript (`gkalmirah.js`, `room-visualizer.js`, `wishlist.js`, `homepage-slider.js`, `almirah-loader.js`) with `filemtime()` cache busting.
  - WordPress Transient API caching (`12h` for Room Visualizer catalog & variation swatches, `6h` for homepage product queries) automatically invalidated on product updates.

> Deep-dive reference: [`docs/technical-implementation.md`](./docs/technical-implementation.md)

---

## 10. Technology Stack

| Category | Technologies & Tools |
| :--- | :--- |
| **Backend & CMS** | PHP 8.2+, WordPress 6.x, WooCommerce (HPOS), MySQL / MariaDB |
| **Theme & Frontend** | Custom Child Theme (`gkalmirah-theme` on Astra), HTML5, CSS3, Vanilla ES6+ JavaScript, AJAX (`admin-ajax.php`) |
| **Document & Mail Automation** | PDF Invoices & Packing Slips (`DOMPDF`), PHPMailer (SSL SMTP Port 465), WordPress `wp_mail` |
| **3D / Spatial AR** | WebRTC `getUserMedia` API, HTML5 Canvas Capture, Google `<model-viewer>`, `.glb` & `.usdz` 3D Assets |
| **Checkout & Ecosystem Plugins** | CartFlows, Razorpay WooCommerce, Power Coupons, Woo Cart Abandonment Recovery, LiteSpeed Cache, UpdraftPlus |
| **SEO & Reliability** | Custom JSON-LD Schema (`Organization`, `WebSite`, `Product`, `JobPosting`, `BreadcrumbList`), MU-Plugin Guard |

---

## 11. Screenshots

*(Captured from the live production website at `https://gkalmirah.com/`)*

### Homepage & Hero Showcase
![G.K. Almirah Homepage](./screenshots/homepage.png)

### Product Catalogue with Dimensions, Dual-View & Filters
![G.K. Almirah Product Catalogue](./screenshots/shop-catalogue.png)

### Self-Service Order Tracking Portal
![G.K. Almirah Track Order Portal](./screenshots/track-order.png)

### Live Spatial 1:1 Scale AR Room Visualizer
![G.K. Almirah Room Visualizer AR](./screenshots/room-visualizer-ar.png)

---

## 12. Development Challenges and Solutions

1. **DOMPDF Font & Rupee (`₹`) Symbol Rendering:** Resolved missing currency glyphs and cramped invoice table layouts by disabling font subsetting via `wpo_wcpdf_general_settings` and injecting `DejaVu Sans` + `#1b1b1b` header styles through `wpo_wcpdf_custom_styles`.
2. **CartFlows Field Override Conflicts:** Ensured optional Address Line 2 and custom WhatsApp/PIN validation remained intact across both standard WooCommerce and CartFlows using priority `9999` filters on both hook families.
3. **Guest Checkout Order Fragmentation:** Solved orphaned guest orders by automatically linking orders to matching user accounts across checkout, registration, and login events.
4. **Coupon Auto-Reapply Conflicts:** Prevented promotional coupon controllers from re-applying coupons manually removed by a customer by persisting removals in `WC()->session` and enforcing first-order checks across both account and email history.
5. **Visualizer Performance & Cache Staleness:** Eliminated unbounded product queries on Room Visualizer loads using 12-hour transients paired with automatic invalidation hooks on product create/update/trash.
6. **Dangling Plugin Crash Prevention:** Added `wp-content/mu-plugins/gk-plugin-guard.php` to strip missing plugin references from `active_plugins` at `muplugins_loaded` before WordPress triggers fatal errors.

> Additional verification notes: [`docs/development-notes.md`](./docs/development-notes.md)

---

## 13. Security and Confidentiality

- **Password-Protected Backup Only:** Plaintext PHP source files, `.env`, `wp-config.php`, API keys, and raw SQL database dumps are **excluded** from the Git working tree. The backup archive ([`UpdraftPlus Backup.zip`](./UpdraftPlus%20Backup.zip)) is encrypted with a password.
- **Application Security Practices Implemented:**
  - AJAX nonce verification (`check_ajax_referer`) and capability checks (`current_user_can`) across admin and public handlers.
  - Strict input sanitization (`sanitize_text_field`, `sanitize_email`, `esc_url_raw`, `wp_unslash`) and context-aware output escaping (`esc_html`, `esc_attr`, `esc_url`).
  - Anti-spam honeypot fields and token validation on public lead submission endpoints.
  - Authenticated owner restriction (`document_link_access_type = logged_in`) on PDF invoice download endpoints.
  - Production server hardening including `WP_DEBUG_DISPLAY` disabled, `debug.log` access blocking, and HTTP security headers (`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`).

---

## 14. Project Acknowledgement

- **Client:** **Amandeep Dubey** (Owner, G.K. Almirah / GKALMIRAH)  
- **Client Contact:** `+91 73884 18225`  
- **Organization:** **G.K. Almirah Works** ([https://gkalmirah.com/](https://gkalmirah.com/))  

Built with WordPress, WooCommerce, Astra, PDF Invoices & Packing Slips (`DOMPDF`), CartFlows, and custom PHP/JavaScript engineering.
