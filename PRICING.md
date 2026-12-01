# thrumble.traveller — India Pricing & Plans (Thrumble)

> **Free Managed Cloud Hosting Included on Every Plan** — ₹0 Server Bills, ₹0 DevOps Headaches  
> **Built for the Indian Travel Trade** — Native `₹` (INR), GST (SAC `998551`/`998555`/`998559`), TCS u/s `206C(1G)`, PSK/Visa & IRCTC/Volvo Workflows  
> *All prices are in Indian Rupees (`₹`) and exclusive of 18% GST (SAC `998314`, full GST Tax Invoice provided for 100% Input Tax Credit).*

---

## 1. Pricing Plans Overview (Monthly & Annual)

Choose a plan that matches your agency's operational stage — from lean outbound/domestic sales desks to multi-branch DMCs running a full B2B sub-agent distribution network.

> **Annual Billing Advantage:** Pay for **10 months and get 2 Months Free (~16.7% savings)** + **50% OFF the One-Time Setup & Onboarding Fee**.

| Plan | Ideal For | Monthly Price | Annual Price *(2 Months Free)* | One-Time Setup Fee *(Monthly)* | Annual Setup Fee *(50% Off)* | Free Managed Hosting Tier |
|---|---|---:|---:|---:|---:|---|
| **Starter** | Small Travel Agency (CRM, Quotations & GST/TCS) | **₹749/mo** | **₹7,490/yr** *(~₹624/mo effective, save ₹1,498/yr)* | ₹2,399 | **₹1,200** | Indian Cloud + `yourbusiness.thrumble.in` + SSL + 5 GB SSD + 7-day Backups |
| **Growth** ⭐ *MOST POPULAR* | Full ERP + Public Holiday Storefront + Customer Portal | **₹1,499/mo** | **₹14,990/yr** *(~₹1,249/mo effective, save ₹2,998/yr)* | ₹4,499 | **₹2,250** | Indian Cloud + Free Custom Domain Mapping + SSL + 25 GB SSD + 30-day Backups |
| **Enterprise** | Multi-Branch DMC + B2B Sub-Agent Portal & Wallet Network | **₹2,699/mo** | **₹26,990/yr** *(~₹2,249/mo effective, save ₹5,398/yr)* | ₹7,499 | **₹3,750** | Priority Indian Node + Custom Domain + Wildcard SSL + 100 GB SSD + 90-day Backups & Priority SLA |

### Plan Caps & Operational Limits at a Glance

| Resource / Limit | Starter | Growth ⭐ | Enterprise |
|---|---|---|---|
| **Branches / City Offices** | 1 Branch | Up to 2 Branches | **Unlimited Branches** |
| **Admin / Staff / Sales Users** | Up to 5 Agents/Staff | Up to 20 Staff | **Unlimited Staff** |
| **B2B Sub-Agent Portal & Accounts** | ❌ | ❌ | **Unlimited B2B Sub-Agents** |
| **Public B2C Holiday Storefront** | ❌ *(Back-office ERP/CRM only)* | ✅ Included | ✅ Included |
| **Customer Self-Service Portal** | ❌ | ✅ Included | ✅ Included |
| **Managed Cloud SSD Storage** | 5 GB SSD | 25 GB SSD | 100 GB SSD |

---

## 2. Free Managed Cloud Hosting Included (₹0 Server Bills)

Most travel tech vendors in India charge ₹4,000–₹20,000/month for software **plus** make you rent and maintain your own AWS/DigitalOcean VPS, SSL certificates, and database backups. With **thrumble.traveller**, **fully managed Indian cloud hosting is included at ₹0 extra cost** on every tier:

