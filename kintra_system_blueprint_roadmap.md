# Kintra — Next-Generation Multi-Vendor Social Commerce Marketplace
## Complete System Blueprint, Architecture, Database Schema & 17-Phase Roadmap

---

## 1. Executive Overview & Product Vision

**Kintra** is a commercial-grade, multi-category, multi-vendor social commerce marketplace engineered to unify structured catalog discovery (Amazon/Daraz), creator-led short-form video shopping (TikTok Shop/Instagram Reels), real-time interactive live selling (YouTube Live), self-serve vendor storefronts (Shopify), and visual moodboard discovery (Pinterest) into a single cohesive platform.

### Core Architectural Pillars
- **Dynamic Multi-Category & Attribute Engine**: Unlimited nesting of categories, brands, product types, and category-specific dynamic filter attributes (e.g., Fashion: Size/Color/Fabric; Electronics: RAM/Storage/Processor/Warranty).
- **Shoppable Reels & Live Studio**: Native vertical 9:16 video feed with time-synced product pins, quick-buy drawers, and genuine low-latency HLS/WebRTC live streaming with real-time chat, pinned flash-sale products, and live-only pricing.
- **Vendor-Isolated Multi-Tenancy**: Dedicated vendor storefronts (`/shop/{slug}`), KYC verification, inventory/SKU management, order splitting, wallet ledger, and escrow-protected payouts.
- **Centralized Super Admin Governance**: Full CRUD, bulk actions, CSV/JSON exports, product/reel/live moderation, SEO audit dashboard, commission rules, and immutable audit logs.

---

## 2. Complete Sitemap & Page Inventory (52 Pages)

### A. Public Storefront & Discovery (11 Pages)
1. **Homepage** (`/`) — 19-section curated discovery & social commerce hub
2. **All Categories Directory** (`/categories`) — Full hierarchical category tree
3. **Category Detail & Filter Page** (`/c/{category-slug}`) — Dynamic attribute filters, sub-categories, sorting
4. **Product Listing / Deals Page** (`/deals`, `/trending`, `/new-arrivals`, `/best-sellers`)
5. **Product Detail Page (PDP)** (`/p/{product-slug}`) — Variants, gallery/video, specs, Q&A, reviews, bundles, FBT, compare
6. **Product Comparison Page** (`/compare`) — Side-by-side spec & price matrix
7. **Global Search Results** (`/search?q=...`) — Typo-tolerant results, tabs (Products, Reels, Live, Vendors, Brands)
8. **Brand Showcase Directory & Detail** (`/brands`, `/brand/{slug}`)
9. **Vendor Storefront Directory** (`/vendors`) — Verified shops by category & rating
10. **Individual Vendor Storefront** (`/shop/{vendor-slug}`) — Custom banner, bio, follow, shop products, shop reels, live schedule
11. **Visual Discovery / Lookbook Boards** (`/discover`) — Pinterest-style masonry inspiration boards

### B. Social Commerce & Live Shopping (4 Pages)
12. **Reels Shopping Feed** (`/reels`) — Full-screen vertical 9:16 infinite feed, product tags, quick-buy, comments
13. **Live Shopping Hub** (`/live`) — Active live streams, scheduled upcoming sessions, past replays
14. **Live Stream Room** (`/live/{session-id}`) — Low-latency video player, real-time chat, pinned product card, live-only flash cart
15. **Creator / Vendor Profile** (`/creator/{handle}`) — Follower stats, reels grid, tagged catalog

### C. Cart, Checkout & Customer Portal (11 Pages)
16. **Shopping Cart** (`/cart`) — Vendor-grouped items, coupon drawer, shipping estimator
17. **Multi-Vendor Checkout** (`/checkout`) — Multi-address, guest checkout, vendor-split shipping methods
18. **Payment Gateway & Verification** (`/checkout/payment`) — Card, wallet, COD, 3DS/webhook verification
19. **Order Confirmation / Success** (`/checkout/success/{order-group-id}`)
20. **Customer Dashboard** (`/account`) — Active orders, wallet balance, followed shops, saved reels
21. **Customer Profile & Addresses** (`/account/profile`) — Personal info, saved shipping addresses
22. **Order History** (`/account/orders`) — Filterable multi-vendor order list
23. **Order Detail & Tracking** (`/account/orders/{order-id}`) — Timeline, invoice download, cancel/return trigger
24. **Returns & Refunds Center** (`/account/returns`) — RMA submission, return tracking
25. **Wishlist & Saved Reels** (`/account/wishlist`) — Price-drop alerts, saved collections
26. **Notifications & Wallet/Coupons** (`/account/notifications`, `/account/wallet`)

