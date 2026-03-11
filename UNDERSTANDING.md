# 📖 POS SaaS - Complete Product Understanding Guide

> A comprehensive reference document for understanding the E-POS SaaS platform — its features, architecture, workflows, and terminology.

---

## 🎯 1. What Is This Product?

**E-POS SaaS** is a cloud-based **Point-of-Sale and Inventory Management System** delivered as a Software-as-a-Service (SaaS) platform.

### Target Industries
- 🏪 **Retail Stores** — General merchandise, electronics, clothing, convenience stores
- 🛒 **Supermarkets & Grocery Chains** — Large-format retail operations
- 📦 **Wholesale & Distribution** — Bulk purchasing and reselling operations
- 🏬 **Multi-Branch Businesses** — Organizations operating across multiple locations

### Problems It Solves
| Before (Manual Process) | After (With E-POS SaaS) |
|-------------------------|-------------------------|
| Handwritten billing registers | Automated digital billing with receipt printing |
| Manual stock counting | Real-time inventory tracking across warehouses |
| Paper-based customer records | Centralized customer database with purchase history |
| No visibility across branches | Unified dashboard for all store locations |
| End-of-month guesswork | Instant profit & loss reports with analytics |

### Real-World Example
> A pharmacy chain owner with 3 branches previously had to visit each store to check stock levels and daily sales. With E-POS SaaS, all three stores' data is accessible from a single dashboard — anytime, anywhere.

---

## 🧩 2. Core Features — All Modules Explained

### 📊 2.1 Dashboard
The landing screen after login, providing a real-time **business overview at a glance**.

**Key Widgets:**
- Today's **sales and purchase** totals (with all-time comparisons)
- **Top-selling products** ranked by volume
- **Stock alerts** — products running low on inventory
- **Top customers** — highest-spending buyers
- **Weekly/Yearly sales charts** — visual trend analysis
- **Recent sales** — latest transaction feed

> **Example:** Dashboard displays — "Today's Sales: $3,200 | Top Product: Wireless Earbuds (45 units) | Low Stock Alert: USB Cables (only 8 remaining)"

---

### 📦 2.2 Products Management
The central module for managing the entire product catalog.

**Features:**
- ➕ **Product Creation** — Add products with name, price, images, and categorization
- 📂 **Categories** — Organize products into hierarchical groups (Electronics, Grocery, Apparel, etc.)
- 🏷️ **Brands** — Associate products with manufacturer brands
- 📊 **Variants** — Manage product variations such as size, color, and storage capacity (e.g., T-Shirt: Red/Medium, Blue/Large)
- 🔖 **Barcode Generation** — Generate and print barcodes for product labeling
- 📥 **Bulk Import/Export** — Upload or download product data via Excel files
- 📏 **Units of Measurement** — Configure units like kg, piece, litre, dozen, etc.

> **Example:** Adding "Samsung Galaxy S24" — Category: Smartphones → Brand: Samsung → Variants: 128GB Black ($799), 256GB White ($899) → Generate and print barcode labels

---

### 🛒 2.3 Sales / POS Screen
The **primary billing interface** — the most frequently used module in day-to-day operations.

**POS Screen Features:**
- 🔍 **Product search** by name or **barcode scanning**
- 🛍️ **Cart management** — add, remove, and adjust item quantities
- 💰 **Discounts** — apply percentage-based or fixed-amount discounts
- 🧾 **Automatic tax calculation** based on configured tax rates
- 💳 **Multiple payment methods** — Cash, Card, Check, Bank Transfer, and custom methods
- 🖨️ **Receipt printing** with customizable format
- ⏸️ **Hold/Suspend sale** — pause an in-progress sale and resume it later
- 💵 **Partial payments** — accept partial payment and track the outstanding balance
- 🖥️ **Dual-screen support** — display the order summary on a customer-facing screen

**POS Register (Cash Drawer Management):**
- Open register at the start of a shift with a specified opening cash balance
- Close register at the end of a shift — the system calculates expected vs. actual cash and records any discrepancies

**Payment Status Tracking:**

