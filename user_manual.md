# User Manual — Gerry's Grill SM City Lucena Inventory System

**System Version:** Django 6.1 (Production Deployment)  
**Branch Scope:** Gerry's Grill — SM City Lucena  
**Live Application:** [https://FrancoB05.pythonanywhere.com](https://FrancoB05.pythonanywhere.com)  

---

## 1. System Overview & User Roles

The **Gerry's Grill SM City Lucena Inventory System** is a web-based branch inventory, recipe costing, and transparency audit platform designed around strict separation of duties. There is no public self-registration; all accounts are provisioned internally.

### Role Access Matrix

| Role | Primary Workspace | Core Capabilities | Restricted From |
| :--- | :--- | :--- | :--- |
| **System Administrator** (`SYSTEM_ADMIN`) | System Admin Console (`/system-admin/`) | Provision, edit, deactivate, unlock, or reset passwords for System Admin, Store Manager, and Staff accounts; view system-wide analytics & security audit logs; access Django Admin (`/secure-branch-admin/`) if superuser. | Modifying daily branch inventory items, dish orders, or operational stock deductions. |
| **Store Manager** (`STORE_MANAGER`) | Branch Workspace (`/`) | View branch KPIs & valuation; add, edit, restock, and delete raw ingredients; run Dish Orders & Kitchen Deductions; reverse completed deductions (with mandatory audit reason); export Transparency Reports (`.xlsx` / `.pdf`). | Provisioning user accounts or altering security audit trails. |
| **Branch Staff** (`STAFF`) | Branch Workspace (`/`) | View branch KPIs & live stock health; inspect Inventory levels; calculate and commit Dish Orders & Kitchen Deductions; view Menu & Recipes; view Transaction & Audit Logs; export reports. | Adding, editing, or deleting raw ingredients; reversing completed deductions; managing user accounts. |

---

## 2. Logging In & Account Security

### Signing In
1. Navigate to the login page (`/` or `/accounts/login/`).
2. Enter your assigned **Account ID** (e.g., `MGR-LUC-001`, `STF-LUC-001`, or `DEV-ADMIN-001`) and **Password**.
3. Click **Sign In**. The system routes you automatically to either the **Branch Workspace Dashboard** (Store Manager / Staff) or the **System Admin Console** (System Administrator).

> **Note on Credentials:**
> - **Local Development (`DJANGO_DEBUG=True`):** Default seeded passwords documented in `README.md` are active.
> - **Live Production (`DJANGO_DEBUG=False`):** Unique, cryptographically random passwords are generated at seed time and provided privately to authorized evaluators.

### Security Protections
- **Brute-Force Lockout:** Repeated failed login attempts trigger a temporary 15-minute lockout both per `Account ID + IP` and across the `Account ID` globally to prevent credential stuffing and IP-rotation attacks.
- **Session Invalidation:** Changing a password or modifying a user's role immediately revokes active database sessions for that account.
- **No-Cache Headers:** Authenticated pages send `Cache-Control: no-store` headers so sensitive branch data cannot be viewed via the browser Back button after signing out.

---

## 3. Profile & Avatar Management

1. Click your **profile avatar / name badge** in the top-right header bar to open the **Profile & Avatar Modal**.
2. **Upload or Update Photo:** Select a `JPG`, `PNG`, or `WebP` image (up to `2 MB`, minimum `64 × 64` px). The system automatically center-crops, resizes, strips EXIF metadata, and serves the avatar exclusively through an authenticated endpoint (`/accounts/profile/avatar/file/`).
3. **Remove Photo:** Click **Remove Photo** to revert to your default initials badge.

---

## 4. Branch Workspace Guide (Store Manager & Staff)

### 4.1 Workspace Dashboard (`/`)
The dashboard provides an instant operational snapshot of SM City Lucena:
- **KPI Summary Cards:** Total inventory items (`97`), total branch stock valuation (`₱`), healthy stock count, and combined low-stock alert count (`Running out` + `Out of stock`).
- **Department Breakdown:** Visual valuation bars across all 9 branch departments (`Meat & Poultry`, `Seafood`, `Produce & Fresh`, `Dairy & Deli`, `Sauces & Condiments`, `Dry Goods & Grains`, `Beverages`, `Liquor & Bar`, `Packaging & Supplies`).
- **Priority Stock Alerts:** Lists items at or below Minimum Par Level (`Min. par`) so staff can prioritize replenishment. Clicking any alert or the top **Notification Bell** filters directly to affected items.

### 4.2 Inventory List (`/inventory/`)
Inspect and filter all raw ingredients across the branch:
- **Search & Filters:** Filter by **Keyword / Item Code**, **Department**, or **Stock Status** (`All`, `Needs attention`, `In stock`, `Running out`, `Out of stock`).
- **Stock Health Indicators:**
  - **In stock (Green):** `stock_on_hand > minimum_par`
  - **Running out (Amber):** `0 < stock_on_hand <= minimum_par`
  - **Out of stock (Red):** `stock_on_hand == 0`
- **Store Manager Actions:**
  - **+ Add Item:** Click **Add Item**, enter a unique `Item Code` (e.g., `LUC-MT-06`), name, department, unit (`kg`, `pcs`, `tin`, `sack`), opening stock, minimum par, and average unit price.
  - **Edit Item:** Click **Edit item** on any row to replenish stock quantities, adjust minimum par levels, or update moving average unit prices.
  - **Delete Item:** Click **Delete** to remove an unused ingredient. *(Items referenced by active recipes or historical deduction records are protected from deletion.)*

### 4.3 Dish Orders & Kitchen Deduction (`/dish-orders/`)
Calculate ingredient requirements for customer orders and deduct used raw ingredients in a single atomic operation:
1. **Select Dish Quantities:** Use the `+` / `-` buttons or enter order counts beside active menu dishes. The live calculator updates required raw ingredients, available `On hand` stock, estimated line costs, and stock sufficiency checks in real time.
2. **Verify Stock Sufficiency:** If any ingredient lacks sufficient stock (`Insufficient`), the system blocks deduction until stock is replenished.
3. **Commit Kitchen Deduction:** Click **Confirm & Deduct Stock**.
   - The system locks the affected ingredient rows (`select_for_update`), deducts exact recipe quantities, generates a unique transaction reference code (`TXN-YYYYMMDD-HHMMSS-XXXX`), and writes an immutable entry to the **Inventory Audit Trail**.
   - Duplicate form submissions are prevented via one-time idempotency tokens.

### 4.4 Menu & Disclosed Recipes (`/menu-recipes/`)
Browse all active Gerry's Grill dishes organized by menu category (`Appetizers & Pulutan`, `Grilled & Sizzling`, `Main Dishes`, `Noodles & Rice`, `Soups & Vegetables`, `Desserts & Drinks`), including selling price, exact raw ingredient breakdowns per serving, and computed recipe food cost.

### 4.5 Transactions & Transparency Audit (`/transactions/`)
Review every stock deduction and administrative inventory change:
- **Deduction Transactions Table:** Displays `Transaction ID`, `Date & Time`, `Performed By`, `Dishes Issued`, `Ingredients Deducted`, `Est. Cost (₱)`, and `Status` (`Completed` or `Reversed`).
- **Reversing a Deduction (Store Manager Only):**
  1. Locate a `Completed` transaction and click **Reverse**.
  2. Enter a clear **Reversal Reason** (minimum `5` characters) explaining why the deduction is being undone (e.g., *"Order voided by supervisor before kitchen prep"*).
  3. Confirm reversal. Exact deducted quantities are restored to `stock_on_hand`, the transaction status updates to `Reversed`, and the reversal is permanently logged. Each transaction can only be reversed once.
- **Filtering & Exporting Transparency Reports:**
  - Filter transactions by **Date Scope** (`All records`, `Specific Day`, `Month`, `Year`) and optional **Keyword**.
  - Click **Export Excel (`.xlsx`)** to download a styled 4-sheet workbook (`Transparency Summary`, `Deduction Transactions`, `Ingredient Cost Breakdown`, and `Inventory Audit Trail`), or **Export PDF** for a printable summary report (capped at `500` rows per export for performance).

---

## 5. System Administrator Guide (`/system-admin/`)

### 5.1 System Admin Overview (`/system-admin/`)
- Displays branch KPIs alongside account provisioning counts (`System Administrators`, `Store Managers`, `Staff`) and recent authentication/security events.

### 5.2 Account Management (`/system-admin/accounts/`)
- **Provision New Account:** Fill out the **Create Account** form with a unique `Account ID`, `Full Name`, `Role` (`System Administrator`, `Store Manager`, or `Staff`), `Job Position`, and a strong password compliant with Django password validators.
- **Edit, Reset Password, or Deactivate:** Click **Edit** on any account row to update identity details, change roles, toggle `Active` status, or set a new password. *(Built-in safeguards prevent a System Administrator from deactivating or downgrading their own active account.)*
- **Clear Login Lockout:** If a user is locked out due to failed password attempts, click **Unlock** on their account row to clear active lockout trackers and log the action.

### 5.3 Security Audit Logs (`/system-admin/security/`)
- Inspect immutable security events (`LOGIN_SUCCESS`, `LOGIN_FAILED`, `LOCKOUT_TRIGGERED`, `LOGOUT`, `ACCOUNT_PROVISIONED`, `ACCOUNT_UPDATED`, `SESSION_REVOKED`, `ACCESS_DENIED`) with timestamps, resolved client IP addresses, user agents, and action details.

---

## 6. Troubleshooting & Support

| Issue | Likely Cause | Resolution |
| :--- | :--- | :--- |
| **"Account locked" message on login** | Too many failed password attempts from your IP or for that Account ID. | Wait 15 minutes for automatic expiry, or ask a **System Administrator** to click **Unlock** in `/system-admin/accounts/`. |
| **Cannot commit Dish Order deduction** | One or more recipe ingredients has less `On hand` stock than required. | Check the red `Insufficient` badge in the calculator and ask the **Store Manager** to replenish the item in `/inventory/`. |
| **Store Manager cannot see Account Management** | Strict separation of duties between branch operations and user administration. | Sign in with a **System Administrator** account (`DEV-ADMIN-001`) to provision or reset accounts. |
| **Downloaded Excel file opens as plain `.csv`** | Local environment is missing the `openpyxl` package. | Run `pip install -r requirements.txt` in your active Python virtual environment. |