### D. Vendor Studio Portal (9 Pages)
27. **Vendor Onboarding & KYC** (`/vendor/register`) — Business docs, tax ID, bank verification
28. **Vendor Dashboard** (`/vendor/dashboard`) — GMV, conversion rate, low-stock alerts, live/reel metrics
29. **Vendor Store Settings** (`/vendor/store`) — Custom URL, logo, banner, SEO metadata, shipping zones
30. **Vendor Product Catalog** (`/vendor/products`) — Simple/variable/digital products, bulk CSV, variant matrix
31. **Vendor Product Editor** (`/vendor/products/edit/{id}`) — Dynamic category attributes, media, wholesale/retail pricing
32. **Vendor Order & Fulfillment** (`/vendor/orders`) — Vendor-isolated sub-orders, packing slips, tracking, returns
33. **Vendor Reels Studio** (`/vendor/reels`) — Video upload, timestamp product tagging, reel analytics
34. **Vendor Live Studio** (`/vendor/live`) — RTMP/WebRTC ingest key, product pinning queue, moderator assignment
35. **Vendor Finance & Payouts** (`/vendor/finance`) — Escrow balance, commission breakdown, withdrawal requests, payout history

### E. Super Admin Control Panel (10 Pages)
36. **Admin Executive Dashboard** (`/admin`) — Platform GMV, active streams, pending approvals, system health
37. **Category, Subcategory & Attribute Manager** (`/admin/categories`) — Drag-reorder nested tree, dynamic attribute builder
38. **Brand & Product Approval Queue** (`/admin/products`) — Moderation queue, bulk approve/reject, catalog audit
39. **Vendor & KYC Management** (`/admin/vendors`) — KYC review, tiering, suspension, store audit
40. **Customer & Support Management** (`/admin/customers`, `/admin/support`) — User accounts, dispute tickets
41. **Reels & Live Stream Moderation** (`/admin/moderation`) — Flagged videos, live room kill-switch, moderator logs
42. **Orders, Payments & Refunds** (`/admin/orders`) — Multi-vendor split ledger, manual refund overrides
43. **Commissions, Wallets & Payouts** (`/admin/finance`) — Category/vendor commission rules, payout approvals, tax config
44. **Homepage Builder, Banners & CMS** (`/admin/cms`) — Drag-and-drop homepage sections, static pages, coupons
45. **SEO Audit, Redirects, Roles & Audit Logs** (`/admin/seo`, `/admin/security`) — Sitemaps, 301 redirects, RBAC, immutable logs

### F. Authentication & Legal / Help (7 Pages)
46. **Sign In / Register / Social Auth** (`/login`, `/register`, `/forgot-password`)
47. **About Kintra** (`/about`)
48. **Help Center & FAQ** (`/help`, `/faq`)
49. **Contact Us** (`/contact`)
50. **Privacy Policy** (`/legal/privacy`)
51. **Terms & Conditions** (`/legal/terms`)
52. **Shipping & Return Policy** (`/legal/shipping-returns`)

---

## 3. UI/UX Strategy & Homepage Architecture

- **Visual Direction**: Warm Ivory (`#FBF9F5`) canvas with deep Forest Teal (`#0F5C4D`) primary actions and Burnt Amber (`#D96B27`) live/flash urgency accents. Crisp `12px` card radii, `1px` hairline borders, and editorial typography (`Bitter` display headings + `Plus Jakarta Sans` UI/body + `Spline Sans Mono` for SKUs, prices, and live countdowns).
- **Theme Polarity**: Light-first default with full dark-mode semantic tokens (`#131412` deep charcoal surface, never pure `#000000`).
- **19-Section Homepage Flow**:
  1. Announcement Bar (promo/live drop ticker)
  2. Main Header (Brand mark, Mega-menu trigger, Global Search with autocomplete/visual-search icon, Live badge, Cart drawer, Account)
  3. Category Navigation Strip (Dynamic top-level categories + "All Categories")
  4. Hero Banner Split (Editorial campaign slider + Live Now / Flash Drop highlight card)
  5. Trending Categories Grid (8–12 visual category tiles)
  6. Flash Deals Strip (Live countdown timer, stock progress bar, quick-add)
  7. Live Shopping Section (Active stream cards with real-time viewer count, host avatar, pinned product price)
  8. Reels Shopping Section (9:16 vertical video cards with play overlay, product tag pill, view count)
  9. Trending Products Grid (4-col desktop, wishlist, rating, vendor badge, quick-add)
  10. Featured Vendors Showcase (Verified storefronts with follower count, rating, 3-product preview)
  11. Recommended For You (Personalized algorithmic grid)
  12. Best-Selling Products
  13. New Arrivals
  14. Top-Rated Products
  15. Brand Showcase Strip (Official brand flagship logos)
  16. Value & Trust Strip (Escrow buyer protection, verified KYC vendors, 24/7 support)
  17. Newsletter Signup
  18. Comprehensive Multi-Column Footer (Categories, Vendor Hub, Support, Legal, App links)
