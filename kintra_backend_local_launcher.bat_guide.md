# Kintra Backend & Local Launcher Guide

## What Is Included
- `backend/schema.sql` — Complete 34-table MySQL 8.0 InnoDB schema + initial seed data (Users, RBAC, Vendors, Stores, Categories, Products, Variants, Inventory, Reels, Live Sessions, Orders, Escrow Wallets, Payouts, Reviews, Coupons, Audit Logs).
- `backend/core/Database.php` — Modular PDO wrapper (connects to MySQL 8.0 via `KINTRA_DB_*` env vars, with automatic SQLite/demo fallback for instant local testing).
- `backend/core/Router.php` — Lightweight HTTP router + JSON response helper.
- `backend/middleware/AuthMiddleware.php` — RBAC (`super_admin`, `vendor`, `customer`) and `enforceVendorIsolation()` tenant guard.
- `backend/api/index.php` — REST API endpoints:
  - `GET /api/health`
  - `POST /api/auth/login`
  - `GET /api/categories`
  - `GET /api/products?q=...`
  - `GET /api/live`
  - `GET /api/reels`
  - `POST /api/checkout`
  - `GET /api/vendor/dashboard`
  - `GET /api/admin/dashboard`
- `backend/router.php` — Serves both `/api/*` and all 66 HTML screens + `/images/*`.
- `start-kintra.bat` — One-click Windows launcher.

## How to Run Locally (Windows)
1. Export the project ZIP from the Stitch canvas toolbar (**Export -> ZIP**) and extract it.
2. Make sure **PHP 8.2/8.3+** is installed (XAMPP / Laragon / standalone PHP).
3. Double-click `start-kintra.bat`.
   - If MySQL (`root` without password) is running, it automatically imports `backend/schema.sql`.
   - Otherwise it runs in zero-config local mode and opens `http://127.0.0.1:8080/` in your browser.
