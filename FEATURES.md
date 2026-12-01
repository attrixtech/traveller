# thrumble.traveller — Complete Feature Guide

> **Brand:** Thrumble (`thrumble.traveller`)  
> **Category:** Indian Travel Agency ERP, CRM & B2B/B2C Holiday Marketplace  
> **Platform:** Laravel 13 Full-Stack Web Application  

---

## 1. Executive Overview

**thrumble.traveller** (under the **Thrumble** product suite) is a full-stack **Travel Agency Enterprise Resource Planning (ERP), Customer Relationship Management (CRM), and B2B/B2C Holiday Marketplace** engineered specifically for the Indian travel trade. It unifies a public consumer travel storefront, a customer self-service portal, a B2B partner agent wholesale desk, and a comprehensive back-office ERP/CRM inside a single Laravel codebase.

### Ideal Target Business in India
- **Domestic & Outbound Tour Operators** selling curated fixed-departure and customized holiday packages across India (Kashmir, Kerala, Rajasthan, Himachal, Ladakh) and international hubs (Dubai, Bali, Thailand, Switzerland, Singapore).
- **Destination Management Companies (DMCs)** coordinating on-ground fleet, drivers, tour leaders, hotels, and multi-supplier trip manifests.
- **Multi-Branch Travel Agencies & Consolidators** managing sales consultants, branch targets, GST/TCS compliance, and sub-agent (B2B) networks across Indian cities.
- **Full-Service Travel Desks** handling ancillary verticals alongside holidays: Visa filing, Passport Seva Kendra (PSK) assistance, Flight PNR ticketing, Hotel bookings, IRCTC rail assistance, and Volvo/Tempo Traveller bus charters.

### Core Value Proposition
1. **Four-Portal Unified Architecture:** Public Marketplace (`/`), Customer Portal (`/customer/*`), B2B Agent Portal (`/agent/*`), and Admin ERP/CRM (`/admin/*`) sharing a single relational database.
2. **Lead-to-Cash Automation:** Public package bookings, visa/passport requests, flight/hotel enquiries, and custom tour planner submissions automatically generate tracked CRM `Lead` records and activity logs.
3. **India-First Compliance & Payments:** Native `₹` (INR) formatting, SAC `998551`/`998555`/`998559` tax rules, CGST/SGST/IGST & TCS u/s `206C` invoice modeling, GSTIN/PAN tracking for customers/suppliers/agents, and Indian payment methods (`UPI`, `NEFT/RTGS`, `Razorpay` config, `Cash`, `Cheque`).
4. **Instant Branded PDFs & Exports:** Server-side A4 PDF generation via DomPDF for **Travel Vouchers**, **GST Tax Invoices**, and **Holiday Quotations**, plus one-click **Bookings CSV** export.

### Quick Codebase Metrics

| Metric | Verified Count / Value |
|---|---|
| **Functional Modules** | 14 core modules across 4 user portals |
| **Eloquent Models** | 52 models (`app/Models/*.php`) |
| **Database Tables** | 61 tables across 14 migrations (`53` domain/pivot tables + `8` Laravel core tables) |
| **HTTP Controllers** | 24 controllers (`9` Public/Portal + `15` Admin ERP/CRM) |
| **Web Routes** | 136 routes in `routes/web.php` (`81 GET`, `51 POST`, `3 PUT`, `1 DELETE`) |
| **Blade Views** | 84 Blade templates (including 3 PDF templates and 4 layout shells) |
| **User Roles (Seeded)** | 8 roles (`super_admin`, `admin`, `sales_manager`, `operations_manager`, `accounts_manager`, `travel_consultant`, `agent`, `customer`) |
| **Core Stack** | Laravel `^13.17`, PHP `^8.3`, MySQL 8 / SQLite, Tailwind CSS `v4.0`, Alpine.js `^3.17.5`, DomPDF `^3.1` |

---

## 2. Technology Stack & Architecture

Verified directly from `composer.json`, `package.json`, `vite.config.js`, `bootstrap/app.php`, and `.env.example`:

| Layer | Package / Technology | Version / Configuration |
|---|---|---|
| **Backend Runtime** | PHP | `^8.3` |
| **Web Framework** | `laravel/framework` | `^13.17` (monolithic MVC with Blade views & session-based auth) |
| **PDF Generation** | `barryvdh/laravel-dompdf` | `^3.1` (`Pdf::loadView(...)` for A4 vouchers, invoices, quotations) |
| **Frontend Build** | Vite + `laravel-vite-plugin` | `vite ^8.0.0`, `laravel-vite-plugin ^3.1`, `@tailwindcss/vite ^4.0.0` |
| **Styling** | Tailwind CSS | `^4.0.0` (`@import 'tailwindcss';` with `Instrument Sans` / `Plus Jakarta Sans` fonts) |
| **Client Interactivity** | `alpinejs` | `^3.17.5` (reactive fare calculators, modals, mobile sidebar drawers, tabs) |
| **Iconography** | `lucide` | `^1.74.0` (`createIcons({ icons })` in `resources/js/app.js`, plus FontAwesome classes in select admin templates) |
| **Database** | MySQL (`DB_CONNECTION=mysql`) | Configured for `thrumble_traveller`; SQLite `:memory:` supported for PHPUnit |
| **Session / Cache / Queue** | Database driver (default `.env.example`) | `SESSION_DRIVER=database`, `CACHE_STORE=database`, `QUEUE_CONNECTION=database`; `FILESYSTEM_DISK=public` |
| **Code Quality & Dev** | `laravel/pint`, `phpunit/phpunit`, `mockery/mockery`, `fakerphp/faker`, `laravel/pail`, `laravel/tinker`, `laravel/boost`, `laravel/pao` | PHPUnit `^12.5.12` (test suite verified with 5 Feature test files + Unit test) |

