# Feature Catalog — G.K. Almirah

This document details the verified features implemented in **G.K. Almirah**, separating standard WordPress/WooCommerce/plugin capabilities from custom-engineered modules.

---

## 1. Automated Order PDF Generation and Email Delivery

- **Type:** Plugin Engine + Custom Theme Styling, Font Configuration & SMTP Transport
- **Implementation:**
  - Sequential A4 PDF invoices (`GK/INV/0001` format, tracked in `wp_wcpdf_invoice_number`) are generated via DOMPDF through **PDF Invoices & Packing Slips for WooCommerce** (`v5.16.3`) and automatically attached to WooCommerce transactional emails (`new_order`, `customer_processing_order`, `customer_completed_order`, `customer_invoice`) via the `woocommerce_email_attachments` hook.
  - Custom theme hooks (`wpo_wcpdf_custom_styles`, `wpo_wcpdf_general_settings`) apply branded table headers (`#1b1b1b`), structured address/order tables, `DejaVu Sans` typography, and `font_subsetting = 0` to ensure the Indian Rupee symbol (`₹`) and customer details render reliably.
  - All outgoing emails are routed through a custom authenticated SSL **PHPMailer SMTP** pipeline (`phpmailer_init`, `wp_mail_from`, `wp_mail_from_name`).
  - Packing slips are enabled for fulfillment workflows, temporary PDF files are cleaned up automatically after 7 days, and logged-in customers can re-download invoices anytime from **My Account → Orders**.
- **See Full Breakdown:** [order-pdf-workflow.md](./order-pdf-workflow.md)

---

## 2. Custom Checkout, Validation & Shipping Logic

- **Type:** Custom-Developed (`inc/wc-hooks.php`, `woocommerce/checkout/form-checkout.php`, `functions.php`) + CartFlows / Razorpay / COD
- **Implemented Capabilities:**
  - **Dedicated WhatsApp Field (`_billing_whatsapp`):** Added to checkout (`priority: 31`) with helper text informing customers that dispatch updates, live tracking links, and digital invoices are shared via WhatsApp. Stored as order meta, displayed in WooCommerce Admin (with a clickable `wa.me/91...` chat link), shown on Order Details, and injected into customer emails via `woocommerce_email_customer_details_fields`.
  - **Indian Format Validation (`woocommerce_checkout_process`):** Enforces 10-digit calling phone validation, 10-digit WhatsApp number validation, and strict 6-digit Indian PIN code validation.
  - **CartFlows & Address Line 2 Normalization:** High-priority filters (`9999`) across `woocommerce_default_address_fields`, `woocommerce_billing_fields`, `woocommerce_shipping_fields`, `cartflows_checkout_fields`, and `wcf_override_checkout_fields` ensure Address Line 2 remains optional.
  - **Kannauj Destination-Aware Shipping Labels (`woocommerce_package_rates`):** Matches PIN codes `2097xx` (`/^2097\d{2}$/`) to dynamically display `Free Delivery (Kannauj)` vs. `Standard Doorstep Delivery`.
  - **Direct "Buy Now" Fast-Track:** Adds a custom **Buy Now** button (`woocommerce_after_add_to_cart_button`), handles POST requests on `init`, and redirects directly to checkout via `woocommerce_add_to_cart_redirect`.

---

## 3. Coupon Intelligence & Session Protection

- **Type:** Custom-Developed (`inc/wc-hooks.php`) + WooCommerce / Power Coupons
- **Implemented Capabilities:**
  - **First-Time Buyer Enforcement (`gk_is_first_time_customer()`):** Validates `welcome*` coupons and coupons marked with `_gk_first_order_only` by checking both `user_id` and `billing_email` against prior `wc-completed`, `wc-processing`, and `wc-on-hold` orders.
  - **Manual Removal Respect:** Tracks coupons manually removed by the user in `WC()->session` (`gk_removed_coupons`) and blocks third-party auto-apply controllers (`woocommerce_apply_coupon_is_valid`) from re-applying them unless manually submitted again.
  - **Remove Button Visibility Override:** Injects scoped CSS to keep coupon removal links consistently accessible across cart and checkout templates.

---

## 4. Guest-to-Account Order Linking & Order Tracking Portal

- **Type:** Custom-Developed (`inc/wc-hooks.php`, `page-track-order.php`)
- **Implemented Capabilities:**
  - **Automatic Order Synchronization:**
    - On checkout (`woocommerce_checkout_order_processed`), if a guest checks out with an email matching an existing user, the order's `customer_id` is linked immediately.
    - On new customer registration (`woocommerce_created_customer`, `user_register`) or login (`wp_login`), any historical unlinked guest orders (`customer_id = 0`) matching the user's email are retroactively linked to their account.
  - **Self-Service Track Order Portal (`page-track-order.php`):**
    - Customers verify ownership using **Order ID** + either **Billing Email** or **Billing Phone / WhatsApp** (10-digit suffix match).
    - Renders a 4-step fabrication & logistics timeline (`Order Confirmed` → `Factory CNC & QC` → `Dispatched / In Transit` → `Delivered & Installed`), itemized totals, delivery address, pre-filled WhatsApp support CTA, and an account-sync prompt for guests.

---

