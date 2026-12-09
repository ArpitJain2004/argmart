# ARGmart

Multi-category e-commerce platform for ARGmart, starting with Palm Olympia Society, Greater Noida (West). It has a customer website, a no-code admin portal, and (in later stages) an AI product assistant.

**Build status: Stages 1–3 of 10 complete.**

| Stage | Scope | Status |
|---|---|---|
| 1 | Architecture, full database, design system, data-driven homepage, shop/category/search/product pages, policy pages | ✅ Done |
| 2 | Customer registration, password + mobile-OTP login, password reset, profile, addresses, privacy (DPDP), complaints | ✅ Done |
| 3 | Admin login with mandatory 2FA, roles & permissions, dashboard, website settings, homepage sections, banners, pages, admin users, activity log, customers, grievances | ✅ Done |
| — | **Design v2 + Price Match** (pulled forward from Stage 5): new look, Price Match page, "found it cheaper?" reports, admin Price Match Console for recording app prices with evidence | ✅ Done |
| 4 | Catalogue / category / brand / product management, image upload, bulk Excel/CSV upload | Next |
| 5 | AI product assistant, competitor prices (manual/CSV/licensed only), pricing recommendations | |
| 6 | Inventory, purchases, suppliers, batches & expiry (FEFO, FSSAI shelf-life rule) | |
| 7 | Cart, checkout, orders, delivery, GST invoices, coupons | |
| 8 | Payment gateway, webhooks, refunds, COD reconciliation | |
| 9 | ARG Infotel Wi-Fi customers and voucher issue | |
| 10 | Reports, compliance tools, backups, deployment hardening | |

The database already contains the tables for **all ten stages**, so later stages add screens and logic without restructuring data.

---

## Tech stack

| Layer | Choice | Why |
|---|---|---|
| Web app | **Next.js 15** (App Router, React 19, TypeScript) | One codebase for the customer site, admin portal and server APIs; server-rendered pages are fast and SEO-friendly |
| Styling | **Tailwind CSS 4** with an ARGmart design system (`src/app/globals.css`) | Consistent look, small CSS |
| Database | **PostgreSQL 16** | Relational, foreign keys, transactions, check constraints |
| ORM / migrations | **Drizzle ORM** + drizzle-kit | Type-safe SQL, plain SQL migration files in `drizzle/` |
| Passwords | **Argon2id** (`@node-rs/argon2`) | Current OWASP recommendation |
| Admin 2FA | TOTP (`otplib`) — Google/Microsoft Authenticator | Secrets encrypted with AES-256-GCM |
| Validation | **zod** on every server action | Server-side validation of all input |

### Folder structure

```
drizzle/                 SQL migrations (schema + integrity constraints)
scripts/                 migrate, bootstrap, seed-demo, wipe-demo
src/
  app/
    (store)/             Customer website (home, shop, category, product, search, pages, account…)
      (auth)/            Login, register, forgot/reset password, verify email
      account/           My account (orders, vouchers, payments, addresses, profile, support, privacy)
    admin/
      (auth)/            Admin login, 2FA set-up/verify, forced password change
      (panel)/           Admin portal (dashboard, settings, homepage, banners, pages, users, roles, activity, customers, grievances)
  components/            UI kit, store components, admin components
  db/schema/             Database tables, one file per domain
  lib/
    actions/             Server actions (all permission checks happen here)
    auth/                Customer & admin sessions, passwords, TOTP
    catalog.ts           Product listing/search queries
    permissions.ts       Permission list and default roles
tests/                   End-to-end browser tests
```

### Database (88 tables)

Grouped by domain in `src/db/schema/`:

- **auth.ts** — customers, customer_addresses, consent_records, privacy_requests, customer_sessions, roles, permissions, role_permissions, admin_users, admin_sessions, auth_tokens, rate_limits, admin_activity_logs
- **catalog.ts** — catalogues, categories (any depth, with spec templates), brands, tax_rates, products, product_compliance_declarations (Legal Metrology), product_variants (SKU level), product_images (with source & rights fields), product_specifications, product_price_history, price_approval_requests, search_synonyms
- **inventory.ts** — stock_locations, suppliers, inventory, purchase_entries, purchase_entry_items, inventory_batches (expiry), stock_movements, stock_reservations
- **delivery.ts** — delivery_zones, societies, pincodes, delivery_slots, delivery_assignments
- **orders.ts** — carts, cart_items, wishlists, coupons, orders, order_items, order_status_history, order_notes, coupon_redemptions, invoice_sequences, invoices, invoice_items, payments, payment_events, refunds, returns
- **wifi.ts** — wifi_plans, wifi_customers, wifi_subscriptions, wifi_payments, vouchers, voucher_redemptions
- **ai.ts** — competitor_sources (with which apps show on the website), competitor_products, competitor_prices, price_match_requests, ai_product_search_history, ai_price_recommendations
- **catalogue-import.ts** — catalogue_import_jobs, catalogue_items (staging / pending approval)
- **catalog-ai.ts** — product_sources, source_products, product_prices, product_approvals, ai_processing_logs, image_verification_logs, duplicate_matches, supplier_catalogs
- **cms.ts** — banners, homepage_sections, reviews (shown only when real and approved), cms_pages, cms_page_versions, website_settings, grievance_tickets, grievance_messages, notifications_log, data_breach_incidents, dark_pattern_audits, backups_log