### Architectural Pattern
- **Middleware Routing (`bootstrap/app.php`):** Alias-based route protection (`auth`, `admin` → `AdminMiddleware`, `agent` → `AgentMiddleware`) alongside CSRF-protected web forms and JSON endpoints (`/newsletter/subscribe`, `/packages/coupon/check`, `/packages/wishlist/toggle`).
- **Transactional Integrity:** Critical financial operations—online B2C booking (`TourPackageController::submitBooking`), B2B agent wallet/credit booking (`AgentPortalController::submitBooking`), staff payment collection (`BookingManagementController::collectPayment`), and quotation-to-booking conversion (`QuotationController::convertToBooking`)—are wrapped in `DB::transaction(...)`.

---

## 3. User Roles & Access Control

Access control combines a `role` column on `users` with many-to-many `roles` and `permissions` tables (`role_user`, `permission_role`) and role-checking helpers on `App\Models\User`.

### Portals & Middleware Guards

| Portal | URL Prefix | Middleware | Allowed `User` Roles / Checks |
|---|---|---|---|
| **Public Marketplace** | `/` | None (guest & auth) | Open to all visitors; wishlist toggle checks `Auth::check()` |
| **Customer Portal** | `/customer/*` | `auth` | Any authenticated user (auto-creates `Customer` profile if missing via `CustomerDashboardController::getCustomer()`) |
| **B2B Agent Portal** | `/agent/*` | `auth`, `agent` (`AgentMiddleware`) | `$user->isAgent()` or `$user->isAdmin()`; controller further enforces an associated `Agent` record (`$user->agent`) |
| **Admin ERP / CRM** | `/admin/*` | `auth`, `admin` (`AdminMiddleware`) | `$user->isAdmin()` or `$user->isStaff()` (`super_admin`, `admin`, `staff`, `sales`, `operations`, `accounts`, or role slugs `staff`, `sales_manager`, `operations_manager`) |

### Seeded Roles (`DatabaseSeeder`)
1. **`super_admin` (Super Admin):** Complete control across all ERP/CRM modules (`User::hasPermission()` returns `true` unconditionally for `super_admin`).
2. **`admin` (Admin):** Full administrative management access.
3. **`sales_manager` (Sales Manager):** Manages leads, quotations, and sales team.
4. **`operations_manager` (Operations Manager):** Oversees trips, vouchers, drivers, and hotels.
5. **`accounts_manager` (Accounts Manager):** Oversees invoicing, GST, payments, and ledger.
6. **`travel_consultant` (Travel Consultant):** Handles package consultations and customer enquiries.
7. **`agent` (B2B Agent):** External partner travel agency portal access.
8. **`customer` (Customer):** Registered retail travel client.

### Login, Registration & Role Redirection (`AuthController`)
- **Self-Registration (`/register`):** Creates `User` with `role = 'customer'`, attaches `customer` `Role`, auto-provisions a `Customer` record (`CUST-YYYY-XXXX`), and logs the user into `/customer/dashboard`.
- **Role-Based Post-Login Redirect:** `super_admin`/`admin`/`staff` → `/admin/dashboard`; `agent` → `/agent/dashboard`; `customer` → `/customer/dashboard`.
- **1-Click Demo Switcher (`/login`):** Pre-built quick-fill buttons on `auth/login.blade.php` for **Super Admin** (`admin@thrumbletraveller.com`), **B2B Agent** (`agent@shreetravels.com`), **Sales Ops** (`sales@thrumbletraveller.com`), and **Customer** (`rahul.sharma@gmail.com`).

---

## 4. Detailed Module-by-Module Feature Breakdown

### 4.1 Public Travel Marketplace & Storefront (`HomeController`, `DestinationController`, `TourPackageController`, `BlogController`)
- **Dynamic Homepage (`/`):** Renders active `home_hero` `Banner` slides (sorted by `sort_order`), active `PackageCategory` cards, `is_popular` and `is_trending` `Destination` showcases, `is_featured` `TourPackage` cards (plus separate `domestic` and `international` package grids), active `Testimonial` cards, latest 3 published `Blog` posts, and top 6 active `Faq` entries.
- **Package Catalog & Multi-Filter Search (`/packages`):**
  - Keyword search across package `title`, `departure_city`, and linked `destination.name`.
  - Filters: `type` (`domestic` / `international`), `category` (by category `slug`), `destination` (`destination_id`), `budget` (`starting_price <= budget`), and `duration` (`<= 4 days`, `5–7 days`, `>= 8 days`).
  - Sorting: `featured` (featured first, then newest), `price_asc`, `price_desc`, `duration_desc`; paginated at 12 per page with query string preservation.
- **Package Detail Page (`/packages/{slug}`):** Displays destination/category metadata, day-by-day `PackageItinerary` schedule, scheduled `PackageDeparture` dates with seat availability (`total_seats`, `available_seats`, `price_override`), highlights, inclusions/exclusions, terms, cancellation policy, wishlist status, WhatsApp share link (`wa.me`), and 3 related packages.
- **Destinations Directory (`/destinations`, `/destinations/{slug}`):** Filterable by `type` (`domestic` / `international`) and keyword search (`name`, `state`, `description`); detail page lists `best_time_to_visit`, `weather_info`, `popular_attractions`, `popular_activities`, `travel_tips`, destination FAQs, active packages for that destination, and 3 related destinations.
- **Travel Blog & Stories (`/blogs`, `/blogs/{slug}`):** Category filtering, keyword search (`title`, `summary`, `content`), 12-per-page pagination, and recent articles sidebar.
- **Corporate Pages & Newsletter (`/about`, `/contact`, `/newsletter/subscribe`):** Static/CMS About & Contact pages and AJAX newsletter subscription persisted to `subscribers`.

