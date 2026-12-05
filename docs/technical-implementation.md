# Technical Implementation — G.K. Almirah

## 1. Architecture Strategy

G.K. Almirah follows a **modular WordPress child-theme architecture** built on top of **Astra** and **WooCommerce (HPOS enabled)**, augmented by a **must-use (MU) plugin** for runtime safety and selected ecosystem plugins for checkout funnels, payments, PDF rendering, and caching.

All custom backend modules live in `gkalmirah-theme/inc/` and are loaded from `functions.php`. Frontend behavior is split into focused vanilla JavaScript modules under `assets/js/` with cache-busting versioning driven by `filemtime()` on `style.css` (`GK_THEME_VERSION`).

---

## 2. Backend Module Map (`gkalmirah-theme/inc/` & `mu-plugins/`)

| File | Responsibility | Key WordPress / WooCommerce Hooks |
| :--- | :--- | :--- |
| `wp-content/mu-plugins/gk-plugin-guard.php` | Defensive startup check stripping missing plugin files from `active_plugins` | `muplugins_loaded` |
| `functions.php` | Theme setup, asset enqueuing, SSL SMTP setup, DOMPDF styling/settings, transient-cached catalog helpers, Buy Now flow, swatch color resolver, page loader | `after_setup_theme`, `wp_enqueue_scripts`, `phpmailer_init`, `wp_mail_from`, `wp_mail_from_name`, `wpo_wcpdf_custom_styles`, `wpo_wcpdf_general_settings`, `woocommerce_add_to_cart_redirect`, `wp_body_open` |
| `inc/wc-hooks.php` | Checkout fields, WhatsApp meta, validation, guest order linking, Kannauj shipping labels, AJAX cart/mini-cart, coupon rules | `woocommerce_checkout_fields`, `woocommerce_checkout_process`, `woocommerce_checkout_create_order`, `woocommerce_checkout_order_processed`, `woocommerce_email_customer_details_fields`, `woocommerce_package_rates`, `woocommerce_coupon_is_valid`, `woocommerce_apply_coupon_is_valid`, `wp_login`, `user_register` |
| `inc/form-handlers.php` | 6 CPTs (`gk_warranty`, `gk_distributor`, `gk_contact_msg`, `gk_wishlist_lead`, `gk_job`, `gk_career`), AJAX handlers, media upload attachments, anti-bot verification, HTML wishlist mailer | `init`, `add_meta_boxes`, `wp_ajax_*`, `wp_ajax_nopriv_*`, `save_post_*` |
| `inc/ar-models.php` | Product-level `.glb` and `.usdz` 3D AR model fields | `woocommerce_product_options_general_product_data`, `woocommerce_process_product_meta` |
| `inc/live-search.php` | AJAX live autocomplete across title, SKU, and product category | `wp_ajax_gk_live_search`, `wp_ajax_nopriv_gk_live_search` |
| `inc/new-arrivals-manager.php` | Product meta box, admin column 1-click AJAX toggle, Quick Edit integration, ordered query resolver | `add_meta_boxes_product`, `manage_edit-product_columns`, `wp_ajax_gk_toggle_product_new_arrival`, `quick_edit_custom_box`, `woocommerce_product_quick_edit_save` |
| `inc/hero-slider-admin.php` | Admin dashboard for up to 6 hero slides, aspect ratios, CTAs, and cache purge | `admin_menu`, `admin_enqueue_scripts`, `litespeed_purge_all` |
| `inc/popup-manager.php` | Promotional popup admin settings and frontend modal renderer with frequency capping | `admin_menu`, `wp_footer` |
| `inc/rewards-experiences.php` | `gk_reward_trip` CPT, custom columns, gallery meta boxes | `init`, `add_meta_boxes`, `save_post_gk_reward_trip` |
| `inc/schema.php` | Canonical production URL mapping, meta titles, OpenGraph/Twitter tags, JSON-LD structured data, `robots.txt` rules | `document_title_parts`, `wp_head`, `robots_txt` |
| `inc/whatsapp.php` | Context-aware `wa.me` link builder for products and Room Visualizer selections | Helper functions consumed by templates |
| `inc/customizer.php` | WordPress Customizer sections (general info, social, announcements, videos, hero slider, page banners, popup) | `customize_register` |

---

## 3. Custom Post Types & Data Persistence

- **WooCommerce HPOS + Order Meta:** Orders store custom metadata such as `_billing_whatsapp` alongside plugin invoice metadata (`_wcpdf_invoice_number`, `_wcpdf_invoice_date`, `_wcpdf_invoice_creation_trigger`) and sequential numbering in `wp_wcpdf_invoice_number`.
- **Custom Post Types:**
  - `gk_warranty` — Stores product/model/serial metadata, customer/dealer details, and `invoice_attachment_id` referencing WordPress Media Library uploads.
  - `gk_distributor`, `gk_contact_msg`, `gk_career`, `gk_job`, `gk_wishlist_lead`, `gk_reward_trip` — Structured admin workflows with custom list-table columns and styled meta boxes.
- **Transient Caching & Invalidation:**
  - `gk_visualizer_products_v2` (12-hour TTL) caches full product + variation + AR URL payloads for the Room Visualizer.
  - `gk_prod_var_{id}` (12-hour TTL) caches product variation color swatches and images.
  - `gk_prod_q_{md5}` (6-hour TTL) caches homepage product collection queries.
  - All product transients are automatically flushed via `save_post_product`, `woocommerce_update_product`, `woocommerce_new_product`, `woocommerce_delete_product`, `trashed_post`, and `untrashed_post`.

---

## 4. Security Practices Observed in Implementation

- **Nonce Verification & Sanitization:** AJAX endpoints verify `gk_ajax_nonce` via `check_ajax_referer()`, sanitize text/email/URL inputs (`sanitize_text_field`, `sanitize_email`, `esc_url_raw`, `wp_unslash`), and escape output (`esc_html`, `esc_attr`, `esc_url`).
- **Capability Checks:** Admin endpoints and dashboard pages enforce `current_user_can('edit_product', ...)` and `current_user_can('edit_theme_options')`.
- **Anti-Spam Controls:** Public lead forms validate a hidden honeypot field (`gk_website_url_hp`) and robot verification token (`gk_verify_robot_submission()`).
- **Document Access Control:** Invoice download links check `document_link_access_type = logged_in` and order ownership.
- **Configuration Isolation:** Sensitive credentials (`wp-config.php`, `.env`, database dumps) are excluded from the public showcase repository, and the codebase itself is shared only as a password-protected archive.