- **Resilience States**: Every async section implements skeleton shimmer loaders, contextual empty states with reset actions, and inline retry error states.

---

## 4. Technical Architecture (Modular PHP 8.3 + MySQL 8.0 + Real-Time Media)

- **Core Backend**: Clean, framework-free modular MVC in PHP 8.3 (`App\Core\Router`, `App\Core\Database` using PDO with `ATTR_EMULATE_PREPARES => false`, `App\Middleware\AuthMiddleware`, `App\Middleware\TenantIsolationMiddleware`, `App\Middleware\CsrfMiddleware`). Shared-hosting compatible with optional Redis cache/session driver.
- **Multi-Tenant Data Isolation**: Every vendor-scoped query enforces `WHERE vendor_id = :authenticated_vendor_id` at the repository layer, validated against JWT/session role claims.
- **Live Streaming Architecture (Non-Simulated)**:
  - **Ingest & Delivery**: Vendor Studio pushes RTMP/RTMPS or WebRTC (WHIP) to media server (Nginx-RTMP / SRS / Cloudflare Stream / Mux) -> transcoded to adaptive **LL-HLS** (Low-Latency HLS `.m3u8`) for scalable playback in `<video>` via `hls.js`.
  - **Real-Time Interactivity**: Dedicated WebSocket server (Ratchet PHP or Node/Socket.io sidecar) + Redis Pub/Sub for sub-second live chat, reaction bursts, viewer counter, and pinned-product state sync across all connected clients.
- **Background Workers (Cron / Queue)**:
  - Video transcoding & thumbnail extraction (`ffmpeg` worker)
  - Escrow release cron (releases `pending_balance` to `available_balance` only after `delivered_at + return_window_days` with zero open disputes)
  - XML Sitemap regeneration & low-stock alert emails.
- **Security**: Argon2id password hashing, per-form CSRF tokens, strict MIME/magic-byte upload validation, rate limiting (token bucket on auth/search/checkout), Content-Security-Policy headers, immutable `audit_logs`.

---

## 5. Complete Relational Database Schema (MySQL 8.0, InnoDB, `utf8mb4_unicode_ci`)

### 5.1 Identity, RBAC & Multi-Tenancy
1. **`users`**: `id` (BIGINT PK), `uuid` (CHAR 36 UNIQUE), `name`, `email` (UNIQUE), `phone`, `password_hash`, `avatar_url`, `status` (ENUM), `email_verified_at`, `created_at`, `updated_at`.
2. **`roles`**: `id` (INT PK), `name` (UNIQUE: `super_admin`, `moderator`, `vendor`, `customer`), `description`.
3. **`permissions`**: `id` (INT PK), `slug` (UNIQUE: e.g. `products.approve`, `payouts.release`), `module`.
4. **`role_permissions`**: `role_id` (FK), `permission_id` (FK), PRIMARY KEY (`role_id`, `permission_id`).
5. **`user_roles`**: `user_id` (FK), `role_id` (FK), PRIMARY KEY (`user_id`, `role_id`).
6. **`vendors`**: `id` (BIGINT PK), `user_id` (FK UNIQUE), `kyc_status` (ENUM: `pending`, `verified`, `rejected`), `kyc_document_url`, `tax_id`, `commission_rate` (DECIMAL 5,2), `status` (ENUM: `active`, `suspended`), `created_at`.
7. **`stores`**: `id` (BIGINT PK), `vendor_id` (FK UNIQUE), `name`, `slug` (UNIQUE), `logo_url`, `banner_url`, `description`, `follower_count` (INT), `rating_avg` (DECIMAL 3,2), `seo_title`, `seo_description`.