### 4.2 Online Package Checkout, Coupon Engine & Booking Calculation (`TourPackageController`)
- **Live Alpine.js Fare Calculator (`/packages/{slug}/book`):** Dynamically computes fare as users adjust adult (`1–10` in UI, `1–20` validated server-side) and child (`0–6` in UI, `0–10` server-side) counts, applies promo discounts, computes 5% GST, and previews the 25% advance payable.
- **Promotional Coupon Validation (`POST /packages/coupon/check`):**
  - Validates `Coupon::isValid($orderAmount)`: checks `is_active`, date window (`valid_from <= today <= valid_to`), `usage_limit` vs `used_count`, and `min_spend`.
  - Supports `fixed` (capped at order amount) and `percentage` (optionally capped at `max_discount`) discounts; increments `used_count` on booking submission.
- **Booking & Pricing Rules (`submitBooking`):**
  - `selling_amount = (adults * (discount_price ?: adult_price)) + (children * child_price) + (infants * infant_price)`
  - `taxable = max(0, selling_amount - discount_amount)`
  - `tax_amount = round(taxable * 0.05, 2)` (5% GST)
  - `total_amount = taxable + tax_amount`
  - Estimates `supplier_cost` at `70%` of `selling_amount` and `expected_profit` at `30%`.
  - **Payment Choice Handling:**
    - `upi`, `card`, or `netbanking` → collects `25%` advance (`paid_amount = round(total_amount * 0.25, 2)`), sets `payment_status = 'partially_paid'`, `booking_status = 'confirmed'`, and creates a completed `Payment` record (`PAY-YYYY-XXXXXX`, `type = 'advance'`).
    - `pay_later` → sets `paid_amount = 0`, `payment_status = 'unpaid'`, `booking_status = 'pending_payment'`.
  - **Auto-CRM Sync:** Automatically finds or creates the `Customer` record and generates a `converted` `Lead` + `LeadActivity` entry so every web checkout appears in the Admin CRM.

### 4.3 Specialized Travel Service Desks (`ServiceController`)
Seven dedicated public enquiry/request workflows under `/services/*`, capturing structured domain records and (for core services) automatically generating CRM `Lead` entries:
1. **Visa Assistance (`/services/visa`):** Captures `country_id`, `visa_category` (`tourist`, `business`, `student`, `medical`, `transit`, `work`), `applicant_name`, `passport_number`, `travel_date`, contact details, and remarks. Generates `VisaApplication` (`VISA-YYYY-XXXXXX`, status `new`) + high-priority CRM `Lead` (`category = 'visa'`) + `LeadActivity`.
2. **Passport Assistance (`/services/passport`):** Captures `service_type` (`fresh`, `renewal`, `reissue`, `tatkal`), `applicant_name`, `place_of_birth`, contact details, and remarks. Generates `PassportApplication` (`PASS-YYYY-XXXXXX`, status `enquiry`) + CRM `Lead` (`category = 'passport'`).
3. **Flight Reservations (`/services/flights`):** Captures `trip_type` (`one_way`, `round_trip`, `multi_city`), `departure_airport`, `arrival_airport`, `departure_date`, `return_date`, `adults`/`children`/`infants`, `cabin_class` (`economy`, `premium_economy`, `business`, `first`), `preferred_airline`, and remarks. Creates `FlightEnquiry` (`status = 'enquiry'`) + high-priority CRM `Lead` (`category = 'flight'`).
4. **Hotel Stays (`/services/hotels`):** Captures `city`, `hotel_name`, `check_in_date`, `check_out_date`, `rooms_count`, `adults`, `children`, `room_type`, `meal_plan` (`EP`, `CP`, `MAP`, `AP`). Creates `HotelBooking` (`status = 'pending'`) + CRM `Lead` (`category = 'hotel'`).
5. **IRCTC Train Assistance (`/services/trains`):** Captures `from_station`, `to_station`, `journey_date`, `class_type` (`1A`, `2A`, `3A`, `SL`, `CC`, `EC`), `passenger_count`, contact details. Creates `TrainBooking` (`status = 'enquiry'`).
6. **Luxury Volvo & Bus Charters (`/services/buses`):** Captures `from_city`, `to_city`, `journey_date`, `bus_type` (e.g., `ac_sleeper`, `non_ac_sleeper`, `ac_seater`, Tempo Traveller / Volvo 45-seater charters), `passenger_count`. Creates `BusBooking` (`status = 'enquiry'`).
7. **Custom Tour Planner (`/services/custom-tour`):** Captures `departure_city`, `destination`, `travel_start_date`, `travel_end_date`, `adults`/`children`/`infants`, `budget`, `hotel_category`, `transport_preference`, `special_requirements`. Generates high-priority CRM `Lead` (`category = 'custom_holiday'`) + `LeadActivity`.

### 4.4 Customer Self-Service Portal (`CustomerDashboardController`)
Accessible to authenticated users under `/customer/*`:
- **Travel Dashboard (`/customer/dashboard`):** Displays `customer_code`, total bookings, pending payment balance (`₹`), next confirmed upcoming departure, visa/passport application counts, recent 5 bookings, and recent 5 inquiries.
- **Bookings & Document Downloads (`/customer/bookings`, `/customer/bookings/{id}`):** Paginated booking history with full itinerary, passenger manifest, payment history, and 1-click PDF downloads:
  - `GET /customer/vouchers/{id}/download` → Downloads `Voucher-{voucher_number}.pdf`.
  - `GET /customer/invoices/{id}/download` → Downloads `Tax-Invoice-{invoice_number}.pdf`.
