# Vehicle Sales: Quotation to Delivery Flow

**Document version:** 1.0  
**Module:** Vehicle Sales (AutoDS)  
**Scope:** End-to-end flow from Quotation to Delivery, including cost and revenue accounting; adding costs on Vehicle Unit (accessories, features, configurations); and how inventory cost is updated for the serial number.

---

## 1. Overview

Vehicle sales in AutoDS use standard **ERPNext** transactions (Quotation → Sales Order → Delivery Note → Sales Invoice), with custom **Vehicle Sales** fields and **Vehicle Unit** linking for tracking and reporting. Accounting for **cost** (inventory, COGS) and **revenue** (sales income) follows ERPNext’s stock and accounts logic; Vehicle Unit cost fields support **management reporting** and reconciliation. You can add costs on a **Vehicle Unit** via the **Configurations & Accessories** tab (accessories, optional fittings, configurations); the serial number’s **inventory cost** in the ledger is updated only from **Stock Ledger Entry** (e.g. Purchase Receipt, Stock Entry), not from adding those accessory rows.

---

## 2. Transaction Flow (Quotation to Delivery)

```
┌─────────────┐     ┌─────────────┐     ┌──────────────┐     ┌───────────────┐
│ Quotation   │ ──► │ Sales Order │ ──► │ Delivery Note│ ──► │ Sales Invoice │
│ (Vehicle   │     │ (Vehicle    │     │ (Serial No   │     │ (against DN   │
│  Sales)    │     │  Sales)     │     │  assigned)   │     │  or standalone)│
└─────────────┘     └─────────────┘     └──────────────┘     └───────────────┘
       │                    │                    │                    │
       │                    │                    │                    │
       ▼                    ▼                    ▼                    ▼
 Vehicle Quotation    Items flow as         Vehicle Unit         Vehicle Unit
 Accessories          standard items        linked (Code=        linked
 (accessory, item,    (no Vehicle Unit      Serial No);          (custom_vehicle_
  qty, rate,          link yet)              Status = Sold        unit)
  installation cost)
```

### 2.1 Quotation

- **Vehicle Sales:** Quotation has a **Vehicle Sales** checkbox (custom field `custom_vehicle_sales`). When checked, the quotation is treated as a vehicle sale.
- **Items:** Vehicle item(s) and any other products are on the **Items** table (standard ERPNext).
- **Vehicle Quotation Accessories:** Child table **Vehicle Quotation Accessories** can be used for:
  - **Accessory** (Link to Vehicle Accessory)
  - **Item** (defaults from Vehicle Accessory)
  - **Qty**, **Rate**, **Installation Cost**, **Amount**
- **Link to Vehicle Unit:** None at quotation stage. The specific **Vehicle Unit** (and thus Serial No/VIN) is chosen at **delivery** when the serial no is set on the Delivery Note.

### 2.2 Sales Order

- Created from Quotation (standard **Create Sales Order**).
- **Vehicle Sales:** Sales Order has the same **Vehicle Sales** checkbox; it is carried/ set so the order is identifiable as a vehicle sale.
- **Items:** Vehicle and accessories flow as normal **Sales Order** items (item, qty, rate, etc.). No mandatory link to a Vehicle Unit at this stage.
- **Stock reservation:** Optional (ERPNext **Reserve Stock**); vehicle unit allocation is still by serial no at delivery.

### 2.3 Delivery Note

- Created from Sales Order (or manually). For vehicle items, **Serial No** must be set on the item row(s) so that the delivered unit is identified.
- **On submit** (AutoDS hook `on_delivery_note_submit`):
  - For each **Serial No** on the delivery items, the app finds the **Vehicle Unit** whose **Code** equals that serial no.
  - For each such Vehicle Unit it sets:
    - **Delivery Note** = this Delivery Note
    - **Sales Invoice** = from `against_sales_invoice` (if the DN is against a Sales Invoice)
    - **Status** = **Sold**
  - If a Vehicle Unit is found, the app sets on the **Delivery Note** and (when applicable) on the **Sales Invoice**:
    - **Vehicle Sales** = 1
    - **Vehicle Unit** = first linked Vehicle Unit (for quick reference).