### 5.2 Dynamic Category, Attribute & Brand Engine
8. **`categories`**: `id` (BIGINT PK), `parent_id` (FK self-referencing NULLABLE), `name`, `slug` (UNIQUE), `icon_url`, `image_url`, `sort_order` (INT), `is_active` (BOOLEAN), `depth` (TINYINT), INDEX (`parent_id`, `is_active`, `sort_order`).
9. **`category_attributes`**: `id` (BIGINT PK), `category_id` (FK), `name` (e.g., `RAM`, `Fabric`), `input_type` (ENUM: `select`, `multiselect`, `text`, `number`, `color`), `is_filterable` (BOOLEAN), `is_required` (BOOLEAN), `options_json` (JSON).
10. **`brands`**: `id` (BIGINT PK), `name`, `slug` (UNIQUE), `logo_url`, `is_featured` (BOOLEAN), `status`.

### 5.3 Product Catalog, Variants & Inventory
11. **`products`**: `id` (BIGINT PK), `vendor_id` (FK), `category_id` (FK), `brand_id` (FK NULLABLE), `title`, `slug` (UNIQUE), `product_type` (ENUM: `simple`, `variable`, `digital`, `bundle`), `description_html`, `base_price` (DECIMAL 12,2), `wholesale_price` (DECIMAL 12,2), `wholesale_min_qty` (INT), `approval_status` (ENUM: `draft`, `pending`, `approved`, `rejected`), `is_flash_deal` (BOOLEAN), `flash_end_at` (DATETIME), `rating_avg` (DECIMAL 3,2), `sales_count` (INT), `created_at`, FULLTEXT (`title`, `description_html`).
12. **`product_variants`**: `id` (BIGINT PK), `product_id` (FK), `sku` (UNIQUE), `barcode`, `price` (DECIMAL 12,2), `compare_at_price` (DECIMAL 12,2), `attributes_json` (JSON), `weight_grams` (INT), `is_default` (BOOLEAN).
13. **`product_attribute_values`**: `id` (BIGINT PK), `product_id` (FK), `attribute_id` (FK), `value_text` (VARCHAR 255), INDEX (`attribute_id`, `value_text`).
14. **`product_images`**: `id` (BIGINT PK), `product_id` (FK), `variant_id` (FK NULLABLE), `image_url`, `alt_text`, `sort_order`, `is_primary`.
15. **`product_videos`**: `id` (BIGINT PK), `product_id` (FK), `video_url`, `thumbnail_url`, `duration_sec`.
16. **`inventory`**: `id` (BIGINT PK), `variant_id` (FK UNIQUE), `vendor_id` (FK), `stock_qty` (INT), `reserved_qty` (INT), `low_stock_threshold` (INT), `updated_at`.

### 5.4 Social Commerce: Reels & Live Shopping
17. **`reels`**: `id` (BIGINT PK), `vendor_id` (FK), `category_id` (FK), `video_url`, `hls_manifest_url`, `thumbnail_url`, `caption`, `hashtags_json` (JSON), `views_count` (BIGINT), `likes_count` (INT), `status` (ENUM: `processing`, `published`, `flagged`, `removed`), `created_at`.
18. **`reel_products`**: `id` (BIGINT PK), `reel_id` (FK), `product_id` (FK), `timestamp_start_sec` (INT), `pin_x` (DECIMAL 5,2), `pin_y` (DECIMAL 5,2).
19. **`reel_interactions`**: `id` (BIGINT PK), `reel_id` (FK), `user_id` (FK), `type` (ENUM: `like`, `save`, `share`), `comment_text` (TEXT NULLABLE), `created_at`, INDEX (`reel_id`, `type`).
20. **`live_sessions`**: `id` (BIGINT PK), `vendor_id` (FK), `title`, `thumbnail_url`, `stream_key_hash`, `ingest_url`, `playback_hls_url`, `status` (ENUM: `scheduled`, `live`, `ended`, `terminated`), `scheduled_at`, `started_at`, `ended_at`, `peak_viewers` (INT), `replay_url`.
21. **`live_products`**: `id` (BIGINT PK), `live_session_id` (FK), `product_id` (FK), `live_discount_price` (DECIMAL 12,2), `is_pinned` (BOOLEAN), `sort_order`.
22. **`live_comments`**: `id` (BIGINT PK), `live_session_id` (FK), `user_id` (FK), `message` (TEXT), `is_pinned` (BOOLEAN), `is_deleted` (BOOLEAN), `created_at`.