- **Inquiries Tracker (`/customer/inquiries`):** Shows all `Lead` records linked to `customer_id` or matching the user's email.
- **Visa & Passport Status Tracker (`/customer/visa-passport`):** Real-time status view of `VisaApplication` (with country) and `PassportApplication` files.
- **Saved Co-Travellers Repository (`/customer/passengers`):** View and store `CustomerPassenger` profiles (`first_name`, `last_name`, `gender`, `dob`, `relationship`, `passport_number`, `passport_expiry`, `passport_country`).
- **Wishlist (`/customer/wishlist`):** Manage packages saved via `POST /packages/wishlist/toggle`.
- **Profile Management (`/customer/profile`):** Synchronized update of `User` and `Customer` contact, address, pincode, and passport metadata.
- **Support Helpdesk (`/customer/support`, `/customer/support/{id}`):** Create priority tickets (`TCK-YYYY-XXXXXX`, categories `booking`/`visa`/`payment`/`package`/`other`, priorities `low`/`medium`/`high`, status `open`), view threaded `SupportMessage` conversations, and post replies (transitions ticket status to `in_progress`).

### 4.5 B2B Travel Agent Portal (`AgentPortalController`)
Protected by `auth` + `agent` middleware under `/agent/*`:
- **Agent Command Dashboard (`/agent/dashboard`):** Shows agency profile (`agency_name`, `agency_code`, `commission_rate`), total bookings, total earned commissions, live `wallet_balance`, `credit_limit`, `used_credit`, `availableCredit` (`credit_limit - used_credit`), 5 recent bookings, and 5 recent commission entries.
- **Wholesale Package Tariffs (`/agent/packages`):** Displays published packages with live margin breakdown per package:
  - Published MRP (`discount_price ?: adult_price`)
  - Agent Commission (`retailPrice * (agent->commission_rate / 100)`)
  - Effective Net Cost (`retailPrice - commAmount`)
- **B2B Client Booking Terminal (`/agent/packages/{id}/book`):**
  - Books packages on behalf of end-clients (`client_name`, `client_email`, `client_phone`, `departure_date`, `adults`, `children`).
  - Calculates `selling_amount`, `5%` GST (`tax_amount`), `total_amount`, and B2B commission (`selling_amount * agent->commission_rate / 100`).
  - **3 Settlement Modes (`payment_choice`):**
    1. `wallet` — validates `wallet_balance >= total_amount`, decrements `wallet_balance`, marks booking `paid`, creates `Payment` (`payment_method = 'agent_wallet'`).
    2. `credit` — validates `availableCredit >= total_amount`, increments `used_credit`, marks booking `paid`, creates `Payment` (`payment_method = 'agent_credit'`).
    3. `pay_later` — creates booking with `paid_amount = 0`, `payment_status = 'unpaid'`.
  - **Auto-Commission Credit:** Automatically creates an `AgentCommission` record (`status = 'credited'`) and increments `$agent->wallet_balance` by the earned commission amount.
- **Agent Bookings, Wallet & Commission Ledger (`/agent/bookings`, `/agent/wallet`, `/agent/commissions`):** Paginated client bookings, wallet/credit utilization progress bar, NEFT/RTGS top-up instructions, settlement `Payment` history, and itemized commission statements.

### 4.6 Admin CRM: Leads, Follow-ups & Pipeline (`LeadController`)
- **Lead Directory & Filtering (`/admin/leads`):** Filter by `status` (`new`, `contacted`, `interested`, `follow_up`, `quotation_sent`, `negotiation`, `converted`, `lost`), `priority` (`low`, `medium`, `high`, `urgent`), `assigned_to`, and search (`name`, `email`, `phone`, `lead_number`, `destination`).
- **Lead Creation (`/admin/leads/create`):** Registers `LEAD-YYYY-XXXX` with `lead_source_id`, `branch_id`, `assigned_to`, `category`, `priority`, `status`, `budget`, pax counts (`adults`, `children`, `infants`), travel dates, and auto-creates initial `LeadActivity`.
- **Lead 360° Workspace (`/admin/leads/{id}`):**
  - **Status Workflow:** Update status with optional `lost_reason` (captured when status is `lost`) and remarks; logs `status_change` in `LeadActivity`.
  - **Follow-up Scheduler:** Add scheduled `LeadFollowup` (`followup_date`, `remarks`, `status = 'pending'`) and logs a `call` activity.
  - **Multi-Channel Activity Log:** Log `call`, `email`, `whatsapp`, or `note` entries (`LeadActivity`).
  - **1-Click Lead-to-Customer Conversion (`POST /admin/leads/{id}/convert`):** Finds or creates `Customer` by `phone` (`CUST-YYYY-XXXX`), links `lead.customer_id`, sets lead status to `converted`, logs activity, and redirects to the new Customer 360° profile.

### 4.7 Admin Customer 360° Directory (`CustomerController`)
- **Directory (`/admin/customers`):** Lists customers with counts of `bookings`, `leads`, and `invoices`; filter by `status` (`active`, `inactive`, `blacklisted`) and search by `name`, `email`, `phone`, `customer_code`, `city`.
- **CRUD & Co-Travellers (`/admin/customers/create`, `/admin/customers/{id}`, `/admin/customers/{id}/edit`):** Manages GSTIN, passport number/expiry, DOB, gender, address, city, state, pincode, and notes; supports adding `CustomerPassenger` co-traveller profiles directly from the customer detail page.
- **360° Customer View:** Displays linked `bookings`, `passengers`, `documents`, `invoices`, `payments`, `leads`, and `quotations`.