Rules enforced **by the database itself** (`drizzle/0001_integrity_constraints.sql`):
- selling price ≤ MRP;
- stock can never go negative, and reserved stock can never exceed on-hand stock;
- a confirmed Wi-Fi payment can produce each voucher sequence only once (unique `wifi_payment_id + sequence`);
- a voucher can be applied to only one live order.

Money is stored in **paise (integers)**, never floating point. Timestamps are stored in UTC and shown in IST.

`docs/schema.sql` is a full schema dump for reference.

---

## Running it locally

**You need:** Node.js 20 or newer, and PostgreSQL 14 or newer.

```bash
# 1. Install packages
npm install

# 2. Create a database
createuser -P argmart            # choose a password
createdb -O argmart argmart

# 3. Configure
cp .env.example .env.local
#    Fill in DATABASE_URL, ENCRYPTION_KEY (command is in the file),
#    APP_URL, and SUPERADMIN_NAME / SUPERADMIN_EMAIL / SUPERADMIN_PASSWORD

# 4. Create tables, roles, settings, policy pages, starter catalogue and homepage
npm run setup

# 5. (Optional) load demo products to preview the site — fictional brands and prices
npm run db:seed-demo

# 6. Start
npm run dev            # development, http://localhost:3000
# or
npm run build && npm start   # production
```

### On Windows (step by step)

1. **Install Node.js 20 LTS or newer** from nodejs.org (tick "Add to PATH").
2. **Install PostgreSQL 16** from postgresql.org/download/windows. Remember the password you set for the `postgres` user. Add `C:\Program Files\PostgreSQL\16\bin` to your PATH (needed for `psql`, and for `pg_dump` / `pg_restore` used by backups).
3. **Unzip** this project to a short path, e.g. `C:\argmart` (long paths can break `npm install`).
4. Open **PowerShell** in that folder and run:
   ```powershell
   npm install
   psql -U postgres -c "CREATE USER argmart WITH PASSWORD 'choose-a-password';"
   psql -U postgres -c "CREATE DATABASE argmart OWNER argmart;"
   copy .env.example .env.local
   notepad .env.local
   ```
   In `.env.local` set at least `DATABASE_URL=postgres://argmart:choose-a-password@localhost:5432/argmart`, `APP_URL=http://localhost:3000`, `ENCRYPTION_KEY` and `BACKUP_ENCRYPTION_KEY` (any long random text — e.g. run `node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"` twice), and the `SUPERADMIN_*` lines. Set `BACKUP_DIR=C:\argmart-backups`. Add `ANTHROPIC_API_KEY` only when you have one.
5. Create everything and start:
   ```powershell
   npm run setup
   npm run catalogue:taxonomy
   npm run dev
   ```
   Open http://localhost:3000 (shop) and http://localhost:3000/admin/login (admin).
6. **Your 203 real products:** run `npm run catalogue:import-real` once — they appear in Admin → Products & Catalogue → AI Catalog Manager → Pending approval, each with its BigBasket reference price filled in.
7. Optional demo products (fictional): `npm run db:seed-demo` (remove later with `npm run db:wipe-demo`).

Notes: backups use `pg_dump` and the `tar` built into Windows 10/11. The browser tests (`tests/*.mjs`) expect Google Chrome at `/usr/bin/google-chrome`; on Windows change `executablePath` to `C:\Program Files\Google\Chrome\Application\chrome.exe`.

### What's in this folder

| Folder / file | What it is |
|---|---|
| `src/app/(store)` | Customer website (home, shop, search, product, cart, checkout, account, orders, vouchers, policies) |
| `src/app/admin` | Admin portal (dashboard, orders & UPI payments, products, stock, price match, AI Catalog Manager, Wi-Fi & vouchers, settings, backups, users) |
| `src/lib/actions`, `src/app/**/route.ts` | Backend: server actions (forms) and API routes (downloads, exports, media) |
| `src/lib` | Business logic: auth, payments (UPI/COD), orders, stock, vouchers, AI Catalog pipeline, backups, audit log |
| `src/db/schema`, `drizzle/` | Database schema (Drizzle ORM) and SQL migrations; `docs/schema.sql` is the full schema in one file |
| `src/components`, `src/app/globals.css` | React components and styling (Tailwind CSS) |
| `public/` | Images, icons, logos |
| `scripts/` | Setup, taxonomy, real-products import, sync, backup/restore |
| `tests/` | End-to-end browser tests |
| `preview-demo/` | Source of the single-file "Try it" preview (separate from the real app) |
| `.env.example` | Settings template — copy to `.env.local`; never share `.env.local` |

