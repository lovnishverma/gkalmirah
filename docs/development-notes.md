# Development Notes, Challenges & Engineering Decisions

This document summarizes technical challenges discovered and resolved during development and pre-launch audits, along with items flagged for confirmation against the live production environment.

---

## 1. Key Development Challenges & Implemented Solutions

### 1.1 PDF Invoice Font & Currency (`₹`) Rendering in DOMPDF
- **Challenge:** Default DOMPDF settings with font subsetting enabled can drop or misrender the Indian Rupee (`₹`) glyph and produce uneven spacing in multi-column address/order tables.
- **Solution:** Implemented `gk_pdf_custom_styles()` on `wpo_wcpdf_custom_styles` (priority `999`) to standardize `'DejaVu Sans'` typography, style `.wcpdf-currency-symbol`, and apply `#1b1b1b` table headers, paired with a `wpo_wcpdf_general_settings` filter disabling `font_subsetting` (`0`).

### 1.2 Guest Checkout Continuity & Order History Sync
- **Challenge:** Indian e-commerce buyers frequently place orders as guests before later creating an account or signing in, which leaves earlier orders disconnected from their My Account dashboard and invoice downloads.
- **Solution:** Built a 3-point order-linking system in `inc/wc-hooks.php` (`woocommerce_checkout_order_processed`, `woocommerce_created_customer` / `user_register`, and `wp_login`) that links any `customer_id = 0` order whose `billing_email` matches the customer account.

### 1.3 CartFlows vs. WooCommerce Checkout Field Conflicts
- **Challenge:** CartFlows checkout templates can re-enforce Address Line 2 as required or override standard WooCommerce billing fields.
- **Solution:** Applied high-priority (`9999`) filters across both standard WooCommerce (`woocommerce_default_address_fields`, `woocommerce_billing_fields`, `woocommerce_shipping_fields`) and CartFlows (`cartflows_checkout_fields`, `wcf_override_checkout_fields`), while adding `_billing_whatsapp` and 10-digit/6-digit Indian format validation in `woocommerce_checkout_process`.

### 1.4 Coupon Auto-Reapply Conflicts
- **Challenge:** Coupon/cart plugins can automatically re-apply a promotional coupon even after a customer explicitly clicks Remove, or allow returning customers to reuse first-order `WELCOME*` coupons.
- **Solution:** Built session-based removal tracking (`gk_removed_coupons` on `woocommerce_removed_coupon`) paired with `woocommerce_apply_coupon_is_valid` and `gk_is_first_time_customer()` checks across both `user_id` and `billing_email`.

### 1.5 Unbounded Visualizer Queries & Cache Staleness
- **Challenge:** Querying all products and variations dynamically on every Room Visualizer load created unnecessary database overhead, while edits to product prices or swatches risked stale caches.
- **Solution:** Cached the normalized visualizer payload (`gk_visualizer_products_v2`, 12-hour TTL) and variation swatch maps (`gk_prod_var_{id}`), wired to product lifecycle hooks (`save_post_product`, `woocommerce_update_product`, `trashed_post`, `untrashed_post`) and `GK_THEME_VERSION` (`filemtime`) asset cache-busting.

### 1.6 Dangling Plugin Fatal-Error Prevention
- **Challenge:** During environment/plugin maintenance, leaving a deleted or renamed plugin entry in `active_plugins` causes fatal errors across all WordPress requests.
- **Solution:** Created a lightweight MU-plugin (`wp-content/mu-plugins/gk-plugin-guard.php`) running at `muplugins_loaded` (`priority 0`) that verifies `file_exists()` for every active plugin entry and cleans dangling references automatically.

---

## 2. Items Marked for Developer Confirmation

During the code + database + live website audit, the following items showed minor differences or unclear external configurations and are flagged for confirmation:

1. **Live Room Visualizer AJAX Response (`https://gkalmirah.com/room-visualizer/`):**
   - During live browser inspection, `POST /wp-admin/admin-ajax.php` returned HTTP `403`, causing the live bottom drawer to display `"Unable to load models."` while the local codebase implements `gk_ajax_get_visualizer_products` with `gk_ajax_nonce`. Likely caused by page caching holding an expired nonce or a host security rule—worth confirming in production.
2. **Thank You Page PDF Download Button (`thank_you_page = 1`):**
   - The `wpo_wcpdf_documents_settings_invoice` option contains `thank_you_page = 1`, whereas the installed free version of `woocommerce-pdf-invoices-packing-slips` (`v5.16.3`) implements My Account order download buttons (`my_account_buttons = 'available'`) and `[wcpdf_download_invoice]` shortcode in `Frontend.php`, without a built-in `woocommerce_thankyou` action. Confirm whether the Thank You page uses the shortcode via CartFlows or relies on Email PDF attachment + My Account downloads.
3. **Custom Order Statuses (`manufacturing` and `dispatched`):**
   - `page-track-order.php` explicitly maps `manufacturing` and `dispatched` into the 4-stage factory & transit timeline (`Factory CNC & QC`, `Dispatched / In Transit`), though `register_post_status()` for those slugs was not present inside `gkalmirah-theme`. Confirm whether those statuses are registered via a separate snippet/plugin on the live site or planned.
4. **Live Payment Gateway Mode (Razorpay vs. COD):**
   - In the `2026-09-29` database backup, `woocommerce_razorpay_settings` had empty keys and COD was enabled (noted in `PRODUCTION-LAUNCH-CHECKLIST.md` as awaiting live Razorpay keys at launch). Confirm whether live Razorpay UPI/Card/NetBanking and/or COD are active on `https://gkalmirah.com/`.