### 4.8 Tour Package, Itinerary & Departure Management (`PackageManagementController`)
- **Package Catalog (`/admin/packages`):** Filter by `type` (`domestic`/`international`), `status` (`draft`/`published`), and search (`title`, `package_code`); displays booking counts and supports soft delete (`DELETE /admin/packages/{id}`).
- **Package Builder (`/admin/packages/create`, `/admin/packages/{id}/edit`):** Manages `package_code` (`PKG-XXXXXX`), `slug`, `destination_id`, `category_id`, duration (`duration_days`, `duration_nights`), multi-tier pricing (`starting_price`, `discount_price`, `adult_price`, `child_price`, `infant_price`), `departure_city`, `pickup_drop_info`, `featured_image`, newline-parsed JSON arrays (`highlights`, `inclusions`, `exclusions`), `terms_conditions`, `cancellation_policy`, `is_featured`, `is_active`, and `status`.
- **Day-Wise Itinerary Builder (`POST /admin/packages/{id}/itinerary`):** Adds `PackageItinerary` records (`day_number`, `title`, `description`, `hotel_info`, `meals_info`, `transport_info`).
- **Fixed Departure Inventory (`POST /admin/packages/{id}/departure`):** Adds `PackageDeparture` batches (`departure_date`, `return_date`, `total_seats`, `available_seats`, `price_override`, `status = 'open'`).

### 4.9 Dynamic Quotation Generator & Conversion (`QuotationController`)
- **Quotation Builder (`/admin/quotations/create`):** Pre-loads `selectedLead` (auto-creating a `Customer` record from the lead if none exists), selects package/customer, configures guest counts, `subtotal`, `discount_amount`, `tax_rate` (default 5%), `supplier_cost` (defaults to 70% of subtotal), and calculates:
  - `taxable = max(0, subtotal - discount)`
  - `tax_amount = round((taxable * tax_rate) / 100, 2)`
  - `total_amount = taxable + tax_amount`
  - `profit_margin = max(0, subtotal - supplier_cost)`
- **Proposal Content & PDF (`/admin/quotations/{id}`, `/admin/quotations/{id}/pdf`):** Stores newline-parsed `itinerary_details`, `inclusions`, `exclusions`, `terms_conditions`, `valid_until` (defaults +14 days), and streams a branded A4 PDF (`Quotation-{quotation_number}.pdf`).
- **1-Click Quotation-to-Booking Conversion (`POST /admin/quotations/{id}/convert`):** Inside a DB transaction, creates a confirmed `Booking` (`BK-QT-XXXXXX`), marks quotation `status = 'converted'`, and marks the linked `Lead` as `converted`.

### 4.10 Central Bookings, Vouchers & Invoicing (`BookingManagementController`)
- **Booking Control Center (`/admin/bookings`):** Filter by `service_type`, `booking_status`, `payment_status`, and search by `booking_number`, customer `name`, or `phone`.
- **Booking Console (`/admin/bookings/{id}`):**
  - **Status Transitions (`POST /admin/bookings/{id}/status`):** Updates `booking_status` (`enquiry`, `quotation`, `pending_payment`, `partially_paid`, `confirmed`, `in_progress`, `completed`, `cancelled`, `refunded`) and appends timestamped remarks to `notes`.
  - **Payment Collection (`POST /admin/bookings/{id}/payment`):** Records `cash`, `upi`, `bank_transfer`, `credit_card`, `debit_card`, or `cheque` payments (`advance`, `partial`, `full`) capped at `balance_amount`; updates `paid_amount`, `balance_amount`, and auto-switches `payment_status` to `paid` or `partially_paid`.
  - **Travel Voucher Generator (`POST /admin/bookings/{id}/voucher`):** Issues `BookingVoucher` (`VCH-YYYY-XXXXXX`) with structured JSON `details` (package, destination, dates, pax count, check-in notes).
  - **Tax Invoice Issuer (`POST /admin/bookings/{id}/invoice`):** Issues `Invoice` (`INV-YYYY-XXXXXX`) with `5.00%` GST split into `2.5% CGST` and `2.5% SGST` (`tax_id = 1`), line-item breakdown, and status (`issued`, `partially_paid`, or `paid`).
  - **Cancellation (`POST /admin/bookings/{id}/cancel`):** Sets `booking_status = 'cancelled'` with mandatory `cancellation_reason`.

### 4.11 Visa & Passport Operations Desk (`VisaPassportController`)
- **Visa Pipeline (`/admin/visa`, `/admin/visa/{id}`):**
  - Filter by `status`, `country_id`, or search (`applicant_name`, `application_number`, `passport_number`, `contact_phone`).
  - Tracks 12 lifecycle stages defined in schema: `new`, `documents_pending`, `documents_received`, `under_verification`, `ready_for_submission`, `submitted`, `appointment_scheduled`, `under_processing`, `approved`, `rejected`, `delivered`, `cancelled`.
  - Updates `appointment_date`, `submission_date`, `actual_date`, `fee`, `assigned_to`, and `remarks`; displays uploaded `VisaDocument` checklist records.
- **Passport Operations (`/admin/passport`, `/admin/passport/{id}`):**
  - Filter by `status` or search (`applicant_name`, `application_number`, `contact_phone`).
  - Tracks 9 stages (`enquiry`, `documents_pending`, `verified`, `appointment_scheduled`, `submitted`, `in_progress`, `dispatched`, `completed`, `cancelled`), PSK `appointment_location`, `appointment_date`, `fee`, `assigned_to`, and `remarks`.