### First admin sign-in

1. Go to **/admin/login** and sign in with `SUPERADMIN_EMAIL` / `SUPERADMIN_PASSWORD`.
2. Scan the QR code with Google Authenticator or Microsoft Authenticator and enter the 6-digit code. **2FA is mandatory for every admin.**
3. Choose a new password (at least 10 characters).
4. Open **Website settings** and fill in the legal name, address, GSTIN, FSSAI number, customer-care contacts and Grievance Officer. The dashboard shows a red warning until these are filled.

Add other staff under **Admin users**. They get a one-time temporary password and must set up their own 2FA.

### Emails and SMS during development

No email/SMS provider is connected yet. In development, verification links, password-reset links and OTPs are **printed in the server console**. In production they are logged as "skipped" until a provider is configured (see `src/lib/notify.ts`).

---

## Scripts

| Command | What it does |
|---|---|
| `npm run setup` | Migrate + bootstrap (safe to re-run) |
| `npm run db:migrate` | Apply pending migrations — run on every deploy |
| `npm run db:bootstrap` | Sync permissions/roles; create first Super Admin, default settings, tax rates, policy pages, Palm Olympia delivery zone, starter catalogue and homepage — only what is missing |
| `npm run db:seed-demo` | Load 42 demo products (SKUs start with `DEMO-`) |
| `npm run db:wipe-demo` | Remove all demo products and brands (refuses if any were ordered) |
| `npm run db:reset-homepage` | Replace homepage sections with the default (design v2) layout |
| `npm run db:generate` | Create a new migration after changing `src/db/schema` |
| `npm run typecheck` | TypeScript check |
| `npm run lint` | ESLint |
| `npm run catalogue:taxonomy` | Create/arrange the 16 grocery sections and their subcategories (never deletes; old empty sections are hidden) |
| `npm run catalog:sync` | Sync all enabled + connected sources now and process the queue (for cron; `catalogue:run` is an alias) |
| `npm run backup` / `npm run backup:restore` | Make a verified encrypted backup now / restore one (see Backups) |
| `npm run catalogue:import-real` | Load the 203 researched real products into the review queue + write the Excel to complete |
| `npm run test:e2e:backups` | 22 checks for backups and the return & refund flow — **throwaway database only** |
| `npm run test:e2e:concurrency` | 16 multi-user checks (customers racing for the last units, double-submit, same UTR, two admins at once, 60 parallel visitors) — **throwaway database only** |
| `npm run test:e2e:catalog-ai` | 50 checks for the AI Catalog Manager (the 15 spec test cases) using local stand-ins for an authorised feed, a photo server and the Claude API — **throwaway database only**; start the server with the env shown at the top of `tests/e2e-catalog-ai.mjs` |
| `npm run test:e2e:offline` | 45 checks for offline (phone / visit) orders: validation, tower/floor/flat, stock, account link, UPI check, cancel, typo/Hindi-word search, items not in the catalogue |
| `npm run start:cluster` | production server on all CPU cores (after `npm run build`) |
| `npm run test:e2e` | 55 browser checks (needs the app on :3000, Chrome, and a freshly bootstrapped database for the admin suite) |

---

## Price Match — how it works

- Competitor prices are **only** what your team records in **Admin → Price Match Console** (app, price, pack size, time checked, evidence), or later a CSV import or licensed feed. The website never estimates or scrapes prices.
- A recorded price shows on the website for the freshness window (default 3 days, Website settings → Price Match). After that the item shows "re-check due" instead of an old number.
- Only like-for-like comparisons: the console requires confirming the same brand and pack size.
- Customers can report a lower price from the Price Match page. Accepting a report records the decision; the selling price never changes automatically.
- Choose which apps appear as columns (Blinkit, Zepto and Flipkart Minutes by default) in the console.
- The customer reviews section stays hidden until real, admin-approved reviews exist. Savings figures are calculated from recorded checks, never typed in.
- The homepage headline ("same price as Blinkit, Zepto & Flipkart Minutes") is editable in Homepage sections. Comparative price claims must be true; keep checks up to date.

## AI Catalog Manager — how it works