### 5.5 Orders, Payments, Escrow & Payouts
23. **`orders`**: `id` (BIGINT PK), `order_group_number` (UNIQUE), `customer_id` (FK NULLABLE for guest), `guest_email`, `shipping_address_json` (JSON), `subtotal` (DECIMAL 12,2), `discount_total` (DECIMAL 12,2), `shipping_total` (DECIMAL 12,2), `tax_total` (DECIMAL 12,2), `grand_total` (DECIMAL 12,2), `payment_status` (ENUM: `pending`, `paid`, `failed`, `refunded`), `created_at`.
24. **`vendor_sub_orders`**: `id` (BIGINT PK), `order_id` (FK), `vendor_id` (FK), `sub_order_number` (UNIQUE), `subtotal`, `commission_amount`, `net_vendor_earning`, `fulfillment_status` (ENUM: `pending`, `packed`, `shipped`, `delivered`, `cancelled`, `returned`), `delivered_at`, `escrow_release_at`.
25. **`order_items`**: `id` (BIGINT PK), `sub_order_id` (FK), `product_id` (FK), `variant_id` (FK), `quantity` (INT), `unit_price` (DECIMAL 12,2), `line_total` (DECIMAL 12,2), `source_type` (ENUM: `catalog`, `reel`, `live`), `source_id` (BIGINT NULLABLE).
26. **`payments`**: `id` (BIGINT PK), `order_id` (FK), `gateway` (ENUM: `stripe`, `paypal`, `cod`, `wallet`), `transaction_ref` (UNIQUE), `amount`, `currency`, `status`, `payload_json` (JSON), `verified_at`.
27. **`vendor_wallets`**: `id` (BIGINT PK), `vendor_id` (FK UNIQUE), `pending_balance` (DECIMAL 12,2), `available_balance` (DECIMAL 12,2), `total_withdrawn` (DECIMAL 12,2), `updated_at`.
28. **`transactions`**: `id` (BIGINT PK), `wallet_id` (FK), `type` (ENUM: `credit_escrow`, `release_available`, `commission_fee`, `refund_debit`, `payout_debit`), `amount`, `reference_type`, `reference_id`, `created_at`.
29. **`payouts`**: `id` (BIGINT PK), `vendor_id` (FK), `amount`, `bank_account_json`, `status` (ENUM: `requested`, `approved`, `paid`, `rejected`), `processed_by` (FK NULLABLE), `processed_at`.

### 5.6 Engagement, Shipping, SEO & Governance
30. **`shipping_zones`**: `id` (BIGINT PK), `vendor_id` (FK NULLABLE for platform default), `name`, `regions_json`, `base_rate`, `per_kg_rate`, `free_above_amount`.
31. **`reviews`**: `id` (BIGINT PK), `product_id` (FK), `user_id` (FK), `order_item_id` (FK), `rating` (TINYINT), `title`, `body`, `media_json`, `is_verified_purchase` (BOOLEAN), `created_at`.
32. **`wishlists` & `coupons`**: `wishlists` (`user_id`, `product_id`, `created_at`); `coupons` (`id`, `vendor_id` NULLABLE, `code` UNIQUE, `discount_type`, `discount_value`, `min_spend`, `starts_at`, `ends_at`, `usage_limit`).
33. **`notifications` & `seo_metadata`**: `notifications` (`id`, `user_id`, `type`, `title`, `body`, `action_url`, `read_at`); `seo_metadata` (`id`, `entity_type`, `entity_id`, `meta_title`, `meta_description`, `canonical_url`, `schema_json`, `redirect_from`).
34. **`audit_logs`**: `id` (BIGINT PK), `actor_user_id` (FK), `action`, `entity_type`, `entity_id`, `old_values_json`, `new_values_json`, `ip_address`, `created_at`.

---

## 6. 17-Phase Development Execution Plan

Each phase below defines **Features, Pages, Database Tables, Backend, Frontend, Dependencies, Testing, and Completion Criteria**.