### 4.12 Tour Operations, Trips & Supplier Management (`OperationsController`, `SupplierController`)
- **Trip Operations (`/admin/operations`, `/admin/operations/trips/{id}`):**
  - Lists `Trip` dispatches ordered by `start_date` with status filter (`upcoming`, `ongoing`, `completed`, `delayed`, `cancelled`).
  - Assigns `tour_leader_id`, `vehicle_info`, `driver_info`, `guide_info`, and `special_instructions`.
  - Records itemized `TripAssignment` allocations linked to `Supplier` (`vehicle`, `driver`, `hotel`, `guide`, `transfer`, `activity`) with `cost` and assignment status (`assigned`, `confirmed`, `completed`).
- **Suppliers & Vendors (`/admin/suppliers`):**
  - Filter by `category` (`airline`, `hotel`, `transport`, `cab`, `dmc`, `visa`, `insurance`, `cruise`, `other`) and search.
  - Stores auto-generated supplier code (`SUP-XXX-XXXX`), `contact_person`, `gstin`, `pan`, `rating` (`1.00–5.00`), `is_active`, and assignment history.

### 4.13 Accounts, Invoicing, Expenses & GST Reporting (`AccountsController`)
- **Payments Ledger (`/admin/accounts/payments`):** Filter by `payment_method`, `type` (`advance`, `partial`, `full`, `refund`), and search; shows aggregate `totalCollected` and `totalRefunded`.
- **Invoices Console (`/admin/accounts/invoices`, `/admin/accounts/invoices/{id}`):** Tracks billed total, paid total, and outstanding balance; supports status filtering and Tax Invoice PDF download (`/admin/accounts/invoices/{id}/pdf`).
- **Expenses Management (`/admin/accounts/expenses`, `/admin/accounts/expenses/create`):** Logs `EXP-YYYY-XXXXXX` expenses across categories (`office`, `marketing`, `supplier`, `operational`, `salary`, `travel`, `other`) linked to `branch_id`, `paid_to`, and `payment_method` (`cash`, `bank_transfer`, `upi`, `cheque`), auto-approved on creation (`status = 'paid'`).
- **Indian GST & TCS Compliance Report (`/admin/accounts/gst`):** Aggregates non-cancelled invoices by `financial_year` (`2026-2027` default) showing Total Taxable Value, CGST, SGST, IGST, TCS, Grand Total, and GSTR-1 invoice ledger table.

### 4.14 B2B Partner Admin, Staff/Branches, CMS & Settings (`AgentManagementController`, `EmployeeController`, `CmsController`, `SettingController`)
- **B2B Agent Management (`/admin/agents`, `/admin/agents/{id}`):** Review partner agencies, view their bookings/commissions/payments, and update `status` (`pending`, `approved`, `rejected`, `suspended`), `credit_limit`, `commission_rate` (`0–100%`), and `approved_at` timestamp.
- **Employees & Multi-Branch HR (`/admin/employees`, `/admin/employees/create`):** Filter staff by `branch_id` or search; create new staff users (`User` with `role = 'staff'`, attached `Role` slug, and `Employee` record `EMP-XXX` linked to `branch_id`, `department_id`, `designation`, `sales_target`, `commission_rate`, `joining_date`).
- **CMS Control Center (`/admin/cms`):** Unified dashboard to create and review homepage `Banner` items, `Testimonial` entries, SEO `Blog` articles, and `Faq` items.
- **Global Settings (`/admin/settings`):** Key-value store (`Setting::get` / `Setting::set`) managing agency profile, GSTIN, SAC code, package GST rate, invoice/quotation prefixes, default B2B commission, NEFT/RTGS bank details, and Razorpay credentials.

---

## 5. Dashboards, Analytics, Reports & Exports

### Executive Dashboards
1. **Admin Command HQ (`/admin/dashboard`):**
   - **Financial KPIs:** Gross Sales (`totalRevenue`), Collected Payments (`totalPaidRevenue`), Gross Profit (`totalRevenue - totalExpenses`), Total Expenses, and Outstanding Receivables (`outstandingPayments`).
   - **Pipeline KPIs:** Total Leads, Won/Converted Leads, New Enquiries, Total/Confirmed/Pending/Cancelled Bookings.
   - **Operational Alerts:** 7-day Upcoming Departures list, Pending Visa & Passport counts, Upcoming Follow-ups due within 2 days, Recent 6 Bookings, Recent 6 Leads, and Top 5 Packages by booking count.
2. **B2B Agent Dashboard (`/agent/dashboard`):** Total bookings, total earned commissions, live wallet balance, available credit limit, recent bookings, and recent commission credits.
3. **Customer Travel Dashboard (`/customer/dashboard`):** Total bookings, pending balance, next confirmed departure countdown, active visa/passport counts, recent bookings, and recent inquiries.

### Business Intelligence & Reports (`/admin/reports`)
- **Date-Range Filtered Analytics (`start_date` to `end_date`):**
  - Gross Billed Revenue, Realized Collections, Outstanding Balance, Direct Supplier Costs, and Estimated Gross Margin (`%`).
  - **Lead Conversion Funnel:** Total inquiries captured vs. converted deals with conversion rate `%` progress bar.
  - **Top Selling Packages Table:** Top 8 packages ranked by `total_revenue` and booking count.