Admin → Products & Catalogue → **AI Catalog Manager** (`/admin/catalog-ai`; the old `/admin/catalogue-import` page redirects here). 13 pages: Overview · Product sources · Automatic import · Product discovery · Import history · Pending approval · Imported products · Image verification · Duplicates · Price management · AI settings · Error logs · Scheduled jobs.

**Pipeline (per product, each step independent — a failed AI call or photo never fails the product):**
1. **Ingest** from a source → one staging record per real product (`catalogue_items`), the source's own record kept separately (`source_products`), every price seen kept in `product_prices` (MRP / source selling / supplier / cost / suggested / approved).
2. **Barcode enrichment** — GS1 DataKart and Open Food Facts (only if those sources are enabled + connected). Never overwrites data already there.
3. **AI listing text** (Claude) — name, short/long description, highlights, SEO title/description, search keywords, category. Facts only: the prompt forbids invented ingredients, nutrition, certifications or claims; missing facts stay blank.
4. **Photo** — only from a source that came with usage rights (authorised feed with a licence note, Open Food Facts by exact barcode, or your own upload). Downloaded, checked with Claude vision against brand + name + pack size → *Verified* / *Needs review* / *Rejected*; no photo → *No image found*. Without an AI key every photo waits for a person. Never generated, never "similar-looking".
5. **Duplicates** — same barcode, same brand+name+size, or a close name with the same size → Duplicate manager. One main product is kept; "update MRP" changes MRP with price history, never the selling price.
6. **Price suggestion** — default rule: the **reference price** (BigBasket listing / retailer partner feed) is used as the ARGmart price, capped at MRP; if there is no reference price, your cost or supplier price + category/default margin. Other rules: cost + margin only, or manual. A suggested price goes live only when you approve it, and approved prices are never changed by later syncs.
7. **Pending approval** — nothing reaches the website until an admin approves (one by one, or *bulk approve* of items that have every required field: category, MRP + source, price ≤ MRP and ≥ cost). GST rate, HSN, manufacturer and consumer-care details are optional. Approved prices are locked; later syncs only record new observations.

**Sources** (`/admin/catalog-ai/sources`) — a source shows *Connected* only after it is configured **and** a live test succeeded:
| Source | Needs |
|---|---|
| Supplier / own Excel & CSV | nothing (template on the Discovery page) |
| Authorised distributor feed | distributor's permission (recorded: who + reference), feed URL (JSON/CSV over HTTPS), optional token env var |
| Manufacturer catalogue | brand's written permission for data + photos, feed URL |
| Blinkit / BigBasket / JioMart | **only** an authorised partner/seller/affiliate data feed and recorded permission. They have no public catalogue API; the app never scrapes, logs in, or bypasses CAPTCHAs/anti-bot measures. Their prices are reference only. |
| Open Food Facts | enable it; open data by barcode (photos CC BY-SA, attribution stored); needs outbound HTTPS to `world.openfoodfacts.org` |
| GS1 India DataKart | subscription + `GS1_DATAKART_API_URL`, `GS1_DATAKART_API_KEY` |

**Automation** — Automatic import settings: on/off, daily/weekly/manual (default daily 02:00 IST), sections, max per run, batch size, retries, AI text / AI photo check on-off, model and hourly AI limit, margins per section, pause/resume. A background worker inside the server (no Redis needed) processes the queue every 20 s and starts scheduled syncs; Postgres locks ensure only one server works at a time and each schedule slot runs once. Failed items retry after 1, 2, 4… minutes up to the limit. Turn the worker off with `CATALOG_WORKER=off` and use cron instead: `30 2 * * * cd /app && npm run catalog:sync`.

**Claude API** — set `ANTHROPIC_API_KEY` on the server (never in the browser; the AI settings page only shows whether it is set). Model and hourly limit are in Automatic import settings (default `claude-sonnet-5-5`). Every call is logged in `ai_processing_logs` (tokens, time, errors). Without a key everything still works; AI text is skipped and photos wait for a person.

## Backups (automatic, encrypted)

- **Automatic:** the production server makes one backup a day (2–5 am IST) and catches up if a night was missed. Set `BACKUP_AUTO=off` only if a cron job runs `npm run backup -- --cron` instead.
- **What's in it:** the whole database (customers, orders, payments, stock, vouchers, Wi-Fi, settings) plus uploaded photos, in one file encrypted with AES-256-GCM using `BACKUP_ENCRYPTION_KEY`. **Keep a copy of that key offline** — without it no backup can be opened.
- **Checked every time:** each backup is decrypted again and read by `pg_restore` before it is marked "Verified".
- **Kept:** last 14 daily + 12 monthly (`BACKUP_KEEP_DAILY`, `BACKUP_KEEP_MONTHLY`). Optional off-site copy to any S3-compatible storage (`BACKUP_S3_*`).
- **Admin → Settings → Backups:** last good backup, "Back up now", history and download (Super Admin / backups permission only; downloads are logged).
- **Restore:** `npm run backup:restore -- --file <file.argbak> --to <spare database url> --media ./uploads-restore` — always into a spare database first; the live database needs `--i-understand`.

