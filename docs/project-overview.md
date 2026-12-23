# Project Overview — G.K. Almirah

## 1. Platform Summary

**G.K. Almirah** ([https://gkalmirah.com/](https://gkalmirah.com/)) is a full-stack e-commerce web application built for an Indian heritage steel furniture manufacturer based in Saurikh, Kannauj, Uttar Pradesh.

- **Client:** Amandeep Dubey (Owner, G.K. Almirah / GKALMIRAH) — `+91 73884 18225`

Rather than relying on an off-the-shelf WooCommerce template, the platform was engineered around a **custom WordPress/Astra child theme (`gkalmirah-theme`)**, a **must-use defensive plugin guard (`gk-plugin-guard.php`)**, custom PHP business modules (`inc/*.php`), custom WooCommerce template overrides (`woocommerce/`), and vanilla ES6+ frontend modules (`assets/js/*.js`).

---

## 2. Core Objectives

1. **Direct-to-Consumer & B2B Digital Storefront:** Present heavy-gauge CRCA steel wardrobes, commercial office furniture, lockers, and custom almirahs with clear millimeter dimensions, finish color swatches, and dual exterior/interior imagery.
2. **Automated Post-Order Documentation:** Automatically generate GST-ready, branded A4 PDF tax invoices upon order confirmation and attach them to transactional emails routed via authenticated SSL SMTP.
3. **Interactive Pre-Purchase Confidence:** Provide a mobile-first Live AR & Room Spatial Visualizer (`1:1` real-world scaling, WebRTC camera viewfinder, and `.glb`/`.usdz` 3D model support) plus a Pincode Delivery & Assembly Checker.
4. **Frictionless Checkout & Order Continuity:** Streamline checkout with Indian mobile/WhatsApp and 6-digit PIN code validation, automatically link guest orders to customer accounts by email, and offer self-service shipment tracking by Order ID + email or WhatsApp/phone.
5. **Integrated Lead & Operations Management:** Capture warranty registrations (with invoice/warranty card file uploads), dealership/distributor applications, bespoke customization inquiries, career applications, and saved wishlist remarketing leads directly inside dedicated WordPress Admin workflows.

---

## 3. Standard Platform vs. Custom Engineering

| Capability Area | Standard WordPress / WooCommerce / Plugin Layer | Custom-Developed Engineering (`gkalmirah-theme` & `mu-plugins`) |
| :--- | :--- | :--- |
| **Storefront & Catalog** | WooCommerce product catalog, categories, attributes, HPOS storage | Custom child theme templates, `gk_render_homepage_card()` swatch/image resolver, dual-image "View Inside" toggle, transient-cached product/variation queries, AJAX live autocomplete search, infinite scroll & filter sheets |
| **Checkout & Payments** | WooCommerce checkout engine, CartFlows funnel integration, Razorpay & COD gateways | Custom checkout field layout with dedicated WhatsApp number (`_billing_whatsapp`), server-side 10-digit phone/WhatsApp and 6-digit Indian PIN code validation, CartFlows `address_2` optionality enforcement, destination-aware shipping label adjustment (`2097xx` Kannauj free delivery) |
| **Coupons & Promotions** | WooCommerce coupons & Power Coupons plugin | Custom first-time buyer validation (`gk_is_first_time_customer()`), session-backed removal guard preventing plugins from auto-reapplying manually removed coupons, Promotional Pop-up Manager admin suite |
| **PDF Invoices & Email** | WooCommerce transactional emails & PDF Invoices & Packing Slips (DOMPDF engine) | Authenticated SSL PHPMailer SMTP pipeline (`phpmailer_init`), custom DOMPDF styling (`wpo_wcpdf_custom_styles`), full glyph embedding (`font_subsetting = 0`) for ₹ currency symbol, WhatsApp number injection into WooCommerce emails, custom HTML Wishlist email builder |
| **Post-Purchase & Account** | WooCommerce My Account & Orders table | Automatic guest-to-user order linking on checkout, registration, and login (`gk_link_order_if_user_exists`, `gk_link_past_orders_to_user`); custom 4-stage visual Track Order portal (`page-track-order.php`) |
| **Spatial / AR Experience** | Standard WordPress page routing | Custom WebRTC Live AR Viewfinder (`room-visualizer.js`), `1:1` scale & 6 ft human reference overlay, snapshot capture, product `.glb`/`.usdz` metadata fields (`inc/ar-models.php`), transient-cached AJAX product feed |
| **Lead & Ops Workflows** | WordPress CPT infrastructure | 7 Custom Post Types (`gk_warranty`, `gk_distributor`, `gk_contact_msg`, `gk_wishlist_lead`, `gk_job`, `gk_career`, `gk_reward_trip`) with custom admin columns, meta boxes, file upload handling, honeypot + anti-bot checks, and admin email alerts |
| **SEO & Reliability** | WordPress core titles & permalinks | Custom JSON-LD Schema suite (`Organization`, `WebSite`, `BreadcrumbList`, `Product`, `JobPosting`), production-canonical URL mapping, and MU-plugin `gk-plugin-guard.php` fatal-error prevention |
