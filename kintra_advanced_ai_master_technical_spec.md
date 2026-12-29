# Kintra — Advanced AI Master Technical Specification

> **Purpose**: Single-source-of-truth engineering specification for AI coding agents and senior engineers taking over **Kintra** (Multi-Vendor Social Commerce Marketplace). Reading this document gives full context on architecture, database, Pure PHP 8.3 backend, 66-screen frontend, design tokens, and exact next-step implementation rules.

---

## 1. Stack & Architectural Invariants

| Layer | Technology / Standard | Strict Rules |
| :--- | :--- | :--- |
| **Backend** | **Pure PHP 8.3** (framework-free modular MVC) | `declare(strict_types=1);` in every file. No Laravel/Symfony. Namespaces: `Kintra\Core`, `Kintra\Middleware`, `Kintra\Controllers`. |
| **Database** | **MySQL 8.0+** (InnoDB, `utf8mb4_unicode_ci`) | PDO with `ATTR_EMULATE_PREPARES => false`. Automatic SQLite/demo fallback in `Database::connect()` when MySQL is unavailable locally. |
| **Frontend** | **HTML5 + Tailwind CSS + Vanilla JS** | 66 self-contained screens (33 Desktop `1280px` + 33 Mobile `390px`). Inline UI scripts only; no external build step required. |
| **Launcher** | **`start-kintra.bat`** (Windows) | Runs `php -S 127.0.0.1:8080 -t . backend/router.php` and auto-imports `backend/schema.sql` if `mysql` CLI is available. |
| **Assets** | **Local `/images/*.jpg`** (12 files) | Never use external image URLs (`unsplash`, etc.). Always reference local `/images/...`. |

---

## 2. Workspace Structure

```text
/
├── start-kintra.bat              # One-click Windows local server & DB importer
├── DESIGN.md                     # Semantic color, typography & layout contract
├── tailwind.config.js            # Shared Tailwind theme tokens
├── components/                   # Reusable HTML sticker sheets (badge, button, card, input-field)
├── images/                       # 12 local product, live studio & reel images
├── docs/
│   ├── SYSTEM_BLUEPRINT.md       # 17-Phase roadmap & 52-route product blueprint
│   ├── HANDOFF_PROMPT.md         # Copy-paste continuation prompt
│   └── AI_MASTER_SPEC.md         # This advanced AI master specification
├── backend/
│   ├── README.md                 # Local setup & endpoint quickstart
│   ├── schema.sql                # Complete 34-table MySQL 8.0 schema + seed data
│   ├── router.php                # PHP built-in server router (/api/* + static HTML/images)
│   ├── api/index.php             # Front controller dispatching all REST routes
│   ├── core/
│   │   ├── Database.php          # PDO MySQL + SQLite fallback singleton
│   │   └── Router.php            # Regex route matcher, JSON & security headers helper
│   ├── middleware/
│   │   └── AuthMiddleware.php    # Session/Bearer RBAC + enforceVendorIsolation()
│   └── controllers/
│       ├── AuthController.php
│       ├── CatalogController.php
│       ├── SocialCommerceController.php
│       ├── OrderCheckoutController.php
│       ├── VendorController.php
│       ├── AdminController.php
│       └── B2bMessagingController.php
└── screens/                      # 66 HTML screens (33 desktop + 33 mobile-*)
```

---

## 3. Pure PHP 8.3 REST API Contract