## Offline orders (phone call or visit)

Admin → Orders → **New offline order** (`/admin/orders/new`, needs *orders.edit*: Super Admin, Order Manager).

1. Choose **Phone call** or **Visit**.
2. Type the buyer's mobile and press **Find**: if they have an ARGmart account or ordered before, name, tower, floor and flat fill in. Name, **tower, floor and flat are required**; the society is picked from the list.
3. Type what the buyer asked for — the list shows matching product names from the catalogue as you type (↑ ↓ and Enter to add). The search forgives typos ("basmatti", "aata") and understands everyday Hindi grocery words (chawal → rice, cheeni → sugar, doodh → milk, sarson tel → mustard oil …; list in `src/lib/product-search.ts`). Quantity can't go above free stock. Prices, GST and delivery charge are the website's (delivery charge can be waived).
   **Item not in the catalogue?** Click "Add an item that isn't in our catalogue" (or "Not in the list? Add …" under the search): name, pack size, price each (GST included), quantity and GST rate. It goes on the order and invoice lines marked *Not in catalogue*; no stock is held for it (migration `0009_custom_order_items`: `order_items.variant_id` optional, `is_custom`).
4. Delivery slot (or "as soon as possible") and payment: **cash / pay on delivery**, or **already paid by UPI** with the UTR — that goes to the Payment Manager's UPI check list like a website payment.
5. **Save order** → same order-number series, stock held, timeline note "Offline order (phone call) entered by …", activity log. From there it moves through confirm → packing → delivery like any order.

If the mobile matches an ARGmart account you can tick "Show this order in their account"; otherwise the order has no account (allowed only for phone/visit orders — the database refuses a website order without one). Orders list: "Phone / visit orders" filter, a badge on each, and search by name, mobile, tower or flat.