| Status | Description |
|--------|-------------|
| Paid ✅ | Full payment received |
| Partial ⚠️ | Partial payment received; balance outstanding |
| Pending ❌ | No payment received yet (credit sale) |

> **Example:** Customer approaches the counter → Scan: Noodles x5 ($3.00), Milk x2 ($5.00) → Subtotal: $20.00 → Tax: $1.00 → Total: $21.00 → Customer pays $25.00 cash → Change: $4.00 → Receipt printed

---

### 🏭 2.4 Purchases
Records all **procurement transactions** from suppliers to replenish inventory.

**Features:**
- 📝 **Purchase order creation** — specify products, quantities, and unit costs
- 🏢 **Supplier selection** — link the purchase to a registered supplier
- 📦 **Warehouse assignment** — designate which warehouse receives the goods
- 💰 **Tax and shipping costs** — include additional charges in the total
- 💵 **Payment tracking** — record full or partial payments with outstanding balance tracking
- 📄 **PDF generation** — download purchase orders as PDF documents

> **Example:** Order from Supplier "Dairy Corp" — Milk 500 litres @ $1.00 = $500.00 → Tax: $25.00 → Shipping: $15.00 → Total: $540.00 → Paid $300.00 today, balance due next week

---

### 📋 2.5 Quotations
Create **price estimates** for customers without generating an actual sale.

**Features:**
- Prepare detailed rate sheets and price estimates
- Export quotations as PDF documents and share with customers
- **One-click conversion** to a sale once the customer approves
- Track quotation status (Pending, Accepted, Rejected)

> **Example:** A corporate client requests pricing for 50 office desks → Create quotation: 50 x $200 = $10,000 (with 10% bulk discount = $9,000) → Client approves → Convert to Sale with one click

---

### 🔄 2.6 Transfers
Facilitates **inter-warehouse inventory movement** for businesses operating multiple storage locations.

> **Example:** The Delhi warehouse has excess stock of a product while the Mumbai warehouse is running low → Create a transfer of 500 cartons from Delhi to Mumbai

---

### ↩️ 2.7 Returns
Handles **reverse transactions** for both sales and purchases.

**Sale Returns (Customer Returns):**
- Process returns for defective, damaged, or unwanted items
- Issue refunds and automatically restore returned items to inventory

**Purchase Returns (Supplier Returns):**
- Return defective or incorrect goods received from suppliers
- Track refund or replacement requests from suppliers

> **Example:** A customer returns a phone purchased for $500 due to a screen defect → Sale Return created → $500 refund issued → Phone added back to inventory

---

### 📊 2.8 Stock Adjustments
Reconciles **discrepancies between physical stock counts and system records**.

Common adjustment scenarios:
- **Shrinkage/Theft** — Reduce stock to match actual count
- **Counting errors** — Correct previously inaccurate records
- **Damaged goods** — Write off damaged inventory with documented reasons

> **Example:** System shows 100 packets of chips, physical count reveals 95 → Adjustment: -5 units (Reason: Damaged during storage)

---

### 👥 2.9 People Management

**Customers:**
- Maintain customer profiles (name, phone, email, address)
- View complete purchase history per customer
- Generate "Best Customers" analytics reports
- Bulk import customer data via Excel

**Suppliers:**
- Maintain supplier profiles and contact information
- Track purchase history and outstanding payments per supplier
- Generate supplier performance reports

**Users/Staff:**
- Add and manage staff accounts within the system
- Assign specific roles and granular permissions to each user
- Control access to modules and actions on a per-user basis

> **Example:** "Ramesh — Cashier — POS screen access only | Sita — Manager — Sales, Purchases, and Reports access"

---

### 📈 2.10 Reports
Comprehensive **business intelligence and analytics** module.

| Report | Description |
|--------|-------------|
| **Sales Report** | Transaction history filtered by date, customer, product, or warehouse |
| **Purchase Report** | Procurement records filtered by supplier, date, or warehouse |
| **Stock Report** | Current inventory levels across all products and warehouses |
| **Profit & Loss** | Revenue, cost of goods, expenses, and net profit analysis |
| **Top Selling Products** | Products ranked by sales volume or revenue |
| **Customer Report** | Customer-wise purchase analysis and ranking |
| **Supplier Report** | Supplier-wise procurement and payment summary |
| **Warehouse Report** | Stock levels and movement per warehouse location |
| **Expense Report** | Categorized expense breakdown over selected periods |
| **Product Quantity Report** | Remaining stock quantities for all products |