## 5. Interactive Room & Live AR Spatial Visualizer

- **Type:** Custom-Developed (`page-room-visualizer.php`, `assets/js/room-visualizer.js`, `assets/css/room-visualizer.css`, `inc/ar-models.php`, `functions.php`)
- **Implemented Capabilities:**
  - **Live WebRTC Camera Viewfinder:** Supports front/rear lens switching (`environment` / `user`), floor perspective calibration grid, ambient lighting filter, and fallback room photo upload.
  - **Spatial Controls & Real-World Reference:** Drag-to-place, pinch-to-scale, `1:1` scale reset, horizontal flip, `6.0 ft (183 cm)` human height comparison silhouette, live dimension ticker, and high-res snapshot capture.
  - **True 3D AR Metadata (`inc/ar-models.php`):** Adds `_gk_ar_glb` (Android Scene Viewer / desktop WebXR via `model-viewer.min.js`) and `_gk_ar_usdz` (iOS AR Quick Look) fields to WooCommerce products.
  - **Transient-Cached Product & Variation API:** `gk_ajax_get_visualizer_products` caches catalog + variation swatch data for 12 hours and automatically invalidates transients on product save/update/trash.

---

## 6. Storefront UX, Search & Client-Side Wishlist

- **Type:** Custom-Developed (`functions.php`, `inc/live-search.php`, `assets/js/gkalmirah.js`, `assets/js/wishlist.js`, `page-wishlist.php`)
- **Implemented Capabilities:**
  - **Live AJAX Product Search (`gk_live_search`):** Searches by title/content with fallback matching on SKU (`wc_get_product_id_by_sku`) and product categories, returning prices, dimensions, stock status, and thumbnails.
  - **Dual-Image "View Inside" Product Cards & Color Swatches:** Crossfades closed exterior and open interior images (`gk-primary-img` / `gk-secondary-img`) and switches swatch images/prices/variation IDs dynamically using deterministic hex mapping (`gk_swatch_color()`).
  - **Custom AJAX Cart & Slide-Out Mini-Cart Drawer:** Endpoints `gk_ajax_add_to_cart`, `gk_ajax_get_cart_fragments`, and `gk_ajax_update_mini_cart_qty` synchronize header badges, mobile badges, and card quantity state without page reloads.
  - **No-Login `localStorage` Wishlist + HTML Email Delivery:** Visitors save items in `localStorage` (`gk_wishlist_ids`), render them via `gk_get_wishlist_products`, and can email themselves a branded HTML wishlist summary (`gk_email_wishlist`), which also logs a remarketing lead in `gk_wishlist_lead`.
  - **Pincode Delivery & Assembly Checker:** Client-side serviceability lookup in the header/product flow.

---

## 7. Business Operations, Admin Dashboards & Lead Management

- **Type:** Custom-Developed (`inc/form-handlers.php`, `inc/new-arrivals-manager.php`, `inc/hero-slider-admin.php`, `inc/popup-manager.php`, `inc/rewards-experiences.php`)
- **Implemented Capabilities:**
  - **7 Custom Post Types (CPTs):**
    1. `gk_warranty` — Warranty registrations with file upload (`media_handle_upload`) for invoice/warranty card photos and custom admin detail cards.
    2. `gk_distributor` — B2B dealership/distributorship applications (company, GSTIN, city/state, contact details).
    3. `gk_contact_msg` — Contact & bespoke inquiry submissions.
    4. `gk_wishlist_lead` — Captured wishlist email remarketing leads.
    5. `gk_job` & `gk_career` — Job listings and candidate application tracking (`_gk_applicant_status` meta).
    6. `gk_reward_trip` — Dealer/customer reward trips & summit photo galleries.
  - **Anti-Spam Protection:** Custom honeypot (`gk_website_url_hp`) + interactive checkbox/token verification (`gk_verify_robot_submission()`).
  - **Store Manager Admin Tools:**
    - **New Arrivals Manager:** Product edit meta box, 1-click AJAX toggle button in the Products admin table, Quick Edit checkbox, and display priority ordering.
    - **Hero Slider Admin (`Appearance → Hero Slider`):** Manage up to 6 slides, autoplay speed, aspect ratios (`16/9`, `2/1`, `21/9`), CTAs, and automatic LiteSpeed cache purge on save.
    - **Promotional Pop-up Manager (`Appearance → Promotional Pop-up`):** Configure scope, delay, and frequency capping (`always`, `session`, `24h`, `7d`).

---

## 8. Technical SEO, Schema & Defensive Infrastructure

- **Type:** Custom-Developed (`inc/schema.php`, `wp-content/mu-plugins/gk-plugin-guard.php`)
- **Implemented Capabilities:**
  - **JSON-LD Schema Suite (`inc/schema.php`):** Outputs structured data for `Organization`/`LocalBusiness`, `WebSite` (SearchAction), `BreadcrumbList`, `Product` (price, currency, SKU, availability), and `JobPosting`, plus OpenGraph/Twitter tags and canonical production URL rewriting.
  - **MU-Plugin Guard (`gk-plugin-guard.php`):** Runs on `muplugins_loaded` (`priority 0`) to remove dangling missing plugin paths from `active_plugins` before WordPress attempts to include missing files, preventing site-wide fatal errors.
