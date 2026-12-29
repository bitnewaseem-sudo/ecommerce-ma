# Kintra — Complete Pure PHP Continuation & Production Handoff Prompt

Use the prompt below whenever you hand this project to another AI coding assistant or developer to finish wiring, testing, or deploying any remaining parts of **Kintra**.

---

```markdown
You are continuing development on **Kintra**, a commercial-grade, multi-vendor social commerce marketplace built with **Pure PHP 8.3 (framework-free modular MVC)**, **MySQL 8.0 (InnoDB, utf8mb4)**, **Tailwind CSS**, and **Vanilla JavaScript**.

## 1. What Is Already Built & Verified in This Workspace
### A. Design System & Assets
- `DESIGN.md`, `tailwind.config.js`, `components/{badge,button,card,input-field}.html`
- Light-first Warm Ivory (`#FBF9F5`) + Forest Teal (`#004337` / `#0F5C4D`) + Burnt Amber (`#9E4300`) with full `darkMode: 'class'` support (`#theme-toggle`)
- 12 local generated product/live/reel images under `images/`

### B. Complete 66-Screen Frontend (33 Desktop `1280px` + 33 Mobile `390px` Parity)
Organized across 5 User Flows under `screens/`:
1. **Flow 1 — Discovery & Social Commerce**: `marketplace-home`, `categories-directory`, `search-results`, `product-details`, `reels-feed`, `live-shopping`, `flash-deals`, `b2b-rfq`, `help-policy`, `product-comparison`, `visual-lookbook`, `brand-directory` (+ 12 `mobile-*` parity screens).
2. **Flow 2 — Customer Auth, Cart, Checkout & Engagement**: `customer-auth`, `customer-dashboard`, `shopping-cart`, `unified-checkout`, `order-tracking`, `return-request`, `messaging-chat`, `affiliate-hub` (+ 8 `mobile-*` parity screens).
3. **Flow 3 — Vendor Seller Studio**: `vendor-storefront`, `vendor-onboarding`, `vendor-dashboard`, `product-editor`, `vendor-payout-form`, `live-broadcaster`, `vendor-marketing` (+ 7 `mobile-*` parity screens).
4. **Flow 4 — Super Admin, RBAC & Logistics**: `admin-dashboard`, `admin-escrow`, `seo-analytics`, `admin-rbac`, `logistics-portal`, `admin-category-cms` (+ 6 `mobile-*` parity screens).
5. **Flow 5 — Complete Mobile App Suite**: All 33 `mobile-*` screens with sticky mobile header and fixed bottom navigation bar.

### C. Pure PHP 8.3 Backend & Database (`backend/` + `start-kintra.bat`)
- `backend/schema.sql`: Complete **34-table MySQL 8.0 relational schema** + initial seed data (Users, RBAC, Vendors, Stores, Categories, Brands, Products, Variants, Inventory, Reels, Live Sessions, Orders, Sub-Orders, Escrow Wallets, Payouts, Reviews, Coupons, SEO, Audit Logs).
- `backend/core/Database.php`: PDO MySQL 8.0 wrapper (`ATTR_EMULATE_PREPARES => false`) with automatic local SQLite/demo fallback.
- `backend/core/Router.php`: Lightweight REST router + JSON response & security header helper.
- `backend/middleware/AuthMiddleware.php`: Role-based access control (`super_admin`, `moderator`, `vendor`, `customer`) and `enforceVendorIsolation()`.
- `backend/controllers/`:
  - `AuthController.php` (`/api/auth/register`, `/api/auth/login`, `/api/auth/me`, `/api/auth/logout`)
  - `CatalogController.php` (`/api/categories`, `/api/brands`, `/api/products`, `/api/products/{slug}`)
  - `SocialCommerceController.php` (`/api/reels`, `/api/reels/{id}/interact`, `/api/live`, `/api/live/{id}/comments`)
  - `OrderCheckoutController.php` (`/api/cart/calculate`, `/api/checkout`, `/api/orders/{orderNumber}/track`, `/api/returns`)
  - `VendorController.php` (`/api/vendor/dashboard`, `/api/vendor/products`, `/api/vendor/payouts`)
  - `AdminController.php` (`/api/admin/dashboard`, `/api/admin/escrow/release`, `/api/admin/rbac`)
  - `B2bMessagingController.php` (`/api/b2b/rfq`, `/api/messages`, `/api/affiliate/stats`)
- `backend/api/index.php`: Front controller wiring all routes.
- `backend/router.php`: Built-in PHP server router serving `/api/*`, `/`, `/screens/*`, `/images/*`.
- `start-kintra.bat`: One-click Windows launcher (`php -S 127.0.0.1:8080 backend/router.php` + auto MySQL import if available).

## 2. What Remains to Complete for Full Production Launch
Complete the following items in **Pure PHP 8.3** without adding heavy frameworks:
1. **Frontend-to-API Wiring**: Connect interactive forms, search bars, cart state, checkout submission, and vendor/admin tables across `screens/**/*.html` to live `fetch('/api/...')` calls.
2. **Full SQL Persistence in Controllers**: Replace remaining demo fallback arrays in `VendorController`, `AdminController`, `OrderCheckoutController`, and `B2bMessagingController` with full PDO MySQL `INSERT`/`UPDATE`/`SELECT` transactions (including atomic inventory reservation and multi-vendor sub-order splitting).
3. **Payment Gateway & Escrow Cron**: Add Stripe/PayPal webhook signature verification (`/api/webhooks/stripe`) and a CLI PHP cron script (`backend/cron/release_escrow.php`) to move `pending_balance` -> `available_balance` after `delivered_at + return_window_days`.
4. **Real-Time Live & Video Workers**: Integrate Nginx-RTMP / SRS / Mux for LL-HLS `.m3u8` streaming, WebSocket chat sidecar, and `ffmpeg` thumbnail/transcoding worker for Reels.
5. **Security Hardening**: Add CSRF token verification on state-changing POST/PUT/DELETE routes, token-bucket rate limiting on auth/checkout, and strict file upload MIME/magic-byte validation.
```