All reports are **exportable to Excel** for further analysis.

> **Example:** End-of-month Profit & Loss Report — Total Sales: $50,000 | Total Purchases: $35,000 | Expenses: $5,000 | **Net Profit: $10,000**

---

### 💰 2.11 Expenses
Track and categorize all **operational expenditures**.

- Create expense categories (Rent, Utilities, Salaries, Transportation, etc.)
- Record individual expenses with date, amount, and category
- Associate expenses with specific users or warehouses
- Analyze spending patterns through expense reports

> **Example:** "Electricity Bill — $400 | Monthly Rent — $1,500 | Delivery Staff Salary — $900"

---

### ⚙️ 2.12 Settings
System-wide configuration and customization options.

**General Settings:**
- Business name, logo, and address
- Currency selection (USD, EUR, INR, etc.)
- Tax rate configuration

**POS Settings:**
- POS screen layout customization
- Receipt format configuration (logo, header text, footer text)
- Dual-screen display toggle

**Communication Settings:**
- SMS gateway configuration for OTP and notifications
- SMS template customization
- Email template configuration

**Payment Method Configuration:**
- Enable or disable available payment methods
- Configure custom payment methods as needed

---

### 🏢 2.13 Warehouses
Manage **multiple storage locations** and track inventory distribution.

- Configure warehouse names, addresses, and details
- Track stock levels independently per warehouse
- View product availability across all locations at a glance

> **Example:** "Main Store (Downtown) — 500 products | Warehouse 2 (Suburb) — 300 products | Warehouse 3 (Industrial Area) — 200 products"

---

### 🌐 2.14 Languages & Localization
Multi-language support for international usability.

- Pre-configured languages including English, Arabic (with RTL support), and Vietnamese
- Administrators can add new languages through the translation interface
- Each user can select their preferred language independently
- Built-in translation management tool for customizing labels

---

### 👨‍💼 2.15 HRM / Payroll
Human Resource Management features for **staff and payroll administration** (available as an extended module).

---

### 📒 2.16 Accounting
Financial record-keeping module for tracking **income, expenses, and overall financial health** of the business.

---

### 🔑 2.17 Superadmin Features
Administrative controls exclusively for the **platform owner** who operates the SaaS infrastructure.

**Superadmin Capabilities:**
- 📊 **Dashboard** — Platform-wide metrics: total subscribers, revenue, active plans
- 📋 **Plan Management** — Create and configure subscription plans (e.g., Basic $9.99/mo, Pro $29.99/mo, Enterprise $49.99/mo)
- 👥 **Subscriber Management** — View, activate, suspend, or manage tenant accounts
- 💳 **Subscription Tracking** — Monitor payments, renewals, and cancellations
- 💱 **Currency Management** — Configure available currencies across the platform
- 🌍 **Language Management** — Add or modify supported system languages
- 🎨 **Front CMS** — Manage the public-facing landing page and website content
- 🤝 **Partners** — Manage partner logos and details displayed on the website
- 💬 **Testimonials** — Curate customer testimonials for marketing purposes
- ❓ **FAQs** — Manage the Frequently Asked Questions section

> **Example:** Superadmin configures 3 plans: Starter ($4.99/mo — 1 store, 100 products), Business ($14.99/mo — 3 stores, unlimited products), Enterprise ($49.99/mo — unlimited everything)

---

## 👤 3. User Roles & Access Control

### Role Hierarchy

```
🔴 SUPERADMIN (Platform Owner)
    └── 🟠 ADMIN (Business Owner / Tenant)
            └── 🟢 SUB-USERS (Staff with Custom Roles)
                    ├── Manager
                    ├── Cashier
                    ├── Warehouse Staff
                    └── Accountant (etc.)
```