| Method | Endpoint | Controller::Method | Auth / Role | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/health` | Inline Closure | Public | Service & DB connection status (`mysql_connected` / `sqlite_local` / `json_demo`) |
| `POST` | `/api/auth/register` | `AuthController::register` | Public | Register `customer` or `vendor`, assign `user_roles`, return Bearer token |
| `POST` | `/api/auth/login` | `AuthController::login` | Public | Verify password hash, start session, return user + Bearer token |
| `GET` | `/api/auth/me` | `AuthController::me` | Authenticated | Return current session/token user |
| `POST` | `/api/auth/logout` | `AuthController::logout` | Authenticated | Destroy PHP session |
| `GET` | `/api/categories` | `CatalogController::categories` | Public | Active hierarchical category tree |
| `GET` | `/api/brands` | `CatalogController::brands` | Public | Active & featured brands |
| `GET` | `/api/products` | `CatalogController::products` | Public | Approved products (`?q=...` search, `?flash=1` flash deals) |
| `GET` | `/api/products/{slug}` | `CatalogController::productDetail` | Public | PDP details + variants + `inventory.stock_qty` |
| `GET` | `/api/reels` | `SocialCommerceController::reels` | Public | Published 9:16 shoppable reels |
| `POST` | `/api/reels/{id}/interact` | `SocialCommerceController::interactReel` | Public/User | Record `like`, `save`, `share`, or `comment` |
| `GET` | `/api/live` | `SocialCommerceController::liveSessions` | Public | Active & scheduled live shopping rooms |
| `POST` | `/api/live/{id}/comments` | `SocialCommerceController::postLiveComment` | Public/User | Post XSS-escaped live stream chat comment |
| `POST` | `/api/cart/calculate` | `OrderCheckoutController::calculateCart` | Public | Subtotal, coupon (`KINTRA10`), shipping & grand total |
| `POST` | `/api/checkout` | `OrderCheckoutController::checkout` | Public/User | Multi-vendor checkout, 8% commission calc, escrow hold |
| `GET` | `/api/orders/{orderNumber}/track` | `OrderCheckoutController::trackOrder` | Public/User | Multi-vendor split parcel tracking |
| `POST` | `/api/returns` | `OrderCheckoutController::submitReturn` | `customer`, `vendor`, `super_admin` | Submit RMA return & freeze escrow |
| `GET` | `/api/vendor/dashboard` | `VendorController::dashboard` | `vendor`, `super_admin` | Tenant-isolated GMV & wallet balances |
| `POST` | `/api/vendor/products` | `VendorController::saveProduct` | `vendor`, `super_admin` | Create/update vendor product (`approval_status = pending`) |
| `POST` | `/api/vendor/payouts` | `VendorController::requestPayout` | `vendor`, `super_admin` | Request withdrawal (min `$20.00`) |
| `GET` | `/api/admin/dashboard` | `AdminController::dashboard` | `super_admin` | Platform GMV, active vendors, live streams, escrow held |
| `POST` | `/api/admin/escrow/release` | `AdminController::releaseEscrow` | `super_admin` | Release sub-order escrow to vendor `available_balance` |
| `GET` | `/api/admin/rbac` | `AdminController::rbacMatrix` | `super_admin` | Return RBAC roles & permissions matrix |
| `POST` | `/api/b2b/rfq` | `B2bMessagingController::submitRfq` | Public/User | Submit B2B bulk quote request (min qty 10+) |
| `POST` | `/api/messages` | `B2bMessagingController::sendMessage` | Authenticated/User | Buyer-vendor messaging |
| `GET` | `/api/affiliate/stats` | `B2bMessagingController::affiliateStats` | Public/Creator | Creator clicks, conversions & commission earned |

---

## 4. Database Schema (34 Tables) & State Machines

1. **Identity & RBAC**: `users`, `roles` (`super_admin`, `moderator`, `vendor`, `customer`), `permissions`, `role_permissions`, `user_roles`, `vendors`, `stores`.
2. **Catalog & Attributes**: `categories` (self-referencing `parent_id`), `category_attributes` (`options_json`), `brands`, `products` (`FULLTEXT` on `title`, `description_html`), `product_variants`, `product_attribute_values`, `product_images`, `product_videos`, `inventory` (`stock_qty`, `reserved_qty`).
3. **Social Commerce**: `reels`, `reel_products` (`timestamp_start_sec`, `pin_x`, `pin_y`), `reel_interactions`, `live_sessions`, `live_products`, `live_comments`.
4. **Orders, Escrow & Finance**: `orders` -> `vendor_sub_orders` -> `order_items`, `payments`, `vendor_wallets` (`pending_balance`, `available_balance`, `total_withdrawn`), `transactions`, `payouts`.
5. **Governance & SEO**: `shipping_zones`, `reviews`, `wishlists`, `coupons`, `notifications`, `seo_metadata`, `audit_logs`.

### Critical Business Rules for AI Agents
- **Multi-Tenant Isolation**: Every vendor query MUST call `AuthMiddleware::enforceVendorIsolation($user)` and filter by `WHERE vendor_id = :vendor_id`.
- **Escrow Lifecycle**: On paid checkout, `net_vendor_earning` credits `vendor_wallets.pending_balance`. Funds move to `available_balance` ONLY after `delivered_at + return_window_days` with zero open disputes.
- **No Trust in Client Prices**: Always recalculate `unit_price`, `subtotal`, `commission_amount`, and `grand_total` server-side from `product_variants.price`.

---

## 5. Design System & Frontend Parity Contract (66 Screens)

- **Light-First + Dark Mode**: Default Warm Ivory surface (`light-surface`) with Forest Teal primary (`light-primary`) and Burnt Amber accents (`light-secondary`). Every screen includes `#theme-toggle` toggling `.dark` on `<html>`.
- **Typography**: `Bitter` (display/headings), `Plus Jakarta Sans` (UI/body), `Spline Sans Mono` (SKUs, prices, countdowns with `tabular-nums`).
- **Desktop (`1280px`) & Mobile (`390px`) Parity**: Every desktop screen in Flows 1–4 has an exact `mobile-*` counterpart in Flow 5 with a compact sticky mobile header and fixed bottom navigation bar (`pb-24` on `<body>`).

---

## 6. AI Execution Playbook (Remaining Production Tasks)

When asked to complete production readiness, execute in this order:
1. **Wire Frontend Screens to `/api/*`**: Add clean `fetch('/api/...')` handlers to forms, search bars, cart/checkout, and vendor/admin tables in `screens/**/*.html` while preserving all existing Tailwind markup and dark-mode toggles.
2. **Full PDO Transactions**: Upgrade `OrderCheckoutController::checkout()`, `VendorController`, and `AdminController` to execute atomic `BEGIN / COMMIT / ROLLBACK` MySQL transactions across `orders`, `vendor_sub_orders`, `order_items`, `inventory`, `vendor_wallets`, and `transactions`.
3. **Security Hardening**: Add CSRF token validation on all `POST/PUT/DELETE` routes, token-bucket rate limiting on `/api/auth/login` and `/api/checkout`, and magic-byte upload validation.
4. **Workers & Real-Time Media**: Implement `backend/cron/release_escrow.php`, Stripe/PayPal webhook signature verification, and RTMP/LL-HLS + WebSocket live chat integration.