So the **link from transaction to Vehicle Unit** is established at **Delivery Note submit** via Serial No ↔ Vehicle Unit Code.

### 2.4 Sales Invoice

- **Creation:** Sales Invoice can be created **from Delivery Note** (against Delivery Note) or independently. When created against a Delivery Note that delivered vehicle serial nos, the Sales Invoice is linked to that Delivery Note and thus to the same Vehicle Unit(s).
- **On submit** (AutoDS hook `on_sales_invoice_submit`):
  - If the Sales Invoice does not already have a **Vehicle Unit** set but has item rows with **Serial No**, the app finds a **Vehicle Unit** with matching **Code** and sets **Vehicle Sales** and **Vehicle Unit** on the Sales Invoice.
- **Accounting:** Revenue and receivables are posted by ERPNext when the Sales Invoice is submitted (see Section 4).

---

## 3. Cost Accounting

### 3.1 Inventory valuation (source of cost)

- Vehicle items are **stock items** with **Has Serial No** enabled.
- **Valuation** is in ERPNext **Stock Ledger Entry** (SLE): each serial no + warehouse has a **valuation_rate**.
- **Vehicle Unit**:
  - **Code** = Serial Number (same value as in SLE).
  - **Current Cost** is updated on **Vehicle Unit save** from the latest SLE `valuation_rate` for that serial no + warehouse (see `VehicleUnit.update_current_cost()`). If no SLE exists, it falls back to **Purchase Price**.
- So **accounting inventory value** for the vehicle is the **Stock Ledger** value; **Current Cost** on Vehicle Unit mirrors it for reporting and reconciliation.

### 3.2 Cost of Goods Sold (COGS)

- When a **Delivery Note** is submitted with stock items (e.g. vehicle + accessories), ERPNext:
  - Reduces **inventory** (Stock Ledger) for the delivered serial nos/items.
  - Uses **valuation_rate** from Stock Ledger for the outgoing value.
- When a **Sales Invoice** is submitted with **Update Stock** (or when it is linked to a Delivery Note that already moved stock), ERPNext posts **Cost of Goods Sold**:
  - **Debit:** Cost of Goods Sold (expense account from Item default or transaction)
  - **Credit:** Stock / Inventory (asset) — value from Stock Ledger at time of delivery/sale
- **Valuation method** (FIFO, Moving Average, etc.) is per Item/Company; vehicle cost in GL is therefore driven by **Stock Ledger**, not by Vehicle Unit’s **Current Cost** or **Total Unit Cost**.

### 3.3 Adding costs on Vehicle Unit (accessories, features, configurations)

Vehicle Unit has a **Configurations & Accessories** tab with a child table **Vehicle Unit Accessory**. Use it to record accessories, optional fittings, and configurations fitted to that specific unit. This drives **Total Accessory Cost** and **Total Unit Cost** on the Vehicle Unit.

**Child table fields (Vehicle Unit Accessory):**

| Field | Description |
|-------|-------------|
| **Accessory** | Link to **Vehicle Accessory** (master: code, name, item, default price, installation cost). |
| **Item** | Fetched from Vehicle Accessory; links to the stock/sales Item. |
| **Type** | Accessory / Configuration / Optional Fitting. |
| **Qty** | Quantity (default 1). |
| **Unit Cost** | Cost per unit; defaults from Vehicle Accessory **Default Price** if left blank. |
| **Installation Cost** | One-time installation cost; defaults from Vehicle Accessory **Installation Cost** if left blank. |
| **Total Cost** | Read-only: **(Unit Cost × Qty) + Installation Cost** (calculated on validate). |