| Hosting & Infrastructure Feature | Starter | Growth ⭐ | Enterprise |
|---|---|---|---|
| **Cloud Server Region** | India (Mumbai / Hyderabad) | India (Mumbai / Hyderabad) | High-Priority Indian Cloud Node (Mumbai / Hyderabad) |
| **Domain & URL** | Free `yourbusiness.thrumble.in` subdomain | Free Custom Domain Mapping (`yourdomain.in/.com`) | Custom Domain + Wildcard SSL (`*.yourdomain.in`) |
| **SSL Encryption (HTTPS)** | ✅ Auto-Renewing SSL | ✅ Auto-Renewing SSL | ✅ Wildcard SSL |
| **Managed SSD Storage** | 5 GB SSD | 25 GB SSD | 100 GB SSD |
| **Automated Encrypted DB Backups** | Daily (7-Day Retention) | Daily (30-Day Retention) | Daily (90-Day Retention) + On-Demand Snapshots |
| **Security & Framework Updates** | Zero-downtime security updates | Automated uptime monitoring & updates | Priority SLA, monitoring & zero-downtime updates |

### How Much Does Free Managed Hosting Save You?
If you self-hosted a comparable Laravel + MySQL + PDF generation stack in India, you would typically pay out of pocket for:
- **Cloud VPS (2–4 vCPU, Mumbai Region):** ₹1,200 – ₹3,500/mo (₹14,400 – ₹42,000/yr)
- **Automated Daily Off-Site Backups & Snapshots:** ₹300 – ₹800/mo (₹3,600 – ₹9,600/yr)
- **Part-Time DevOps / Server Patching, SSL & Uptime Monitoring:** ₹1,500 – ₹3,000/mo (₹18,000 – ₹36,000/yr)

**Total Hosting & DevOps Savings:** **₹18,000 – ₹60,000+ per year** — completely eliminated from your travel agency's P&L.

---

## 3. Detailed Feature Comparison Across Plans

Every feature below is mapped strictly to the **14 implemented modules** in the `thrumble.traveller` codebase (52 models, 136 routes, 4 portal shells).

### A. CRM, Leads & Customer 360°
| Feature (Implemented in Codebase) | Starter | Growth ⭐ | Enterprise |
|---|---|---|---|
| **Admin CRM Leads Pipeline** (`new`, `contacted`, `interested`, `follow_up`, `quotation_sent`, `negotiation`, `converted`, `lost` with `lost_reason`) | ✅ (1 Branch, 5 Users) | ✅ (2 Branches, 20 Users) | ✅ (Unlimited Branches & Staff) |
| **Scheduled Follow-Ups & Multi-Channel Activity Logs** (`call`, `email`, `whatsapp`, `note`) | ✅ | ✅ | ✅ |
| **1-Click Lead-to-Customer Conversion** (`CUST-YYYY-XXXX`) | ✅ | ✅ | ✅ |
| **Customer 360° Directory & Co-Traveller Profiles** (GSTIN, passport expiry, DOB, `CustomerPassenger` profiles) | ✅ | ✅ | ✅ |

### B. Packages, Quotations, Bookings & PDF Engine
| Feature (Implemented in Codebase) | Starter | Growth ⭐ | Enterprise |
|---|---|---|---|
| **Tour Package Builder** (Domestic/International, pricing tiers, inclusions/exclusions, cancellation policy) | ✅ | ✅ | ✅ |
| **Day-Wise Itinerary & Fixed Departure Inventory** (`total_seats`, `available_seats`, `price_override`) | ✅ | ✅ | ✅ |
| **Dynamic Quotation Generator + DomPDF A4 Proposal PDF** (`Quotation-QT-XXXXXX.pdf`, profit margin & GST calc) | ✅ | ✅ | ✅ |
| **1-Click Quotation-to-Booking Conversion** (`BK-QT-XXXXXX`) | ✅ | ✅ | ✅ |
| **Central Bookings Console & Payment Collection** (`cash`, `upi`, `bank_transfer`, `credit_card`, `debit_card`, `cheque`) | ✅ | ✅ | ✅ |
| **Branded A4 Travel Voucher PDF & Tax Invoice PDF** (`VCH-YYYY-XXXXXX`, `INV-YYYY-XXXXXX` via DomPDF) | ✅ | ✅ | ✅ |