### 🔴 Superadmin — Platform Owner
- Full control over the entire SaaS platform
- Creates and manages subscription plans
- Manages all tenant/subscriber accounts
- Administers the public-facing website content
- Monitors platform-wide revenue and analytics
- **Access Scope:** `/app/admin/*` routes

> **Analogy:** Similar to the owner of Shopify — they manage the platform itself, not individual stores.

### 🟠 Admin — Business Owner (Tenant)
- Full control over their own business account
- Can add staff members and define custom roles
- Can create and manage multiple store locations
- Access to all system settings within their tenant
- Can view all reports and analytics for their business
- Manages their subscription plan
- **Access Scope:** All modules within their tenant

> **Analogy:** Similar to a store owner — they manage everything within their own business.

### 🟢 Sub-Users — Staff Members
- Access is **strictly limited** to permissions granted by their Admin
- Can only access **assigned store locations**

**Common Role Configurations:**

| Role | Typical Permissions |
|------|-------------------|
| **Manager** | Sales, Purchases, Reports, Stock Management — nearly all modules except Settings |
| **Cashier** | POS Screen only, create Sales, basic Customer lookup |
| **Warehouse Staff** | Stock management, Transfers, Adjustments, view Products |
| **Accountant** | Reports, Expenses, Payment tracking |

### Permission System
Permissions follow a consistent naming pattern: `action_resource`

**Available Actions:** `manage`, `create`, `view`, `edit`, `delete`

**Available Resources:** `dashboard`, `products`, `sales`, `purchases`, `customers`, `suppliers`, `warehouses`, `reports`, `settings`, `transfers`, `adjustments`, `quotations`, `expenses`, `users`, `roles`, and more.

> **Example:** A Cashier role is assigned only `manage_pos_screen` and `manage_sale` permissions. They cannot access reports, settings, or any other module.

---

## 🔄 4. Business Workflow — A Typical Day

### 🌅 Opening — Start of Business Day
```
1. Staff members LOG IN with their credentials
2. Cashier OPENS the POS REGISTER with a starting cash balance (e.g., $200 for making change)
3. Manager reviews the DASHBOARD — yesterday's summary, low stock alerts, pending orders
4. Warehouse staff checks STOCK LEVELS — identifies items that need to be reordered
```

### 🌞 During the Day — Active Operations
```
5. CUSTOMERS arrive → Billing is processed on the POS SCREEN
   - Scan/search products → Add to cart → Collect payment → Print receipt

6. SUPPLIER deliveries arrive → Record PURCHASE transactions
   - Verify received goods → Create purchase entry → Inventory is automatically updated

7. Customer requests a RETURN → Create a SALE RETURN
   - Inspect returned product → Process return entry → Issue refund → Stock is restored

8. Customer requests a PRICE ESTIMATE → Create a QUOTATION
   - Prepare rate sheet → Send PDF to customer → Convert to Sale upon approval

9. STOCK TRANSFER between warehouses
   - Identify warehouse with low stock → Create transfer → Ship → Receive at destination

10. Record daily EXPENSES
    - Utility bills, staff meals, transportation — all logged with category and amount
```

### 🌙 Closing — End of Business Day
```
11. Cashier CLOSES the POS REGISTER
    - System calculates: Expected cash $3,200 | Actual cash counted $3,180
    - Discrepancy of $20 is automatically recorded

12. Manager reviews end-of-day REPORTS
    - Total sales, profit margins, top-performing products
    - Identifies low-stock items for next day's purchase orders

13. Owner reviews the DASHBOARD remotely
    - Combined data across all store locations
    - Weekly and monthly trend analysis
```

### 📊 End of Month — Periodic Review
```
14. Generate PROFIT & LOSS report for the month
15. Conduct STOCK AUDIT — create adjustments for any discrepancies
16. Review TOP CUSTOMERS — plan loyalty programs or promotions
17. Review SUPPLIER REPORT — verify outstanding payments
18. Analyze EXPENSE REPORT — identify cost optimization opportunities
```

---

## 📚 5. Key Terminology