**Behaviour:**

- When you select an **Accessory**, **Unit Cost** and **Installation Cost** default from **Vehicle Accessory** (default_price, installation_cost); you can override them per row.
- **Total Cost** is set automatically on save (see `VehicleUnitAccessory.set_total_cost()`).
- **Vehicle Unit** then:
  - **Total Accessory / Config Cost** = sum of all child **Vehicle Unit Accessory** `total_cost`.
  - **Total Unit Cost** = **Current Cost** (from Stock Ledger, see below) + **Total Accessory / Config Cost**.

So adding rows in **Configurations & Accessories** increases the unit’s **total cost for reporting**; it does **not** by itself change the serial number’s value in the **Stock Ledger** (see next subsection).

### 3.4 How inventory cost is updated for that serial number

The **inventory cost** shown for a vehicle serial number in the system has two parts:

1. **Current Cost (inventory valuation from ERPNext)**  
   - Sourced only from **Stock Ledger Entry** (SLE).  
   - On every **Vehicle Unit save**, `VehicleUnit.update_current_cost()` runs:
     - It looks up the latest **Stock Ledger Entry** for that **Code** (serial no) + **Warehouse** and reads **valuation_rate**.
     - **Current Cost** on Vehicle Unit is set to that `valuation_rate`.
     - If there is no SLE for that serial no + warehouse, **Current Cost** falls back to **Purchase Price** (e.g. from Purchase Receipt or manual).
   - So the **serial number’s inventory value** in the GL is updated only by **stock transactions** that create or update SLEs: **Purchase Receipt**, **Stock Entry** (Material Receipt, Repack, etc.). Adding accessories or features on the Vehicle Unit form does **not** create or change any Stock Ledger Entry for that serial number.

2. **Accessory / configuration cost (management reporting only)**  
   - **Total Accessory Cost** comes only from the **Vehicle Unit Accessory** child table (see 3.3).  
   - It is **not** written to the Stock Ledger. So the **accounting** inventory value for the serial number does **not** include accessory cost unless you reflect it via a **Stock Entry** (or similar) that increases the value of that serial no in the ledger.

**Summary:**

| What you do | Effect on Vehicle Unit | Effect on Stock Ledger (serial no) |
|-------------|-------------------------|-------------------------------------|
| Add/edit **Vehicle Unit Accessory** rows | **Total Accessory Cost** and **Total Unit Cost** updated on save | No change |
| Save Vehicle Unit (no SLE change) | **Current Cost** refreshed from latest SLE for that serial + warehouse | No change |
| Submit **Purchase Receipt** / **Stock Entry** for that serial no | **Current Cost** will update on next Vehicle Unit save (from new SLE) | **valuation_rate** set/updated for that serial no + warehouse |

To have the **GL inventory value** for the serial number include accessory cost, you would need to use ERPNext stock transactions (e.g. Stock Entry that adds value to that serial); the app does not do this automatically when you add accessories on the Vehicle Unit.

### 3.5 Vehicle Unit cost fields (management reporting)

- **Total Accessory / Config Cost:** Sum of **Vehicle Unit Accessory** `total_cost` (accessories/configurations fitted to the unit).
- **Total Unit Cost:** **Current Cost** (from Stock Ledger) + **Total Accessory / Config Cost**.
- These are **not** the source of GL entries; they are for:
  - **Vehicle Inventory Cost** report
  - **Vehicle Sales Summary** (e.g. total unit cost vs revenue)
  - Internal cost and margin analysis

### 3.6 Where cost appears in the flow