### C. Accounts, Expenses & Indian GST/TCS Compliance
| Feature (Implemented in Codebase) | Starter | Growth ⭐ | Enterprise |
|---|---|---|---|
| **Payments Ledger & Invoices Console** (Billed, collected & outstanding balance tracking) | ✅ | ✅ | ✅ |
| **Branch-Wise Expense Management** (`EXP-YYYY-XXXXXX` across office, marketing, supplier, salary, travel) | ✅ | ✅ | ✅ |
| **Indian GST & TCS 206C(1G) Compliance Report** (Financial-year GSTR-1 invoice summary with CGST/SGST/IGST/TCS columns) | ✅ | ✅ | ✅ |
| **Bookings CSV Export & Executive BI Reports** (Gross margin %, lead conversion funnel, top packages) | ✅ | ✅ | ✅ |
| **Multi-Branch Staff, HR & Role Setup** (`super_admin`, `admin`, `sales_manager`, `operations_manager`, `accounts_manager`, `travel_consultant`) | 1 Branch / 5 Staff | Up to 2 Branches / 20 Staff | **Unlimited Branches & Staff** |

> *Honest Implementation Note:* Out of the box, 1-click booking invoice issuance defaults to 5% GST split equally into 2.5% CGST + 2.5% SGST (with IGST and TCS fields supported in the invoice schema and GSTR-1 compliance report). Dynamic inter-state IGST auto-switching or custom GST print layouts can be configured during onboarding or via Section 5 add-ons.

### D. Public Holiday Storefront, Service Desks & Customer Portal
| Feature (Implemented in Codebase) | Starter | Growth ⭐ | Enterprise |
|---|---|---|---|
| **Public B2C Travel Marketplace** (`/`, `/packages`, `/destinations`, `/blogs`, `/about`, `/contact`) | ❌ | ✅ | ✅ |
| **CMS Control Center** (Hero Banners, Categories, Testimonials, SEO Travel Blogs, FAQs, Newsletter) | ❌ | ✅ | ✅ |
| **Online Package Checkout + Live Alpine.js Fare Calculator** (25% advance or Pay Later + Auto-CRM Lead sync) | ❌ | ✅ | ✅ |
| **Promotional Coupon Engine** (`fixed` / `percentage`, `min_spend`, `max_discount`, usage limits) | ❌ | ✅ | ✅ |
| **7 Public Service Intake Desks** (Visa, Passport, Flights, Hotels, IRCTC Trains, Volvo/Tempo Buses, Custom Tour Planner — auto-creating tracked CRM leads) | ❌ | ✅ | ✅ |
| **Customer Self-Service Portal** (`/customer/*`: Bookings, Voucher/Invoice PDF downloads, Inquiry tracker, Visa/Passport status, Saved Co-Travellers, Wishlist, Support Ticket submission) | ❌ | ✅ | ✅ |
| **WhatsApp Deep-Link CTAs & Package Sharing Hooks** (`wa.me` links) | ✅ *(CRM channel)* | ✅ *(Storefront + CRM)* | ✅ *(Storefront + CRM)* |

### E. Visa/Passport Desk, Trip Operations & B2B Agent Network
| Feature (Implemented in Codebase) | Starter | Growth ⭐ | Enterprise |
|---|---|---|---|
| **Visa Operations Tracking Desk** (12-stage pipeline, country mapping, appointment/submission dates, fee & consultant assignment) | ❌ | ✅ | ✅ |
| **Passport Operations Tracking Desk** (9-stage pipeline, PSK location, Fresh/Renewal/Tatkal tracking) | ❌ | ✅ | ✅ |
| **Tour Operations, Trip Dispatch & Supplier/Vendor Directory** (Tour leaders, vehicle/driver/guide allocation, supplier GSTIN/PAN/ratings, itemized trip costs) | ❌ | ✅ | ✅ |
| **B2B Travel Agent Portal (`/agent/*`)** (Partner agency login, wholesale net tariffs with live margin & commission preview) | ❌ | ❌ | ✅ |
| **B2B Agent Wallet & Credit Line Settlement** (Wallet balance deduction, Credit Limit utilization, or Pay Later) | ❌ | ❌ | ✅ |
| **Automated B2B Commission Calculation & Instant Wallet Crediting** (`AgentCommission` credited automatically on booking) | ❌ | ❌ | ✅ |
| **Admin B2B Agent Approval, Credit Limit & Commission Control** (`/admin/agents`) | ❌ | ❌ | ✅ |