| Term | Full Form | Description |
|------|-----------|-------------|
| **POS** | Point of Sale | The billing counter interface where sales transactions are processed |
| **SaaS** | Software as a Service | Cloud-hosted software accessed via the internet; no local installation required |
| **Tenant** | — | An individual subscriber (company/business) using the platform with their own isolated account |
| **Multi-Tenant** | — | Architecture where a single platform serves multiple independent businesses with isolated data |
| **Warehouse** | — | A physical storage location where inventory is kept and tracked |
| **SKU** | Stock Keeping Unit | A unique identifier assigned to each product for tracking purposes |
| **Barcode** | — | A machine-readable code printed on products for quick scanning during sales |
| **Invoice** | — | A formal document detailing a transaction, including items, quantities, and amounts |
| **Quotation** | — | A price estimate provided to a customer before a sale is confirmed |
| **Purchase Order** | — | A formal order placed with a supplier to procure goods |
| **Stock Adjustment** | — | A manual correction to inventory records when physical stock differs from system records |
| **Transfer** | — | The movement of inventory from one warehouse to another |
| **POS Register** | — | A record of the cash drawer, tracking opening balance, transactions, and closing balance per shift |
| **Variant** | — | A specific version of a product differentiated by attributes such as size, color, or capacity |
| **Payment Status** | — | The current state of payment for a transaction: Paid, Partial, or Pending |
| **Discount** | — | A reduction in price, applied as a percentage or fixed amount |
| **Tax** | — | A government-imposed levy (e.g., GST, VAT, Sales Tax) added to the transaction total |
| **Expense** | — | An operational cost incurred in running the business (rent, utilities, salaries, etc.) |
| **Role** | — | A named collection of permissions that defines what a user can do in the system |
| **Permission** | — | A specific authorization to perform a particular action on a particular resource |
| **Subscription** | — | A recurring payment plan that grants access to the SaaS platform |
| **Plan** | — | A subscription tier with defined feature limits (e.g., Basic, Pro, Enterprise) |
| **RBAC** | Role-Based Access Control | A security model where access rights are assigned based on user roles |
| **2FA** | Two-Factor Authentication | An additional security layer requiring a second verification step (e.g., OTP via authenticator app) |
| **CMS** | Content Management System | A module for managing website and landing page content |
| **RTL** | Right-to-Left | Text direction support for languages such as Arabic and Hebrew |
| **CRUD** | Create, Read, Update, Delete | The four fundamental data operations performed on any record |
| **Hold Sale** | — | A paused/suspended sale that can be resumed at a later time |
| **Dual Screen** | — | A feature that displays the order summary on a separate customer-facing monitor |

---

## 🏗️ 6. Multi-Tenant Architecture

### What Is Multi-Tenancy?
Multi-tenancy is an architecture where a **single instance of the software serves multiple independent businesses** (tenants), with each tenant's data fully isolated from the others.

**Analogy:** Think of an apartment building — each apartment has its own lock, its own furnishings, and its own residents. No tenant can access another tenant's apartment. The SaaS platform operates on the same principle.

```
🏢 POS SaaS Platform (The Building)
├── 🏠 Tenant 1: "Metro Electronics" (Apartment 101)
│   ├── Database: tenant_abc123
│   ├── Users: John (Admin), Sarah (Cashier), Mike (Manager)
│   ├── Stores: Downtown Store, Suburb Store
│   └── Data: Products, Sales, Customers — fully isolated
│
├── 🏠 Tenant 2: "Fresh Grocery" (Apartment 102)
│   ├── Database: tenant_def456
│   ├── Users: David (Admin), Emily (Cashier)
│   ├── Stores: Main Store
│   └── Data: Products, Sales, Customers — fully isolated
│
└── 🏠 Tenant 3: "Fashion Hub" (Apartment 103)
    ├── Database: tenant_ghi789
    ├── Users: Priya (Admin), Rahul (Manager)
    ├── Stores: Mall Outlet, Online Store
    └── Data: Products, Sales, Customers — fully isolated
```

### Key Architectural Principles
1. **Separate Databases** — Each tenant operates on its own isolated database (`tenant_<uuid>`)
2. **Complete Data Isolation** — No tenant can view, access, or modify another tenant's data
3. **Independent Configuration** — Each tenant configures their own currency, tax rates, receipt formats, and preferences
4. **Subscription-Based Access** — Each tenant pays for a subscription plan that defines their feature limits
5. **Multi-Store Within Tenant** — A single tenant can operate multiple store locations under one account