Tables: migration `0008_offline_orders` adds `orders.channel` (online | phone | visit), `created_by_admin_id`, `offline_ref` (one-time form token, so a double click can't create two orders) and makes the account link optional for offline orders. Migration `0007_remove_competitor_pricing` removed the Competitor Price Intelligence module (the older Price Match feature is unchanged).

## Sales dashboard

Admin → **Sales dashboard** (`/admin/reports`, permission *reports.view*: Super Admin, Catalogue, Inventory and Payment managers; also a button on the admin home).
Opens on the **current month** (India time); switch to a **day**, another **month** or a **year** (`?d=2026-11-26`, `?m=2026-11`, `?y=2026`), use ‹ › for previous/next.
Every figure is compared with the previous period (▲/▼ %).

- Orders received · delivered (count and ₹) · total order value · average order · vouchers used (count and ₹) · coupons · items sold · customers who ordered (first-time / repeat) · new sign-ups
- Orders and order value per hour / day / month (bar charts with hover, plus a table), order status split, money in (UPI received, cash collected, cash still to collect, UPI waiting for check, refunds paid, return requests)
- Discounts & charges (vouchers, coupons, saving vs MRP, delivery charges), **GST on delivered orders** (taxable, CGST, SGST, IGST — by delivery date), **gross profit** (taxable value − purchase cost), website / phone / visit split
- Top products, top categories, orders by tower, busiest hours, cancellation reasons
- **Download CSV** of the period (`/admin/reports/export`)

Counting rules (also printed on the page): "received" = every order placed in the period; value, items, customers, vouchers and money use booked orders (not cancelled, not failed, not still waiting for a UPI check); delivered, GST and profit use the delivery date. Test: `npm run test:e2e:reports` (27 checks, throwaway database).

## Getting to the admin portal and changing the admin password

- **From the website:** every page has an **Admin login** button at the bottom (in the footer). On a phone or computer where you have already logged in to the admin portal, a dark **Admin portal** button also appears at the top next to the cart. Customers never see that top button. Both buttons only open the login page; the password and the 6-digit 2FA code are still needed.
- **Direct address:** `/admin` (for example `https://your-site/admin`).
- **Change your password:** in the admin portal, click your name/initial at the top right (on a phone: menu → *My account · change password*). Enter the current password, then the new one twice (at least 10 characters with a letter and a number).
  - "Also sign out my other phones and computers" is ticked by default.
  - The change is recorded in the Activity log.
  - Each admin can change only their own password.
- **Forgotten password (owner on the server):** run `RESET_EMAIL=owner@example.com RESET_PASSWORD='Temp#Pass2026' npm run admin:reset-password`. This sets a temporary password and signs that admin out everywhere. They must choose a new password at the next login. 2FA stays on.
- Test: `npm run test:e2e:admin-account` (26 checks, throwaway database).

## Coupons (general discounts)

**Admin portal → Coupons → + New coupon.** No code changes are needed. A saved coupon works at checkout straight away.

- **Discount type:** ₹ off (flat), or % off with an optional maximum.
- **Rules you can set:**
  - Minimum order
  - First and last day (Indian time; valid until midnight of the last day)
  - Total uses allowed
  - Uses per customer (default 1)
  - First order only
  - Whole order, or only some categories
  - Whether it can be combined with a Wi-Fi voucher
  - Shown under "Offers" at checkout, or kept secret (you share the code yourself)
- **Customers:** type the code at checkout, or tap **Apply** on an offer. They see exactly what they save. If a coupon doesn't fit their cart, they're told why (for example "Add ₹150 more to use SAVE50").
- **Checked twice:** every rule is checked when the coupon is applied and again when the order is placed. The coupon is locked at that moment, so a limit of 100 uses can never become 101, even if many people order at the same second.
- **GST:** the discount is shown on the invoice and shared across the items it applies to. GST is worked out on the reduced value (CGST Act s.15(3)(a)), the same way as Wi-Fi vouchers.
- **Cancellations:** a cancelled order (by the customer or an admin) gives the coupon use back. Returned or refunded orders keep it used.
- **Managing coupons:**
  - Pause or turn on a coupon at any time.
  - A coupon can be deleted only if it has never been on an order; otherwise pause it.
  - Editing a used coupon changes new orders only.
- **Reporting:** the Sales dashboard and its Excel download include coupon orders and the discount given. Each coupon's page lists the orders that used it.
- **Who can manage coupons:** Super Admin, or any role given the "Manage coupons and discounts" permission (Admin portal → Roles).
- **Tests:** `npm run test:e2e:coupons` (57 checks, throwaway database).

## Hosting (where to put the website)

ARGmart needs three things from a host:
- **Node.js 20+**, always running.
- **PostgreSQL 16.**
- **Disk space that is kept for product photos** (`uploads/`) and backups.

Matching hosting options:
- **A VPS (virtual private server, for example GoDaddy VPS or any other provider)**: works. Install Node.js 22, PostgreSQL 16 and nginx. Run `npm run build`, then `npm run start:cluster` behind nginx with HTTPS. Point the GoDaddy domain at the server's IP address.
- **Managed hosting with its own PostgreSQL** and a kept disk: also works.
- **GoDaddy Web Hosting (cPanel) / GoDaddy "Node.js Hosting"**: not suitable as-is.
  - It offers only a managed **MySQL** database; ARGmart uses PostgreSQL.
  - Its app servers can't reach an outside PostgreSQL either.
  - Apps run as a single process, in North America or Europe only.
  - Files that must survive a redeploy can only go in one folder.

## Phones, tablets and laptops

Checked on 5 screen sizes (small phone 360 px, phone 390 px, tablet 768 px, laptop 1366 px, large screen 1920 px) for every customer and admin page:

- No page scrolls sideways. Wide admin tables scroll inside their own box.
- Typing boxes use 16 px text on touch screens, so iPhones don't zoom in when you tap a box.
- Buttons, filters and menu links are big enough to tap with a thumb.
- The account menu becomes a sideways tab strip on phones, with a Log out button at the bottom.
- Lower homepage sections are drawn only when the shopper scrolls near them, so phones load faster.
- The standard red, amber and green status colours are stored as plain hex. Warnings and veg marks therefore still show on older phones (iOS before 15.4, Chrome before 111).
- Phone-number auto-linking on iPhone is turned off.

Google Lighthouse (mobile, slow-phone test) results: performance 89–99, accessibility 100 and best practices 100 on the home, category, product, search, cart and account pages. Every page shows content in under 3 seconds on a slow 4G connection.

## Running for thousands of customers (tested with 4,000)

Load-tested with **4,000 customers, 50,000 past orders, ~500 products** on a small 2-core / 8 GB machine
(app, database *and* the test traffic on the same box — a real server does better). Kit: `tests/load/`.

| Situation | Result |
|---|---|
| 300 shoppers browsing at the same moment (pausing 5–15 s, like people do) + 100 orders in that minute | typical page **0.11 s**, slowest 5 % 0.84 s; orders 0.23 s; **0 errors** |
| 300 customers pressing "Place order" in the **same second** | all 300 placed in 11 s, **no overselling, no duplicate or missing order numbers**, stock exact |
| Home page, 50 users clicking non-stop | 52 pages/s (was 15) |
| Admin orders list with 50,000 orders | 0.15 s (was 2.6 s); search by flat/name/mobile/UTR 0.12–0.19 s |
| **5 years of data**: 250,000 orders, 750,000 order lines (database 485 MB) | every page under 0.25 s (orders list 0.15 s, search 0.07–0.2 s, a customer's 62 orders 0.04 s); backup 3 s → 55 MB file, full restore 7 s |

A society of 3,000–4,000 households rarely has more than 50–150 people shopping in the same minute, so this
leaves a large margin. Above ~400 truly simultaneous shoppers a 2-core server slows down (nothing breaks) — use 4 cores.

**Recommended server:** 2–4 vCPU, 4–8 GB RAM, 40 GB+ SSD, Ubuntu; PostgreSQL 16 on the same machine is fine. Data grows roughly 100 MB a year at ~140 orders a day (plus product photos).

**Start with all CPU cores:** `npm run build && npm run start:cluster` (one app process per core; `WEB_CONCURRENCY=3`
to choose). Sessions, carts, rate limits and locks live in PostgreSQL, so several processes are safe; a crashed process restarts itself.
Plain `npm start` still works (one core).

What makes it scale:
- **Shared storefront cache** (`src/lib/shared-cache.ts`): product lists, categories, brands, banners and settings are kept
  for 30–60 s in memory; *any admin change clears it at once in every process* (PostgreSQL NOTIFY). Cart and checkout always
  read live stock and prices. `STOREFRONT_CACHE=off` disables it. If you change data directly in the database, run
  `NOTIFY argmart_storefront_changed;` (or wait a minute).
- **Orders in parallel:** each order locks only its own customer while saving; the shop-wide lock is held just for the final
  slot check and order number (gap-free `AM-YYMMDD-0001…`). Stock is held in a fixed product order and rare database
  conflicts are retried automatically.
- **Indexes** for order search and day-wise order numbers (migration `0010_order_search_indexes`).
- **Hourly clean-up** of expired logins, rate-limit counters, used links and abandoned guest carts (`src/lib/housekeeping.ts`, `HOUSEKEEPING=off` disables).
- Fixed: the dashboard's stock value could overflow once stock × cost passed ₹2.1 crore (now 64-bit).

Settings for a bigger server:
- `DB_POOL_MAX` (default 10) is per process. Keep processes × pool under PostgreSQL `max_connections` (default 100).
- PostgreSQL on an 8 GB server: `shared_buffers = 1GB`, `effective_cache_size = 4GB`, `work_mem = 16MB`.
- Behind nginx or Caddy (recommended for HTTPS), let the web server compress pages and set `NEXT_COMPRESS=off`.

## Returns & refunds

There are no online returns. Customers call the customer executive (number from Settings → Support phone); the executive checks the reason and, if genuine, a Payment Manager / Super Admin records it on the order (**Return & refund** panel on delivered orders): items and quantity, reason, what was checked, refund method (UPI / bank / cash) and reference. Sealed items can go back into stock; the order becomes *partially refunded* or *refunded*, and the customer sees the refund on their order. GST bills are printed and handed over with delivery.

## Real products

`scripts/data/real-products-2026-11.json` holds 203 real branded products (MRP and online price read from public BigBasket listings on 24 Nov 2026, GST/HSN per the post-22-Sep-2025 rates, short descriptions written for ARGmart). `npm run catalogue:import-real` loads them into the review queue and writes **ARGmart-real-products-to-confirm.xlsx**: check each pack, fill cost, stock, manufacturer and consumer care, mark `details_verified`, then upload it on AI Catalog Manager → Product discovery; the rows land in Pending approval and go live when you approve them. The 203 items are already in Pending approval — each still needs only your selling price (or cost); GST rate, HSN, manufacturer and consumer care are optional. No product photos are included (they need your own photos or the brand's permission).

## Security (built in)

- Passwords hashed with Argon2id; admin 2FA secrets encrypted with AES-256-GCM.
- Separate session cookies for customers and admins; HTTP-only, Secure in production, SameSite (strict for admin); session tokens stored only as SHA-256 hashes; admin sessions expire after 60 minutes idle.
- Account lockout after 5 failed logins; rate limits on login, OTP, sign-up, password reset and complaints (stored in PostgreSQL, so they survive restarts).
- **Every server action re-checks the session and the permission on the server.** Tested: a Product Manager calling the settings action directly is refused.
- Every customer query is scoped to the signed-in customer. Tested: customer B cannot open customer A's address by changing the ID.
- Open-redirect protection on `?next=` links.
- Content-Security-Policy, X-Frame-Options DENY, nosniff, Referrer-Policy, Permissions-Policy, HSTS (production).
- Markdown in pages is sanitised before display.
- Audit log of every admin change with old and new values (passwords and secrets redacted).
- Customer contact details are masked in admin unless the role has "See full customer phone numbers, emails and addresses".

## Compliance features (built in)

- **Consumer Protection (E-Commerce) Rules, 2020:** legal name, address, GSTIN and Grievance Officer in the footer and on the Grievance page; complaint tickets with 48-hour acknowledgement and one-month resolution deadlines shown in admin.
- **Dark Patterns Guidelines, 2023:** no fake urgency ("only N left" is shown only from real stock), no pre-ticked consent boxes, delivery charges disclosed before checkout (Stage 7).
- **Legal Metrology (Packaged Commodities) Rules:** product pages show generic name, net quantity, MRP (incl. taxes), manufacturer/packer/importer, country of origin, best-before, consumer care; country-of-origin filter on listing pages; selling price can never exceed MRP.
- **FSSAI:** licence number in the footer and on food product pages; veg/non-veg mark; ingredients, allergens, storage; batch and expiry fields ready for Stage 6.
- **DPDP Act 2023 / Rules 2025:** plain-language privacy notice; 18+ declaration; separate unticked marketing consent; consent log with notice version; My Privacy page to download data, correct data, withdraw consent and request deletion; data-breach register table (UI in Stage 10).
- **GST:** HSN and GST rate per product from an admin-managed tax-rate table; GSTIN/state-code check in settings; invoice tables with financial-year numbering ready for Stage 7.

---

## Before going live — checklist

- [ ] Fill in all Website settings (the dashboard warns until done).
- [ ] Confirm the Palm Olympia PIN code. It is seeded as **201318**, but public sources list 201301, 201308 and 201318.
- [ ] Have a lawyer review the Privacy Policy, Terms, Return & Refund, Delivery and Grievance pages (Admin → Pages & policies).
- [ ] Run `npm run db:wipe-demo` to remove demo products.
- [ ] Complete the catalogue review queue (MRP, GST/HSN, manufacturer, consumer care, stock, photos) or import supplier price lists, then switch automatic publishing ON only if you want it.
- [ ] Set a strong, new `ENCRYPTION_KEY` and Super Admin password in production; never reuse development values.
- [ ] Use HTTPS. Run `npm run db:migrate` on every deploy.
- [ ] Connect email and SMS providers (SMS needs TRAI DLT registration).

## Credentials needed in later stages

| Item | Stage |
|---|---|
| Anthropic (Claude) or OpenAI API key, and a search API key | 5 |
| Razorpay / Cashfree key ID, secret and webhook secret (needs business KYC) | 8 |
| Email service (AWS SES / SendGrid / Zoho) with a verified domain | 7–10 |
| SMS provider with DLT-registered sender ID and templates | 7–10 |
| S3-compatible storage for images and backups | 4 / 10 |
| GS1 India DataKart subscription (API URL + key) for brand-verified product data, MRP and images | Catalogue |

## Known limitations at this stage

- Cart, checkout and payments are not built yet (Stage 7–8). "Add to cart" is disabled with an "opening soon" note.
- Image upload arrives in Stage 4. Products show a clean category placeholder until real photos are uploaded.
- Email/SMS are logged, not sent, until a provider is connected.
- The CSP allows inline scripts (required by Next.js without nonces); a nonce-based CSP can be added in Stage 10.
- `npm audit` reports a PostCSS advisory inside Next.js 15's build tooling (build-time only, not in the running site). Upgrading to Next.js 16 resolves it; planned for Stage 10.


## Admin portal (Stages 4–9 so far)

Sign in at `/admin/login` with email + password, then the 6-digit code from an authenticator app (Google Authenticator / Microsoft Authenticator). First login with the bootstrap password forces you to set up 2FA and choose your own password.

| Top tab | What you can do |
|---|---|
| Orders & Payments | All orders with search (order no., name, phone, flat, UTR), status filters with counts. Check UPI references → confirm or reject. Move orders: confirm → packing → out for delivery → delivered, or cancel (stock and voucher go back automatically). |
| Products & Catalogue | Add products with a live storefront preview, categories, stock count and stock updates (with reason), expiry batches, CSV export, price match. |
| Wi-Fi & Vouchers | Wi-Fi plans, who has a connection, record their payment, confirm it → 4 × ₹200 vouchers issued once per payment (database blocks duplicates). Voucher register with cancel. |
| Payment Settings | Your UPI ID and payee name, COD on/off, voucher rules. |

Customers see order status and payment status under **My orders**, with a tracking timeline.

Tests: `node tests/e2e-orders.mjs` (32 checks) covers admin product/stock → cart → UPI/COD checkout → payment confirm/reject → delivery → stock deducted → Wi-Fi vouchers → cancel.