> *Honest Implementation Scope Note:* Flight, Hotel, IRCTC Train, and Bus public service desks capture structured enquiries and auto-create CRM leads (and records in their respective tables), while **Visa** and **Passport** include dedicated Admin Operations Tracking Desks out of the box. Standalone Admin PNR/ticketing queues, admin support-ticket reply screens, document upload vaults, and live Razorpay webhook verification are available as optional custom add-ons (see Section 5).

---

## 4. One-Time Setup & Onboarding Fee Breakdown

Your one-time setup fee ensures your agency goes live cleanly with zero technical friction — and drops by **50% when you choose Annual Billing**.

| Tier | Standard Setup Fee (Monthly Plan) | Annual Setup Fee (**50% OFF**) |
|---|---:|---:|
| **Starter** | ₹2,399 | **₹1,200** |
| **Growth** ⭐ | ₹4,499 | **₹2,250** |
| **Enterprise** | ₹7,499 | **₹3,750** |

### What Your Setup Fee Covers for Your Travel Business
1. **Cloud Provisioning & Domain/SSL Setup:** Dedicated Indian cloud instance provisioning, subdomain or custom domain DNS mapping (`A`/`CNAME`), HTTPS SSL activation, and SMTP email delivery setup.
2. **Agency Branding & GST Template Configuration:** Upload your agency logo, branch addresses, GSTIN, PAN, SAC code (`998551`/`998555`/`998559`), default GST rates, NEFT/RTGS bank coordinates, and UPI ID across your A4 **Quotation**, **Voucher**, and **Tax Invoice** PDFs.
3. **Master Data & Catalog Seeding:** Import your initial Destinations, Tour Packages (with day-wise itineraries & fixed departures), Suppliers/DMCs (with GSTIN/PAN), Customer list, and (on Enterprise) initial B2B Sub-Agent profiles with commission rates and credit limits.
4. **Role & Branch Structuring:** Configure your staff accounts across sales, operations, accounts, and branch offices.
5. **Live Team Training (Hindi & English):** Hands-on remote onboarding sessions for your travel consultants, ops team, and accounts desk — covering Lead-to-Quotation-to-Booking, Voucher/Invoice PDF generation, and GST/TCS reporting.
6. **Go-Live WhatsApp Support:** Priority WhatsApp onboarding channel for the first 30 days to ensure smooth daily adoption.

---

## 5. Optional Add-Ons & Customizations

Only pay for extra scale or external third-party integrations when your business needs them:

| Add-On / Customization | Pricing | Notes |
|---|---|---|
| **Extra Branch / City Office** *(Starter / Growth)* | ₹299 / branch / mo | Unlimited branches already included in Enterprise |
| **Extra Managed Cloud SSD Storage (+25 GB)** | ₹149 / mo *(or ₹1,490 / yr)* | Expand PDF, package media & document capacity anytime |
| **Additional Staff Seats** *(Starter / Growth)* | ₹99 / user / mo | Unlimited staff included in Enterprise |
| **Razorpay / PayU / UPI Gateway Live Integration** | ₹1,199 one-time *(setup)* | Connects live Razorpay/PayU/UPI checkout, signature verification & webhooks to replace simulated advance checkout *(gateway MDR charged directly by provider)* |
| **WhatsApp Business Cloud API & DLT SMS Setup** | ₹1,499 one-time *(setup)* | Automated quotation/voucher alerts & follow-ups via approved BSP + TRAI DLT templates *(Meta/DLT message credits billed at actuals)* |
| **Legacy Data Migration (Excel / Old CRM)** | ₹1,499 – ₹5,999 one-time | Cleaning & bulk-importing historical customers, leads, packages, and past booking balances |
| **Custom Print Format / Tally Export / IGST Rule Engine** | ₹1,499 – ₹4,499 per deliverable | Dynamic state-based CGST+SGST vs IGST auto-switching, custom A4 PDF layouts, or Tally XML/CSV voucher export |
| **Dedicated Admin Desks & REST API Extensions** | Custom Quote *(from ₹2,999)* | Standalone Admin CRUD screens for Flight/Hotel/Train/Bus PNR queues, Admin Support Ticket reply desk, Document Vault uploads, or `api.php` mobile endpoints |
| **Dedicated On-Site Agency Training (Major Indian Cities)** | ₹2,999 / day + travel & stay at actuals | In-person training for large multi-desk teams (Delhi NCR, Mumbai, Bengaluru, Ahmedabad, Jaipur, Pune, Hyderabad) |