### PDF Documents & Data Exports
- **Travel Voucher PDF** (`resources/views/pdf/voucher.blade.php` via `/customer/vouchers/{id}/download`): Booking summary, verified passenger manifest (passport/ID & meal preference), service details, and 24x7 emergency helpline instructions.
- **GST Tax Invoice PDF** (`resources/views/pdf/invoice.blade.php` via `/customer/invoices/{id}/download` & `/admin/accounts/invoices/{id}/pdf`): Company GSTIN/PAN/SAC `998551`, customer billing & GSTIN, line items, CGST/SGST/IGST/TCS breakdown, remittance bank coordinates & UPI ID, and authorized signatory block.
- **Quotation Proposal PDF** (`resources/views/pdf/quotation.blade.php` via `/admin/quotations/{id}/pdf`): Client & trip specs, day-wise itinerary cards, inclusions, promotional discount, GST breakdown, and validity terms.
- **Bookings CSV Export** (`GET /admin/reports/bookings/csv` → `thrumble_traveller_Bookings_YYYY-MM-DD.csv`): Streams 10 columns (`Booking Number`, `Customer Name`, `Phone`, `Service Type`, `Package`, `Travel Date`, `Total Amount (INR)`, `Paid (INR)`, `Balance (INR)`, `Status`).

---

## 6. Indian Business & Compliance Features

All India-specific features verified in code and seeders:
- **INR Currency (`₹`) Formatting:** Consistently applied across storefront cards, Alpine fare calculators (`.toLocaleString('en-IN')`), PDF templates, and ERP financial ledgers (`default_currency = INR`, `currency_symbol = ₹`).
- **Indian GST & SAC Compliance:**
  - Seeded `TaxRate` entries: `GST on Tour Packages (5%)` (`SAC 998551`, `2.5% CGST + 2.5% SGST` / `5% IGST`), `GST on Travel Agency Commission (18%)` (`SAC 998559`, `9% CGST + 9% SGST` / `18% IGST`), and `TCS on Overseas Tour Packages (5%)` (`TCS206C`).
  - `.env.example` & Admin Settings include `DEFAULT_GST_RATE=5` and `DEFAULT_SAC_CODE=998555` (Tour Operator without ITC).
  - Tax invoices capture Indian Financial Year (`2026-2027`), Place of Supply (State), `GSTIN`, `PAN`, `CGST`, `SGST`, `IGST`, and `TCS u/s 206C(1G)` fields.
  - Dedicated **Indian GST & TCS Compliance Report** (`/admin/accounts/gst`) structured as a GSTR-1 invoice summary.
- **Indian KYC, Identity & Statutory Fields:**
  - `gstin` and `pan` fields on `Suppliers` and `Agents`; `gstin` on `Customers`.
  - `customer_documents.document_type` supports `aadhaar`, `pan`, `passport`, `visa`, `photo`, `ticket`.
  - Passport & Visa operations tailored for Indian travelers (PSK — Passport Seva Kendra appointment tracking, Tatkal service type, Aadhaar/Voter ID domestic check-in notes on vouchers).
- **Indian Travel Verticals:** IRCTC Rail classes (`1A`, `2A`, `3A`, `SL`, `CC`, `EC`) with Tatkaal/Vande Bharat service pages, Tempo Traveller (12–26 seater) and Volvo coach charters, and North Indian / Jain Vegetarian meal preferences in seeded passenger manifests.
- **Local Payment Modes & Remittance:** Supports `upi`, `bank_transfer` (NEFT/RTGS/IMPS with IFSC), `cash`, `cheque`, `credit_card`, `debit_card`, `razorpay`, `agent_wallet`, and `agent_credit`.
- **WhatsApp Integration Hooks:** Floating WhatsApp CTA (`https://wa.me/919810012345?...`) in public layout, WhatsApp package share button on package detail pages, `company_whatsapp` setting, and `whatsapp` as a `LeadSource` and `LeadActivity` channel.

---

## 7. Data Model & Core Entities

Total of **52 Eloquent models** backed by **61 database tables**:

| Domain Group | Eloquent Models (`app/Models/`) | Core Relationships & Purpose |
|---|---|---|
| **Auth, RBAC & Org** | `User`, `Role`, `Permission`, `Branch`, `Department`, `Employee`, `Setting`, `ActivityLog` | `User` ↔ `Role` ↔ `Permission` (M:N); `Employee` → `User`, `Branch`, `Department` |
| **CRM & Sales** | `Lead`, `LeadSource`, `LeadFollowup`, `LeadActivity`, `Customer`, `CustomerPassenger`, `CustomerDocument`, `Task` | `Lead` → `Customer`, `LeadSource`, `Branch`, `User`, `Quotation`; `Customer` → `CustomerPassenger`, `CustomerDocument`, `Booking` |
| **Catalog & Inventory** | `Country`, `Destination`, `PackageCategory`, `TourPackage`, `PackageItinerary`, `PackageDeparture` | `Country` → `Destination` → `TourPackage` → `PackageItinerary`, `PackageDeparture` |
| **Bookings & Quotations** | `Booking`, `BookingPassenger`, `BookingVoucher`, `Quotation` | `Booking` → `Customer`, `Agent`, `TourPackage`, `BookingPassenger`, `BookingVoucher`, `Invoice`, `Payment`, `Trip` |
| **Specialized Services** | `FlightEnquiry`, `HotelBooking`, `TrainBooking`, `BusBooking`, `VisaApplication`, `VisaDocument`, `PassportApplication` | Optionally linked to `Booking` & `Customer`; `VisaApplication` → `Country`, `VisaDocument`, `User` |
| **Finance & Taxation** | `TaxRate`, `Invoice`, `Payment`, `Expense`, `LedgerEntry` | `Invoice` → `Booking`, `Customer`, `TaxRate`, `Payment`; `Expense` → `Branch`, `Booking` |
| **Operations & Vendors** | `Supplier`, `Trip`, `TripAssignment` | `Trip` → `Booking`, `TourPackage`, `User` (tour leader), `TripAssignment` → `Supplier` |
| **B2B Partner Network** | `Agent`, `AgentCommission` | `Agent` → `User`, `Booking`, `AgentCommission`, `Payment` |
| **CMS, Marketing & Support** | `Banner`, `Testimonial`, `Blog`, `Faq`, `Subscriber`, `Coupon`, `SupportTicket`, `SupportMessage`, `Wishlist` | `SupportTicket` → `SupportMessage`; `Wishlist` → `User`, `TourPackage` |