### Multi-Store Architecture (Within a Single Tenant)
```
🏠 Metro Electronics (1 Tenant Account)
├── 🏪 Store 1: Downtown Branch
│   ├── Staff: 3 cashiers, 1 manager
│   ├── Warehouse: Downtown Storage
│   └── Sales: Tracked independently
├── 🏪 Store 2: Suburb Branch
│   ├── Staff: 2 cashiers
│   ├── Warehouse: Suburb Storage
│   └── Sales: Tracked independently
└── 📊 Admin Dashboard: Consolidated view across all stores
```

### How Tenant Isolation Works
1. User **logs in** with their credentials
2. System identifies which **tenant** the user belongs to
3. The corresponding **tenant database** is connected
4. The user can only access **their own tenant's data**
5. Staff users are further restricted to only their **assigned store locations**

---

## 💳 7. Payment & Subscription System

### Business Transaction Payments
| Method | Description |
|--------|-------------|
| 💵 Cash | Physical cash payment |
| 💳 Card | Credit or debit card payment |
| 📝 Check | Payment via bank check |
| 🏦 Bank Transfer | Direct bank-to-bank transfer |
| 📱 Custom | Administrators can create additional payment methods as needed |

### SaaS Subscription Payment Gateways
| Gateway | Primary Region |
|---------|----------------|
| 💳 Stripe | International (US, Europe, and global) |
| 🅿️ PayPal | International |
| 🇮🇳 Razorpay | India |
| 🌍 Paystack | Africa (Nigeria, Ghana, South Africa, etc.) |

---

## 🔐 8. Security Features

- 🔑 **Password Authentication** — Secure login with email and password
- 📱 **Two-Factor Authentication (2FA)** — Optional Google Authenticator integration for enhanced security
- 🎫 **API Token Security** — Laravel Sanctum-based token authentication with configurable expiry (default: 5,000 minutes)
- 🛡️ **Role-Based Access Control (RBAC)** — Granular permission system ensuring users can only perform authorized actions
- 📧 **Email Verification** — Mandatory email verification upon account registration
- 🔒 **Tenant Data Isolation** — Complete database-level separation between tenant accounts
- 🚫 **CSRF Protection** — Built-in protection against cross-site request forgery attacks

---

## 📁 9. Quick File Reference

| Component | Location |
|-----------|----------|
| Backend Models | `/app/Models/*.php` (68 models) |
| API Controllers | `/app/Http/Controllers/API/*.php` (37 controllers) |
| Superadmin Controllers | `/app/Http/Controllers/Sadmin/*.php` (14 controllers) |
| Route Definitions | `/routes/api.php`, `/routes/sadmin.php`, `/routes/web.php` |
| Database Migrations | `/database/migrations/` (132 migration files) |
| Frontend Components | `/resources/pos/src/components/` |
| Redux State Management | `/resources/pos/src/store/` |
| Frontend Routes | `/resources/pos/src/routes.js` |
| Configuration Files | `/config/*.php` |
| Language/Locale Files | `/resources/pos/src/locales/` |

---

## 🔢 10. System Statistics

| Component | Count |
|-----------|-------|
| Database Models | 68 |
| API Controllers | 37 (tenant) + 14 (superadmin) = 51 total |
| Database Migrations | 132 |
| Permissions | 50+ |
| Payment Gateways | 4 (Stripe, PayPal, Razorpay, Paystack) |
| Report Types | 20+ |
| Supported Languages | 3+ (extensible via admin panel) |

---

## 🎯 11. Summary

> **E-POS SaaS is a comprehensive, cloud-based Point-of-Sale and Inventory Management platform that enables retail and wholesale businesses to manage billing, inventory, procurement, staff, and financial reporting — all from a single unified system. Built on a multi-tenant architecture, it ensures complete data isolation for each subscribing business while supporting multiple store locations, warehouses, and user roles within each account.**

---

*Last Updated: March 2026*
*This document is intended for all team members — technical and non-technical alike.*