---

## 6. Indian Market Positioning & ROI Justification

### How `thrumble.traveller` Compares to Indian Travel Tech Alternatives

| Comparison Parameter | Legacy Indian Travel ERPs *(Sembark, HelloGTX, Trawex, TravelCarma)* | **thrumble.traveller (Thrumble)** |
|---|---|---|
| **Monthly / Annual Software Cost** | ₹4,000 – ₹20,000+/mo *(often per-module pricing for CRM, B2C, B2B)* | **₹749 – ₹2,699/mo** *(₹624 – ₹2,249/mo on Annual)* |
| **Portal Setup / Implementation Fee** | ₹25,000 – ₹1,00,000+ | **₹2,399 – ₹7,499** *(just **₹1,200 – ₹3,750** on Annual)* |
| **Managed Indian Cloud Hosting** | Often billed extra or requires your own VPS/DevOps | **₹0 Included Free** (India servers, SSL, daily backups) |
| **4-in-1 Unified Portal Architecture** | Usually sold as separate add-ons (B2C + B2B + CRM) | **Public Storefront + Customer Portal + B2B Agent Desk + Admin ERP** in one system |
| **Indian Compliance & Trade Fit** | Frequently needs paid customization for TCS/GSTR-1 | Native `₹`, SAC `998551`/`998555`/`998559`, CGST/SGST/IGST, TCS `206C(1G)`, PSK & IRCTC workflows |

### Realistic ROI Calculation for an Indian Tour Operator

Consider a mid-sized Indian domestic/outbound agency on the **Growth Annual Plan** (**₹14,990/yr**, or **~₹1,249/mo** effective + ₹2,250 one-time setup = **₹17,240 Year-1 total**, ~₹41/day subscription):

1. **Prevent Just 1 Missed Follow-Up / Month:**  
   With structured CRM follow-ups, multi-channel activity logs, and instant branded DomPDF quotations, converting **just 1 additional ₹75,000 couple/family package per month** at a standard 12% margin adds **₹9,000/month in gross profit** — **7.2x the entire Growth subscription cost**.
2. **Eliminate Server & Website Agency Retainers:**  
   Included managed cloud hosting + CMS storefront + SSL + daily backups saves **₹1,500 – ₹5,000/month** (₹18,000 – ₹60,000/yr) in separate hosting and WordPress/DevOps maintenance bills — already exceeding the entire annual Growth subscription.
3. **Stop Commission & Margin Leakage (Enterprise B2B):**  
   On the **Enterprise Plan (~₹2,249/mo effective on Annual, ₹26,990/yr)**, automated B2B wallet deductions, credit-limit caps, and instant `AgentCommission` ledger tracking prevent manual Excel reconciliation errors across sub-agents. Avoiding even **one ₹10,000 billing/credit leak per quarter (₹40,000/yr)** pays for the **entire Enterprise Annual subscription** (and is **3.3x** the ₹12,000/yr upgrade difference over Growth).

**Payback Period:** Most active Indian travel agencies recover their entire annual `thrumble.traveller` investment within the **first 1 to 2 converted holiday bookings**.

---