| Stage                     | Cost accounting (GL)                    | Vehicle Unit / reporting                    |
|---------------------------|-----------------------------------------|---------------------------------------------|
| Purchase Receipt          | Inventory (asset) increased; valuation in SLE | Vehicle Unit: Purchase Receipt, purchase_price |
| Add accessories/features  | No GL change                            | Vehicle Unit: total_accessory_cost, total_unit_cost (from child table) |
| Vehicle Unit save         | No GL change                            | Current Cost refreshed from SLE for serial + warehouse |
| In stock                  | Inventory value in SLE                  | Vehicle Unit: current_cost, total_unit_cost |
| Delivery Note             | Inventory reduced; valuation from SLE | Vehicle Unit: delivery_note, status = Sold  |
| Sales Invoice             | COGS (expense) posted from SLE valuation| Vehicle Unit: sales_invoice                 |

---

## 4. Revenue Accounting

### 4.1 Sales Invoice GL entries (ERPNext standard)

When a **Sales Invoice** is submitted, ERPNext posts entries such as (conceptually):

- **Debit:** Debtors (Accounts Receivable) — **grand_total** (or equivalent per company setup)
- **Credit:** Sales / Revenue (income account from Item or default) — **net_total** (or per-item income)
- **Credit / Debit:** Tax accounts (from **Taxes and Charges** template)

Item rows use:
- **Income account** (from Item, Price List, or Sales Invoice default)
- **Cost center** (from Item or default)

So **revenue** is recognized when the Sales Invoice is submitted; the **amount** is the invoiced value (and tax as configured).

### 4.2 Vehicle-specific behaviour

- Vehicle and accessories are normal **Sales Invoice items**; they use the same revenue and tax logic as any other item.
- **Vehicle Sales** and **Vehicle Unit** on the Sales Invoice are for linking and reporting (e.g. **Vehicle Sales Summary**), not for separate revenue accounts unless you configure different **Income accounts** per item (e.g. “Vehicle Sales” vs “Accessories Sales”).

### 4.3 Where revenue appears in the flow

| Stage          | Revenue accounting (GL)                          |
|----------------|---------------------------------------------------|
| Quotation      | None (no GL impact)                              |
| Sales Order    | None (no GL impact)                              |
| Delivery Note  | None (inventory movement only; COGS when SI posts)|
| Sales Invoice  | Revenue (income) + Debtors + Tax                 |

---

## 5. Summary: Flow and accounting at a glance

| Step            | Document        | Cost accounting (GL)              | Revenue accounting (GL) | Vehicle Unit / app logic                    |
|-----------------|-----------------|------------------------------------|--------------------------|---------------------------------------------|
| 1. Quote        | Quotation       | —                                  | —                        | Vehicle Sales flag; Quotation Accessories   |
| 2. Order        | Sales Order     | —                                  | —                        | Vehicle Sales flag; items only              |
| 3. Deliver      | Delivery Note   | Inventory ↓ (SLE); COGS when SI    | —                        | Link Vehicle Unit (Code = Serial No); Sold  |
| 4. Invoice      | Sales Invoice   | COGS (expense) from SLE            | Revenue + Debtors + Tax  | Link Vehicle Unit if not already set        |

- **Cost accounting:** Inventory and COGS are driven by **Stock Ledger Entry** valuation. Vehicle Unit **Current Cost** and **Total Unit Cost** align with that for reporting and reconciliation (e.g. **Vehicle Inventory Cost** report).
- **Revenue accounting:** Recognized on **Sales Invoice submit** via standard ERPNext posting to Debtors, Sales/Income, and Tax accounts.

---

## 6. Related documents and reports

- **Design:** `design-vehicle-sales-process.md` — process, configuration, and cost monitoring.
- **Reports:**
  - **Vehicle Inventory Cost** — units with Inventory Cost (SLE), Accessory/Config Cost, Total Unit Cost; links to Purchase Receipt, Delivery Note, Sales Invoice.
  - **Vehicle Sales Summary** — sold units with delivery date, Delivery Note, Sales Invoice, customer, total unit cost (for margin analysis).

---

*This document describes the flow and accounting as implemented in AutoDS with ERPNext. Actual account names and valuation methods depend on your Company and Item setup.*