---

## 8. APIs, Automation & Integrations

- **Web & AJAX Endpoints:** All 136 routes live in `routes/web.php` using session + CSRF authentication. AJAX JSON endpoints include:
  - `POST /newsletter/subscribe` → `HomeController::subscribeNewsletter`
  - `POST /packages/coupon/check` → `TourPackageController::checkCoupon`
  - `POST /packages/wishlist/toggle` → `TourPackageController::toggleWishlist`
- **Automated CRM & Financial Workflows:**
  - Online bookings, custom tour plans, visa/passport inquiries, and flight/hotel requests automatically create `Lead` and `LeadActivity` entries.
  - B2B bookings automatically compute and credit `AgentCommission` to `Agent::wallet_balance` and deduct `wallet_balance` or increment `used_credit`.
  - Lead conversion (`POST /admin/leads/{id}/convert`) and Quotation conversion (`POST /admin/quotations/{id}/convert`) automate downstream record creation.
- **Multi-Branch Support:** `Branch` model (`DEL-01`, `BOM-01` seeded) is linked to `Employee`, `Lead`, and `Expense` records for city-wise staff and expense tracking.
- **Console Commands:** Only Laravel's default `inspire` command is registered in `routes/console.php`; no custom Artisan cron/scheduler jobs or `api.php` token endpoints are defined.
- **External Integrations (Configured/UI-Ready):**
  - **Razorpay:** `RAZORPAY_KEY_ID` / `RAZORPAY_KEY_SECRET` in `.env.example` and `admin.settings` UI.
  - **WhatsApp:** `wa.me` deep-links for customer support and package sharing.
  - **SMTP Mail:** Standard Laravel SMTP env configuration (`MAIL_MAILER=smtp`).

---

## 9. Deployment & Hosting Readiness

### Compatibility with Thrumble's Managed Hosting Setup
- Standard Laravel 13 + PHP 8.3+ + MySQL 8 (or SQLite for lightweight/demo environments) + Vite asset pipeline (`npm run build` compiles Tailwind v4 & Alpine.js into `public/build/`).
- No proprietary SaaS dependencies or complex microservices; PDF rendering runs natively in PHP via `barryvdh/laravel-dompdf` (requires PHP `gd`, `mbstring`, `curl`, `pdo_mysql`).
- Includes `DatabaseSeeder.php` (1,043 lines) and `RichPackagesAndBlogsSeeder.php` providing complete Indian & international demo data, pre-seeded users across all 4 portal types, GST tax rates, branches, bookings, invoices, trips, and CMS content.
- Includes `DEPLOYMENT_GUIDE.md` with Nginx, PHP-FPM, Supervisor, and Certbot SSL setup instructions.

### Honest Implementation Notes & Observed Gaps
Based on direct code inspection, buyers and engineering teams should note the following nuances:
1. **No Dedicated REST API (`routes/api.php`):** Despite `API_DOCUMENTATION.md` describing endpoints, there is no `routes/api.php` or Sanctum/JWT token auth; all endpoints are Laravel web session routes (`routes/web.php`). (Also note minor URL differences in `API_DOCUMENTATION.md` vs actual routes in `routes/web.php`, e.g., `/customer/vouchers/{id}/download` vs `/customer/bookings/{id}/voucher`).
2. **Razorpay Checkout Simulation:** Razorpay keys are stored in `.env`/settings, and checkout supports selecting `upi`/`card`/`netbanking` to immediately record a 25% advance `Payment`, but there is no live Razorpay SDK/webhook signature verification callback implemented yet.
3. **Contact Form Persistence:** `HomeController::submitContact()` validates the contact form and flashes a success message, but does not persist a `Lead` or send an email yet (unlike `ServiceController` forms, which do persist `Lead` records).
4. **Schema-Defined Tables Without Dedicated Admin UI:** `tasks`, `ledger_entries`, `customer_documents`, `visa_documents`, `flight_enquiries`, `hotel_bookings`, `train_bookings`, `bus_bookings`, `support_tickets` (admin-side reply UI), and `activity_logs` have migrations/models (and `ServiceController` writes to flight/hotel/train/bus tables), but do not yet have dedicated Admin CRUD screens in `routes/web.php`.
5. **Admin Invoice GST Hardcoding & Minor Field Mismatch:** `BookingManagementController::issueInvoice()` currently defaults to `tax_id = 1`, `tax_rate = 5.00`, and splits `2.5% CGST + 2.5% SGST` (`igst_amount = 0.00`), rather than dynamically switching to IGST for inter-state customers. Additionally, `resources/views/agent/wallet.blade.php` references `$agent->agent_code` while the database column is `agency_code`.
6. **Admin Operations Navigation & Permissions:** `Permission` and `Role::permissions` tables/helpers exist (`User::hasPermission()`), but route protection currently enforces portal-level roles via `AdminMiddleware` and `AgentMiddleware` rather than per-permission middleware checks.