## 7. Billing Terms, GST & Frequently Asked Questions

### Billing, Tax & Data Policies
- **GST & Input Tax Credit (ITC):** All listed prices are exclusive of **18% GST** (SAC `998314` — IT design/SaaS services). For example, Growth Annual (₹14,990 + ₹2,250 setup = ₹17,240) carries ₹3,103.20 GST (₹20,343.20 total), and registered businesses receive a compliant GST Tax Invoice carrying our GSTIN and your agency's GSTIN for **100% ITC claim**.
- **Accepted Payment Modes:**
  - *Monthly & Annual Plans:* UPI, NEFT / RTGS / IMPS, Debit/Credit Card.
  - *Annual Plans Only:* Company Cheque / Demand Draft (activated upon realization).
- **Upgrade & Downgrade Policy:** Upgrade anytime (Starter → Growth → Enterprise) by paying only the pro-rata difference for your remaining billing cycle, plus any setup difference if moving to a higher portal tier. Downgrades take effect at the next renewal cycle.
- **100% Data Ownership & Export Guarantee:** Your customer database, leads, bookings, invoices, and agent ledgers belong strictly to you. Export your Bookings via built-in CSV anytime, or request a full SQL/CSV archive upon offboarding — zero vendor lock-in.
- **Cancellation Policy:** Monthly plans can be cancelled before the next billing date with zero penalty. Annual plans are billed upfront for 12 months (10 months paid + 2 months free) and remain active through the end of the paid term.

### Frequently Asked Questions (Indian Travel Trade)

**1. Do we need to buy AWS, Hostinger, or a separate server for our travel website and ERP?**  
No. Managed hosting on Indian cloud nodes (Mumbai/Hyderabad), SSL certificates, daily encrypted database backups, and security patches are included at **₹0 extra** on Starter, Growth, and Enterprise.

**2. Does `thrumble.traveller` handle Indian GST on Tour Packages (5% without ITC) and TCS u/s 206C(1G)?**  
Yes. The system includes pre-seeded Indian tax rules for Tour Operator Services (`SAC 998551`/`998555` at 5% GST), Travel Agency Commission (`SAC 998559` at 18% GST), TCS u/s `206C(1G)` fields, GSTIN/PAN on Customers, Suppliers, and B2B Agents, and a financial-year GSTR-1 GST & TCS Compliance Report (`/admin/accounts/gst`). *(Note: 1-click booking invoice issuance defaults to 2.5% CGST + 2.5% SGST; if you need automatic state-wise IGST switching or custom invoice layouts, we configure that cleanly via our customization add-on.)*

**3. Can our sub-agents log in and book using prepaid wallets or approved credit limits?**  
Yes — on the **Enterprise** plan. Your sub-agents get a dedicated `/agent/*` B2B portal showing published MRP, their commission %, and effective net cost. They can settle bookings via **Prepaid Wallet**, **Credit Limit**, or **Pay Later**, with commissions auto-credited straight to their wallet.

**4. Is Razorpay live payment gateway and automated WhatsApp messaging included out of the box?**  
`thrumble.traveller` includes Razorpay credential configuration in Admin Settings, simulated advance checkout recording on the storefront, and `wa.me` WhatsApp deep-links/sharing out of the box. Live Razorpay/PayU/UPI webhook signature verification (₹1,199 one-time) and automated WhatsApp Business Cloud API / DLT SMS templates (₹1,499 one-time) are available as optional one-time setup add-ons (Section 5) since they require your own merchant/BSP keys and TRAI DLT registration.

**5. Can we start on Starter for internal CRM/Quotations and later launch the B2C website & B2B Agent network?**  
Absolutely. Start on **Starter** (₹749/mo or ₹7,490/yr) to streamline your leads, DomPDF quotations, and GST/TCS invoicing, then upgrade to **Growth** (to enable the B2C storefront, 7 service desks, Customer portal & Visa/Passport desk) or **Enterprise** (to unlock unlimited branches and the B2B Sub-Agent Wallet network) without losing a single record.