- **PHASE 1 – Research & Product Requirements**: Competitor synthesis (Daraz/Amazon/TikTok/Live/Shopify/Pinterest), PRD, user personas (Buyer, Creator-Vendor, Moderator, Super Admin). *Completion*: Signed-off PRD & KPIs.
- **PHASE 2 – Complete Sitemap & Page Inventory**: All 52 routes mapped, URL slugging rules (`/c/`, `/p/`, `/shop/`, `/reels`, `/live/`). *Completion*: Approved 52-page sitemap.
- **PHASE 3 – UI/UX Design System**: `DESIGN.md`, `tailwind.config.js`, `components/*.html` (buttons, cards, inputs, badges, modals, tables), light/dark tokens. *Completion*: Zero contrast errors in `design-checker`.
- **PHASE 4 – System Architecture**: PHP 8.3 MVC core, PDO wrapper, router, CSRF/XSS/rate-limit middleware, media/WebSocket topology. *Completion*: Base app boots with healthcheck endpoint.
- **PHASE 5 – Database Schema**: 34 MySQL tables, migrations, seeders, foreign keys, fulltext/composite indexes. *Completion*: Clean migration up/down & query explain verification.
- **PHASE 6 – Authentication & Permissions**: Registration, login, social OAuth, RBAC, session hardening, `/login`, `/register`. *Tables*: `users`, `roles`, `permissions`, `user_roles`, `role_permissions`. *Completion*: RBAC unit tests & brute-force rate limit pass.
- **PHASE 7 – Admin & Category Management**: Admin shell, nested unlimited category CRUD, dynamic attribute builder, brand CRUD (`/admin`, `/admin/categories`). *Tables*: `categories`, `category_attributes`, `brands`. *Completion*: Dynamic attributes render on category filters.
- **PHASE 8 – Vendor Management**: Vendor registration, KYC upload, admin approval, custom store URLs, store branding (`/vendor/register`, `/vendor/store`, `/shop/{slug}`, `/admin/vendors`). *Tables*: `vendors`, `stores`. *Completion*: Tenant isolation tests pass 100%.
- **PHASE 9 – Product & Inventory Management**: Simple/variable/digital/bundle products, variant matrix, SKU/barcode, stock reservation, approval workflow (`/vendor/products`, `/admin/products`). *Tables*: `products`, `product_variants`, `product_attribute_values`, `product_images`, `product_videos`, `inventory`. *Completion*: Low-stock alerts & approval queue verified.
- **PHASE 10 – Customer Shopping System**: 19-section Homepage, Mega-menu, Typo-tolerant Search & Autocomplete, PDP, Comparison, Reviews, Q&A, Wishlist (`/`, `/c/{slug}`, `/p/{slug}`, `/search`, `/compare`). *Tables*: `reviews`, `wishlists`, `notifications`. *Completion*: Sub-200ms search response & responsive mobile/desktop parity.
- **PHASE 11 – Cart, Checkout & Payments**: Multi-vendor cart grouping, coupons, guest checkout, Stripe/PayPal/COD integration, webhook verification (`/cart`, `/checkout`, `/checkout/payment`). *Tables*: `orders`, `vendor_sub_orders`, `order_items`, `payments`, `coupons`. *Completion*: Idempotent payment webhook & signature tests pass.
- **PHASE 12 – Orders, Shipping & Finance**: Vendor order splitting, shipping zone calculator, invoice PDF, RMA returns, escrow wallet ledger, payout approvals (`/account/orders`, `/vendor/orders`, `/vendor/finance`, `/admin/finance`). *Tables*: `shipping_zones`, `vendor_wallets`, `transactions`, `payouts`. *Completion*: Escrow hold/release math audited to zero discrepancy.
- **PHASE 13 – Reels Shopping**: 9:16 vertical feed, HLS adaptive video, product timestamp pins, quick-buy drawer, like/comment/save/follow, vendor reel analytics (`/reels`, `/vendor/reels`, `/admin/moderation`). *Tables*: `reels`, `reel_products`, `reel_interactions`. *Completion*: Video upload transcoding & real product checkout attribution verified.
- **PHASE 14 – Live Shopping**: RTMP/WebRTC ingest, LL-HLS playback, WebSocket chat, pinned flash product, live-only discount, moderator tools, replay (`/live`, `/live/{id}`, `/vendor/live`). *Tables*: `live_sessions`, `live_products`, `live_comments`. *Completion*: End-to-end live stream with <4s latency & concurrent chat load test.
- **PHASE 15 – SEO & Marketing**: Dynamic meta/canonical, JSON-LD (Product, Breadcrumb, Organization, Review), XML sitemaps, 301 redirects, SEO audit dashboard (`/admin/seo`, `/admin/cms`). *Tables*: `seo_metadata`. *Completion*: Google Rich Results validation passes.
- **PHASE 16 – Testing & Optimization**: OWASP security scan, SQLi/XSS/CSRF penetration tests, query indexing, image WebP compression, lazy loading, cache warmers. *Completion*: 0 critical/high vulnerabilities, Lighthouse >= 90.
- **PHASE 17 – Deployment**: CI/CD pipeline, DB backup/recovery automation, cron supervisor for video/escrow workers, production monitoring & rollback playbook. *Completion*: Zero-downtime production launch.
