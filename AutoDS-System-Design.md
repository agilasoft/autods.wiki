## Overview

AutoDS is an ERPNext-based application for managing automotive dealership operations. The system is organized into five main modules:

1. **General Repair** - Basic repairs and maintenance services (PMS, routine servicing)
2. **Body Repair** - Body repairs, paint work, and related services
3. **Vehicle Sales** - Vehicle sales, configuration, editions, models, accessories, and serial number-based costing
4. **Spareparts** - Inventory management with parts supersession functionality
5. **Sales and Pricing** - Pricing management, sales quotations, insurance management, and pricing strategies

---

## Module 1: General Repair

### Purpose
Handles basic vehicle repairs and maintenance services including Preventive Maintenance Service (PMS), routine servicing, and general mechanical repairs.

### Key Features
- Service order management
- Diagnostic and inspection workflows
- Technician assignment and management
- Service categories and pricing
- Integration with spareparts for parts consumption
- Customer billing (Customer/Insurance/Warranty)

### Core DocTypes

#### 1. General Repair Order
**Purpose**: Main document for managing general repair jobs

**Key Fields**:
- Customer (Link: Customer)
- Vehicle (Link: Vehicle Item or Vehicle)
- Service Advisor
- Service Category (Link: Service Category)
- Repair Concern (Link: Repair Concern)
- Status (Draft, In Progress, Completed, Cancelled)
- Service Date
- Expected Completion Date
- Technician Group (Link: Technician Group)
- Total Service Items Amount
- Total Parts Amount
- Total Sundry Items Amount
- Grand Total

**Child Tables**:
- Diagnostics (Table: GR Order Diagnostics)
- Pre-Repair Inspection (Table: GR Order Pre-Repair Inspection)
- Service Items (Table: GR Order Service Items) - Labor/Service charges
- Parts (Table: GR Order Parts) - Parts consumption (including all parts)
- Sundry Items (Table: GR Order Sundry Items) - Other charges

**Workflow**:
1. Create order → Draft
2. Add diagnostics/inspections → In Progress
3. Add services and parts → In Progress
4. Complete work → Completed
5. Generate invoices (Customer/Insurance/Warranty)

#### 2. Service Category
**Purpose**: Categorize services (e.g., PMS, Oil Change, Brake Service)

**Key Fields**:
- Code
- Description
- Service Type
- Default Labor Rate
- Default Duration (hours)

#### 3. Repair Concern
**Purpose**: Standard repair concerns/complaints

**Key Fields**:
- Code
- Description
- Diagnostic (Link: Repair Diagnostic)
- Is General Repair (Check)

#### 4. Technician Group
**Purpose**: Group technicians for assignment

**Key Fields**:
- Group Name
- Technicians (Table: Technician Assignment)
- Default Labor Rate

#### 5. GR Order Diagnostics
**Purpose**: Diagnostic items performed

**Key Fields**:
- Diagnostic Item (Link: Diagnostic Item)
- Technician
- Status
- Findings (Text)
- Recommendations (Text)

#### 6. GR Order Pre-Repair Inspection
**Purpose**: Pre-repair inspection checklist

**Key Fields**:
- Inspection Item (Link: Inspection Item)
- Condition (Select: Good, Fair, Poor, N/A)
- Notes (Text)
- Images (Attach)

#### 7. GR Order Service Items
**Purpose**: Labor/service charges

**Key Fields**:
- Service Item (Link: Item)
- Service Category (Link: Service Category)
- Technician
- Hours
- Rate
- Amount
- Bill Type (Select: Customer/Insurance/Warranty)
- Bill To (Link: Customer)
- Description (Text)

#### 8. GR Order Parts
**Purpose**: Parts consumed in repair (includes all parts - mechanical parts, body parts, paint materials, etc.)

**Key Fields**:
- Item (Link: Item)
- Item Name
- Item Type (Select: Mechanical Part, Body Part, Paint Material, Other)
- Qty
- UOM
- Rate
- Amount
- Bill Type (Select: Customer/Insurance/Warranty)
- Bill To (Link: Customer)
- Warehouse
- Serial No / Batch No (if applicable)
- Color Code (for paint materials)
- Paint Type (Select: Base, Clear, Primer, etc. - for paint materials only)
- Description (Text)

#### 9. GR Order Sundry Items
**Purpose**: Other charges (miscellaneous items, fees, etc.)

**Key Fields**:
- Item (Link: Item)
- Item Name
- Description (Text)
- Qty
- UOM
- Rate
- Amount
- Bill Type (Select: Customer/Insurance/Warranty)
- Bill To (Link: Customer)

#### 10. General Repair Settings
**Purpose**: Module-level settings

**Key Fields**:
- Default Service Warehouse
- Default Parts Warehouse
- Default Service Cost Center
- Default Parts Cost Center
- Default Service Income Account
- Default Service Expense Account
- Default Parts Income Account
- Default Parts Expense Account
- Naming Series for General Repair Order
- Auto-create Delivery Note
- Auto-create Sales Invoice

#### 11. Diagnostic Item
**Purpose**: Standard diagnostic procedures

**Key Fields**:
- Code
- Description
- Default Duration
- Default Rate

#### 12. Inspection Item
**Purpose**: Standard inspection checklist items

**Key Fields**:
- Code
- Description
- Category (Select: Exterior, Interior, Engine, Electrical, etc.)

### Integration Points
- **Stock Entry**: For parts consumption (Material Issue)
- **Sales Invoice**: For customer billing
- **Delivery Note**: For parts delivery (if applicable)
- **Purchase Invoice**: For warranty claims (if applicable)

---

## Module 2: Body Repair

### Purpose
Manages body repair operations including paint work, panel replacement, dent repair, and related body shop services.

### Key Features
- Body repair order management
- Paint job tracking
- Panel replacement management
- Body shop workflow
- Integration with spareparts for body parts
- Insurance claim handling
- Before/after photo documentation

### Core DocTypes

#### 1. Body Repair Order
**Purpose**: Main document for managing body repair jobs

**Key Fields**:
- Customer (Link: Customer)
- Vehicle (Link: Vehicle Item or Vehicle)
- Service Advisor
- Repair Type (Link: Body Repair Type)
- Repair Concern (Link: Repair Concern - filtered for body repair)
- Status (Draft, In Progress, Paint, Completed, Cancelled)
- Service Date
- Expected Completion Date
- Body Shop Manager
- Paint Shop Manager
- Insurance Claim No
- Insurance Company (Link: Customer - Insurance)
- Total Service Items Amount
- Total Parts Amount
- Total Sundry Items Amount
- Grand Total

**Child Tables**:
- Diagnostics (Table: BR Order Diagnostics)
- Pre-Repair Inspection (Table: BR Order Pre-Repair Inspection)
- Service Items (Table: BR Order Service Items) - Labor/Service charges (body work, paint work, etc.)
- Parts (Table: BR Order Parts) - Parts consumption (body parts, paint materials, etc.)
- Sundry Items (Table: BR Order Sundry Items) - Other charges
- Photos (Table: BR Order Photos) - Before/After photos

#### 2. Body Repair Type
**Purpose**: Types of body repairs

**Key Fields**:
- Code
- Description
- Default Labor Rate
- Default Duration

#### 3. BR Order Service Items
**Purpose**: Labor/service charges (body work, paint work, etc.)

**Key Fields**:
- Service Item (Link: Item)
- Service Category (Link: Service Category)
- Service Type (Select: Body Work, Paint Work, Other)
- Body Work Type (Link: Body Work Type - if Service Type is Body Work)
- Paint Work Type (Link: Paint Work Type - if Service Type is Paint Work)
- Technician/Painter
- Hours
- Rate
- Amount
- Bill Type (Select: Customer/Insurance/Warranty)
- Bill To (Link: Customer)
- Description (Text)

#### 4. BR Order Parts
**Purpose**: Parts consumed in body repair (includes body parts, paint materials, etc.)

**Key Fields**:
- Item (Link: Item)
- Item Name
- Item Type (Select: Body Part, Paint Material, Mechanical Part, Other)
- Qty
- UOM
- Rate
- Amount
- Bill Type (Select: Customer/Insurance/Warranty)
- Bill To (Link: Customer)
- Warehouse
- Serial No / Batch No (if applicable)
- Color Code (for paint materials)
- Paint Type (Select: Base, Clear, Primer, etc. - for paint materials only)
- Description (Text)

#### 5. BR Order Sundry Items
**Purpose**: Other charges (miscellaneous items, fees, etc.)

**Key Fields**:
- Item (Link: Item)
- Item Name
- Description (Text)
- Qty
- UOM
- Rate
- Amount
- Bill Type (Select: Customer/Insurance/Warranty)
- Bill To (Link: Customer)

#### 6. BR Order Photos
**Purpose**: Before/after photos

**Key Fields**:
- Photo Type (Select: Before, After, During)
- Description
- Image (Attach)
- Taken Date
- Taken By

#### 7. Body Work Type
**Purpose**: Types of body work (e.g., Panel Replacement, Dent Repair)

**Key Fields**:
- Code
- Description
- Default Labor Rate
- Default Duration

#### 8. Paint Work Type
**Purpose**: Types of paint work (e.g., Full Paint, Spot Paint, Clear Coat)

**Key Fields**:
- Code
- Description
- Default Labor Rate
- Default Duration

#### 9. Body Repair Settings
**Purpose**: Module-level settings

**Key Fields**:
- Default Service Warehouse
- Default Parts Warehouse
- Default Service Cost Center
- Default Parts Cost Center
- Default Service Income Account
- Default Service Expense Account
- Default Parts Income Account
- Default Parts Expense Account
- Naming Series for Body Repair Order
- Auto-create Delivery Note
- Auto-create Sales Invoice

### Integration Points
- **Stock Entry**: For parts consumption (Material Issue) - includes body parts and paint materials
- **Sales Invoice**: For customer billing
- **Delivery Note**: For parts delivery (if applicable)
- **Purchase Invoice**: For insurance claims (if applicable)

---

## Module 3: Vehicle Sales

### Purpose
Manages vehicle sales operations including vehicle configuration, editions, models, accessories, and serial number-based costing.

### Key Features
- Vehicle master data (Make, Model, Variant, Edition)
- Vehicle configuration and pricing
- Accessory management
- Sales quotation and order management
- Serial number-based costing (using ERPNext stock costing)
- Vehicle delivery management
- Trade-in vehicle handling

### Core DocTypes

#### 1. Vehicle Make
**Purpose**: Vehicle manufacturer (e.g., Toyota, Honda, Ford)

**Key Fields**:
- Make Code
- Make Name
- Description
- Country of Origin
- Logo (Attach)

#### 2. Vehicle Model
**Purpose**: Vehicle model (e.g., Camry, Accord, F-150)

**Key Fields**:
- Model Code
- Model Name
- Make (Link: Vehicle Make)
- Description
- Year Introduced
- Year Discontinued
- Image (Attach)

#### 3. Vehicle Variant
**Purpose**: Vehicle variant/trim level

**Key Fields**:
- Variant Code
- Variant Name
- Model (Link: Vehicle Model)
- Description
- Engine Capacity
- Transmission Type (Link: Transmission Type)
- Drive Type (Link: Drive Type)
- Fuel Type (Link: Fuel Type)
- Body Type (Link: Body Type)
- Base Price
- Image (Attach)

#### 4. Vehicle Edition
**Purpose**: Special editions or configurations

**Key Fields**:
- Edition Code
- Edition Name
- Variant (Link: Vehicle Variant)
- Description
- Edition Year
- Price Premium (over base variant)
- Features (Table: Edition Features)
- Image (Attach)

#### 5. Vehicle Item
**Purpose**: Specific vehicle unit with serial number

**Key Fields**:
- Code (Serial Number / VIN)
- Description
- Item (Link: Item - Stock Item with Serial No)
- Make (Link: Vehicle Make)
- Model (Link: Vehicle Model)
- Variant (Link: Vehicle Variant)
- Edition (Link: Vehicle Edition)
- Year Model
- Color
- Engine Number
- Chassis Number
- Transmission Type (Link: Transmission Type)
- Drive Type (Link: Drive Type)
- Fuel Type (Link: Fuel Type)
- Body Type (Link: Body Type)
- Purchase Date
- Purchase Price
- Current Cost (from Stock Ledger - Serial No based)
- Warehouse
- Status (Select: Available, Reserved, Sold, In Service)
- Specifications (Text Editor)

**Note**: Costing is tracked per serial number using ERPNext's stock costing mechanism. The `current_cost` field should be calculated from Stock Ledger Entry for the specific serial number.

#### 6. Vehicle Accessory
**Purpose**: Accessories that can be added to vehicles

**Key Fields**:
- Accessory Code
- Accessory Name
- Item (Link: Item)
- Category (Select: Interior, Exterior, Performance, Safety, etc.)
- Compatible Models (Table: Compatible Vehicle Models)
- Default Price
- Installation Cost
- Image (Attach)

#### 7. Vehicle Quotation
**Purpose**: Sales quotation for vehicles

**Key Fields**:
- Customer (Link: Customer)
- Quotation Date
- Valid Until
- Vehicle Item (Link: Vehicle Item)
- Base Price
- Edition Premium
- Accessories (Table: Vehicle Quotation Accessories)
- Trade-in Vehicle (Link: Vehicle Item - optional)
- Trade-in Value
- Discount Amount
- Total Amount
- Status (Draft, Submitted, Accepted, Rejected, Expired)

**Child Tables**:
- Accessories (Table: Vehicle Quotation Accessories)
- Payment Terms (Table: Payment Schedule)

#### 8. Vehicle Quotation Accessories
**Purpose**: Accessories in quotation

**Key Fields**:
- Accessory (Link: Vehicle Accessory)
- Item (Link: Item)
- Qty
- Rate
- Installation Cost
- Amount

#### 9. Vehicle Sales Order
**Purpose**: Sales order for vehicles (extends ERPNext Sales Order)

**Key Fields**:
- Customer (Link: Customer)
- Vehicle Item (Link: Vehicle Item)
- Serial No (from Vehicle Item)
- Base Price
- Edition Premium
- Accessories (Table: Vehicle Sales Order Accessories)
- Trade-in Vehicle (Link: Vehicle Item - optional)
- Trade-in Value
- Discount Amount
- Total Amount
- Delivery Date
- Delivery Warehouse
- Status

**Note**: This should integrate with ERPNext Sales Order. The serial number from Vehicle Item should be used for costing.

**Child Tables**:
- Accessories (Table: Vehicle Sales Order Accessories)
- Payment Terms (Table: Payment Schedule)

#### 10. Vehicle Sales Order Accessories
**Purpose**: Accessories in sales order

**Key Fields**:
- Accessory (Link: Vehicle Accessory)
- Item (Link: Item)
- Qty
- Rate
- Installation Cost
- Amount
- Warehouse
- Serial No / Batch No (if applicable)

#### 11. Vehicle Delivery
**Purpose**: Vehicle delivery document

**Key Fields**:
- Sales Order (Link: Vehicle Sales Order)
- Customer (Link: Customer)
- Vehicle Item (Link: Vehicle Item)
- Serial No
- Delivery Date
- Delivery Address
- Delivery Person
- Odometer Reading
- Delivery Checklist (Table: Vehicle Delivery Checklist)
- Customer Signature (Attach)
- Status (Draft, Delivered, Cancelled)

#### 12. Vehicle Delivery Checklist
**Purpose**: Pre-delivery inspection checklist

**Key Fields**:
- Checklist Item (Link: Delivery Checklist Item)
- Status (Select: OK, Not OK, N/A)
- Notes (Text)

#### 13. Delivery Checklist Item
**Purpose**: Standard delivery checklist items

**Key Fields**:
- Code
- Description
- Category (Select: Documentation, Vehicle Condition, Accessories, etc.)

#### 14. Vehicle Sales Settings
**Purpose**: Module-level settings

**Key Fields**:
- Default Vehicle Warehouse
- Default Vehicle Cost Center
- Default Vehicle Income Account
- Default Accessory Warehouse
- Default Accessory Cost Center
- Default Accessory Income Account
- Naming Series for Vehicle Quotation
- Naming Series for Vehicle Sales Order
- Naming Series for Vehicle Delivery
- Auto-create Delivery Note
- Auto-create Sales Invoice

### Costing Mechanism

**Serial Number-Based Costing**:
- Each Vehicle Item has a unique serial number (VIN/Chassis Number)
- Costing is tracked using ERPNext's Stock Ledger Entry per serial number
- When a vehicle is purchased (via Purchase Receipt), the cost is recorded against the serial number
- The `current_cost` in Vehicle Item should be calculated from:
  ```python
  # Get latest valuation rate for serial number from Stock Ledger Entry
  current_cost = get_valuation_rate_for_serial_no(serial_no, warehouse)
  ```
- When vehicle is sold, the cost from Stock Ledger Entry is used for COGS calculation
- Integration with ERPNext's serial number costing ensures accurate inventory valuation

### Integration Points
- **Sales Order**: Base document for vehicle sales
- **Sales Invoice**: For billing
- **Delivery Note**: For vehicle delivery
- **Stock Entry**: For vehicle receipt and transfer
- **Purchase Receipt**: For vehicle purchase
- **Stock Ledger Entry**: For serial number-based costing

---

## Module 4: Spareparts

### Purpose
Manages spare parts inventory with enhanced functionality including parts supersession (replacement/alternative parts management).

### Key Features
- Standard ERPNext inventory management
- Parts supersession management
- Alternative parts tracking
- Parts compatibility
- Supplier part number mapping
- Parts pricing and costing

### Core DocTypes

#### 1. Parts Supersession
**Purpose**: Manages parts supersession (when one part replaces another)

**Key Fields**:
- Original Part (Link: Item) - The part being superseded
- Superseded Part (Link: Item) - The replacement part
- Supersession Type (Select: Direct Replacement, Upgrade, Downgrade, Alternative)
- Effective Date - When supersession becomes effective
- End Date - When supersession ends (if applicable)
- Supersession Reason (Text)
- Compatibility Notes (Text)
- Is Two-Way (Check) - If both parts can replace each other
- Status (Select: Active, Inactive)

**Business Rules**:
- When a superseded part is ordered, system should suggest the superseding part
- Historical records should be maintained
- Two-way supersession allows either part to replace the other

#### 2. Parts Compatibility
**Purpose**: Defines which parts are compatible with which vehicles

**Key Fields**:
- Part (Link: Item)
- Vehicle Make (Link: Vehicle Make)
- Vehicle Model (Link: Vehicle Model)
- Vehicle Variant (Link: Vehicle Variant - optional)
- Year From
- Year To
- Notes (Text)

#### 3. Parts Supersession History
**Purpose**: Historical record of parts supersession

**Key Fields**:
- Original Part (Link: Item)
- Superseded Part (Link: Item)
- Supersession Date
- Supersession Type
- Reason
- Changed By
- Status

#### 4. Supplier Part Number
**Purpose**: Maps supplier part numbers to items (extends ERPNext Item Supplier)

**Key Fields**:
- Item (Link: Item)
- Supplier (Link: Supplier)
- Supplier Part Number
- Supplier Part Description
- Is Primary (Check) - Primary supplier for this part
- Lead Time (days)
- Minimum Order Quantity
- Last Purchase Rate

**Note**: This extends ERPNext's Item Supplier table with additional fields.

#### 5. Parts Pricing
**Purpose**: Manages pricing for spare parts (extends ERPNext Item Price)

**Key Fields**:
- Item (Link: Item)
- Price List (Link: Price List)
- Rate
- Valid From
- Valid To
- Customer (Link: Customer - optional, for customer-specific pricing)
- Vehicle Make (Link: Vehicle Make - optional, for make-specific pricing)
- Vehicle Model (Link: Vehicle Model - optional, for model-specific pricing)

#### 6. Parts Category
**Purpose**: Categorizes spare parts

**Key Fields**:
- Category Code
- Category Name
- Parent Category (Link: Parts Category)
- Description
- Default Warehouse
- Default Cost Center

#### 7. Spareparts Settings
**Purpose**: Module-level settings

**Key Fields**:
- Default Spareparts Warehouse
- Default Spareparts Cost Center
- Default Spareparts Income Account
- Default Spareparts Expense Account
- Enable Parts Supersession
- Auto-suggest Superseded Parts
- Require Supersession Approval (Check)
- Naming Series for Parts Supersession

### Integration with ERPNext Inventory

**Standard Features Used**:
- Item Master (with custom fields for vehicle compatibility)
- Stock Entry (for inventory movements)
- Purchase Receipt (for parts purchase)
- Delivery Note (for parts delivery)
- Sales Invoice (for parts sales)
- Stock Ledger Entry (for inventory valuation)
- Bin (for warehouse stock levels)
- Serial No / Batch No (for tracked items)

**Enhanced Features**:
- Parts Supersession workflow
- Vehicle compatibility checking
- Alternative parts suggestion
- Supplier part number mapping

### Business Logic

#### Parts Supersession Workflow:
1. When a part is marked as superseded:
   - System creates a Parts Supersession record
   - Historical sales/usage data is preserved
   - New orders for original part suggest superseded part

2. When ordering a superseded part:
   - System shows warning/notification
   - Suggests the superseding part
   - Allows override if needed

3. Two-way supersession:
   - Either part can replace the other
   - System maintains bidirectional relationship

#### Vehicle Compatibility:
- When selecting parts for a repair order:
  - System filters parts based on vehicle make/model
  - Shows only compatible parts
  - Warns if incompatible part is selected

### Integration Points
- **Item**: Base item master (with custom fields)
- **Item Alternative**: ERPNext's alternative items (can be used alongside supersession)
- **Stock Entry**: For inventory movements
- **Purchase Receipt**: For parts purchase
- **Sales Invoice**: For parts sales
- **Delivery Note**: For parts delivery
- **General Repair Order**: For parts consumption in repairs
- **Body Repair Order**: For parts consumption in body repairs

---

## Module 5: Sales and Pricing

### Purpose
Manages pricing strategies, sales quotations, insurance operations, and pricing rules across all dealership operations (vehicles, parts, services).

### Key Features
- Comprehensive pricing management
- Sales quotation management (vehicles, parts, services)
- Insurance company and policy management
- Insurance claim processing
- Pricing rules and strategies
- Customer-specific pricing
- Promotional pricing and discounts
- Price list management
- Multi-currency pricing support

### Core DocTypes

#### 1. Sales Quotation
**Purpose**: Unified sales quotation for vehicles, parts, and services

**Key Fields**:
- Customer (Link: Customer)
- Quotation Date
- Valid Until
- Quotation Type (Select: Vehicle, Parts, Service, Combined)
- Currency
- Price List (Link: Price List)
- Status (Draft, Submitted, Accepted, Rejected, Expired, Lost)
- Sales Person
- Territory
- Items (Table: Sales Quotation Item)
- Pricing Rules Applied (Table: Applied Pricing Rules)
- Discounts (Table: Quotation Discounts)
- Payment Terms (Table: Payment Schedule)
- Insurance Details (Table: Quotation Insurance)
- Subtotal
- Total Discount
- Total Tax
- Grand Total
- Terms and Conditions (Text Editor)

**Child Tables**:
- Items (Table: Sales Quotation Item)
- Applied Pricing Rules (Table: Applied Pricing Rules)
- Discounts (Table: Quotation Discounts)
- Payment Terms (Table: Payment Schedule)
- Insurance Details (Table: Quotation Insurance)

**Note**: This extends ERPNext's Quotation with automotive-specific features.

#### 2. Sales Quotation Item
**Purpose**: Items in sales quotation (vehicles, parts, or services)

**Key Fields**:
- Item Type (Select: Vehicle, Part, Service, Accessory)
- Item (Link: Item)
- Item Name
- Description
- Vehicle Item (Link: Vehicle Item - if Item Type is Vehicle)
- Qty
- UOM
- Rate
- Discount Percentage
- Discount Amount
- Amount
- Price List Rate
- Margin Type (Select: Percentage, Amount)
- Margin Rate or Amount
- Net Rate
- Net Amount
- Warehouse (for stock items)
- Delivery Date
- Serial No / Batch No (if applicable)

#### 3. Pricing Strategy
**Purpose**: Defines pricing strategies for different scenarios

**Key Fields**:
- Strategy Code
- Strategy Name
- Description
- Strategy Type (Select: Standard, Promotional, Volume, Customer-Specific, Seasonal)
- Valid From
- Valid To
- Priority (higher priority strategies are applied first)
- Applicable To (Select: Vehicles, Parts, Services, All)
- Conditions (Table: Pricing Conditions)
- Pricing Rules (Table: Pricing Rules)
- Status (Select: Active, Inactive)

#### 4. Pricing Rule
**Purpose**: Defines specific pricing rules within a strategy

**Key Fields**:
- Rule Code
- Rule Name
- Pricing Strategy (Link: Pricing Strategy)
- Rule Type (Select: Discount, Markup, Fixed Price, Percentage)
- Applicable To (Select: Item, Item Group, Brand, Vehicle Make, Vehicle Model, Customer, Customer Group, Territory)
- Applicable Item (Link: Item - if Applicable To is Item)
- Applicable Item Group (Link: Item Group)
- Applicable Brand (Link: Brand)
- Applicable Vehicle Make (Link: Vehicle Make)
- Applicable Vehicle Model (Link: Vehicle Model)
- Applicable Customer (Link: Customer)
- Applicable Customer Group (Link: Customer Group)
- Applicable Territory (Link: Territory)
- Min Qty (for volume discounts)
- Max Qty (for volume discounts)
- Discount Type (Select: Percentage, Amount)
- Discount Percentage
- Discount Amount
- Rate (for fixed price)
- Priority
- Status (Select: Active, Inactive)

#### 5. Insurance Company
**Purpose**: Insurance companies that provide coverage

**Key Fields**:
- Company Code
- Company Name
- Customer (Link: Customer - if insurance company is also a customer)
- Contact Person
- Email
- Phone
- Address
- Tax ID
- License Number
- Insurance Types (Table: Insurance Types Offered)
- Claims Processing Email
- Claims Processing Phone
- Payment Terms
- Status (Select: Active, Inactive)

#### 6. Insurance Types Offered
**Purpose**: Types of insurance offered by insurance company

**Key Fields**:
- Insurance Type (Select: Comprehensive, Third Party, Collision, Theft, Fire, etc.)
- Coverage Description
- Default Coverage Amount
- Default Premium Rate

#### 7. Insurance Policy
**Purpose**: Insurance policies for vehicles

**Key Fields**:
- Policy Number
- Insurance Company (Link: Insurance Company)
- Customer (Link: Customer)
- Vehicle (Link: Vehicle Item)
- Policy Type (Select: Comprehensive, Third Party, Collision, Theft, Fire, etc.)
- Policy Start Date
- Policy End Date
- Coverage Amount
- Premium Amount
- Premium Payment Frequency (Select: Monthly, Quarterly, Annually)
- Premium Due Dates (Table: Premium Schedule)
- Deductible Amount
- Status (Select: Active, Expired, Cancelled, Claimed)
- Renewal Date
- Auto Renewal (Check)
- Notes (Text)

#### 8. Premium Schedule
**Purpose**: Premium payment schedule

**Key Fields**:
- Due Date
- Premium Amount
- Paid Amount
- Payment Date
- Payment Reference
- Status (Select: Due, Paid, Overdue)

#### 9. Insurance Claim
**Purpose**: Insurance claims for repairs

**Key Fields**:
- Claim Number
- Insurance Company (Link: Insurance Company)
- Policy (Link: Insurance Policy)
- Customer (Link: Customer)
- Vehicle (Link: Vehicle Item)
- Claim Date
- Incident Date
- Incident Description (Text)
- Claim Type (Select: Repair, Theft, Fire, Accident, etc.)
- Claim Amount
- Approved Amount
- Deductible Amount
- Net Claim Amount
- Status (Select: Draft, Submitted, Under Review, Approved, Rejected, Paid)
- Related Repair Order (Link: General Repair Order or Body Repair Order)
- Documents (Table: Claim Documents)
- Approval Date
- Payment Date
- Payment Reference
- Rejection Reason (Text)

#### 10. Claim Documents
**Purpose**: Documents related to insurance claim

**Key Fields**:
- Document Type (Select: Police Report, Estimate, Photos, Invoice, etc.)
- Document Name
- Document (Attach)
- Upload Date
- Uploaded By

#### 11. Price List
**Purpose**: Price lists for different markets/customers (extends ERPNext Price List)

**Key Fields**:
- Price List Name
- Currency
- Buying (Check) - if this is a buying price list
- Selling (Check) - if this is a selling price list
- Valid From
- Valid To
- Price List Items (Table: Price List Item)
- Applicable To (Select: All, Customer, Customer Group, Territory, Vehicle Make, Vehicle Model)
- Applicable Customer (Link: Customer)
- Applicable Customer Group (Link: Customer Group)
- Applicable Territory (Link: Territory)
- Applicable Vehicle Make (Link: Vehicle Make)
- Applicable Vehicle Model (Link: Vehicle Model)
- Status (Select: Active, Inactive)

**Note**: This extends ERPNext's Price List with automotive-specific fields.

#### 12. Price List Item
**Purpose**: Items in price list (extends ERPNext Item Price)

**Key Fields**:
- Item (Link: Item)
- Item Name
- Item Group (Link: Item Group)
- Brand (Link: Brand)
- Vehicle Make (Link: Vehicle Make - if item is vehicle-specific)
- Vehicle Model (Link: Vehicle Model - if item is vehicle-specific)
- UOM
- Rate
- Valid From
- Valid To
- Min Qty (for volume pricing)
- Max Qty (for volume pricing)
- Customer (Link: Customer - for customer-specific pricing)
- Priority

#### 13. Promotional Pricing
**Purpose**: Promotional pricing and discounts

**Key Fields**:
- Promotion Code
- Promotion Name
- Description
- Promotion Type (Select: Discount, Buy X Get Y, Bundle, Cashback)
- Valid From
- Valid To
- Applicable Items (Table: Promotional Items)
- Discount Type (Select: Percentage, Amount)
- Discount Percentage
- Discount Amount
- Min Purchase Amount
- Max Discount Amount
- Usage Limit (per customer)
- Total Usage Limit
- Current Usage Count
- Status (Select: Active, Inactive, Expired)
- Terms and Conditions (Text Editor)

#### 14. Promotional Items
**Purpose**: Items included in promotion

**Key Fields**:
- Item (Link: Item)
- Item Group (Link: Item Group)
- Brand (Link: Brand)
- Vehicle Make (Link: Vehicle Make)
- Vehicle Model (Link: Vehicle Model)
- Discount Type (Select: Percentage, Amount)
- Discount Percentage
- Discount Amount

#### 15. Customer Pricing Agreement
**Purpose**: Special pricing agreements with customers

**Key Fields**:
- Agreement Number
- Customer (Link: Customer)
- Agreement Date
- Valid From
- Valid To
- Agreement Type (Select: Fixed Price, Discount, Volume Based, Tiered)
- Items (Table: Customer Pricing Items)
- Terms and Conditions (Text Editor)
- Status (Select: Active, Expired, Cancelled)
- Auto Renewal (Check)

#### 16. Customer Pricing Items
**Purpose**: Items covered in customer pricing agreement

**Key Fields**:
- Item (Link: Item)
- Item Group (Link: Item Group)
- Brand (Link: Brand)
- Vehicle Make (Link: Vehicle Make)
- Vehicle Model (Link: Vehicle Model)
- Pricing Type (Select: Fixed Price, Discount Percentage, Discount Amount)
- Fixed Rate
- Discount Percentage
- Discount Amount
- Min Qty
- Max Qty

#### 17. Quotation Insurance
**Purpose**: Insurance details in quotation

**Key Fields**:
- Insurance Type (Select: Comprehensive, Third Party, etc.)
- Insurance Company (Link: Insurance Company)
- Coverage Amount
- Premium Amount
- Policy Term (years)
- Is Included (Check) - if insurance is included in quotation
- Notes (Text)

#### 18. Applied Pricing Rules
**Purpose**: Pricing rules applied to quotation

**Key Fields**:
- Pricing Rule (Link: Pricing Rule)
- Rule Name
- Applied Discount Type
- Applied Discount Percentage
- Applied Discount Amount
- Applied Rate
- Original Rate
- Final Rate

#### 19. Quotation Discounts
**Purpose**: Discounts applied to quotation

**Key Fields**:
- Discount Type (Select: Percentage, Amount, Promotional Code)
- Discount Percentage
- Discount Amount
- Promotional Code (Link: Promotional Pricing)
- Discount Reason
- Applied On (Select: Grand Total, Item, Item Group)

#### 20. Sales and Pricing Settings
**Purpose**: Module-level settings

**Key Fields**:
- Default Price List
- Default Currency
- Default Quotation Validity (days)
- Auto-apply Pricing Rules (Check)
- Require Pricing Rule Approval (Check)
- Default Insurance Company
- Insurance Claim Approval Workflow
- Enable Promotional Pricing (Check)
- Enable Customer Pricing Agreements (Check)
- Naming Series for Sales Quotation
- Naming Series for Insurance Policy
- Naming Series for Insurance Claim
- Naming Series for Promotional Pricing
- Naming Series for Customer Pricing Agreement

### Business Logic

#### Pricing Rule Application:
1. System evaluates pricing rules in priority order
2. Rules are filtered based on:
   - Applicable To (Item, Item Group, Brand, Vehicle, Customer, etc.)
   - Valid dates
   - Quantity ranges
   - Customer groups/territories
3. Highest priority matching rule is applied
4. Multiple rules can be applied if configured
5. Final price is calculated after all rules

#### Insurance Claim Workflow:
1. Create claim from repair order
2. Submit claim to insurance company
3. Insurance company reviews and approves/rejects
4. If approved, payment is processed
5. Claim status is updated throughout the process

#### Sales Quotation Workflow:
1. Create quotation with items (vehicles/parts/services)
2. System applies pricing rules automatically
3. Add discounts if applicable
4. Add insurance if required
5. Submit quotation to customer
6. Customer accepts/rejects
7. If accepted, convert to Sales Order

### Integration Points
- **ERPNext Quotation**: Base quotation functionality
- **ERPNext Price List**: Base price list functionality
- **ERPNext Item Price**: Base item pricing
- **Sales Order**: Convert quotation to order
- **Sales Invoice**: For billing
- **General Repair Order**: For insurance claims
- **Body Repair Order**: For insurance claims
- **Vehicle Sales**: For vehicle quotations
- **Customer**: For customer-specific pricing

### Reports
- Sales Quotation Report (by status, customer, item type)
- Pricing Rule Effectiveness Report
- Insurance Claims Report (by company, status, amount)
- Insurance Policy Expiry Report
- Promotional Pricing Usage Report
- Customer Pricing Agreement Report
- Price Comparison Report (across price lists)
- Quotation Conversion Rate Report

---

## Common/Shared DocTypes

### 1. Vehicle Item (Shared)
Used across all modules for vehicle identification.

### 2. Repair Concern (Shared)
Used in both General Repair and Body Repair modules.

### 3. Repair Diagnostic (Shared)
Used in both General Repair and Body Repair modules.

### 4. Repair Type (Shared)
Used in both General Repair and Body Repair modules.

### 5. Transmission Type
**Purpose**: Vehicle transmission types (Manual, Automatic, CVT, etc.)

### 6. Drive Type
**Purpose**: Vehicle drive types (FWD, RWD, AWD, 4WD)

### 7. Fuel Type
**Purpose**: Fuel types (Petrol, Diesel, Electric, Hybrid, etc.)

### 8. Body Type
**Purpose**: Body types (Sedan, SUV, Hatchback, Coupe, etc.)

---

## Technical Implementation Notes

### 1. Serial Number Costing for Vehicles
- Use ERPNext's serial number tracking
- Implement custom method to calculate current cost from Stock Ledger Entry
- Ensure Stock Ledger Entry is created for each vehicle purchase
- Use serial number in Sales Invoice for accurate COGS

### 2. Parts Supersession Implementation
- Create custom validation in Item to check for supersession
- Implement JavaScript in forms to suggest superseded parts
- Create custom query filters for parts selection
- Maintain historical data for reporting

### 3. Module Structure
```
autods/
├── general_repair/
│   ├── doctype/
│   ├── module_onboarding/
│   └── workspace/
├── body_repair/
│   ├── doctype/
│   ├── module_onboarding/
│   └── workspace/
├── vehicle_sales/
│   ├── doctype/
│   ├── module_onboarding/
│   └── workspace/
├── spareparts/
│   ├── doctype/
│   ├── module_onboarding/
│   └── workspace/
├── sales_and_pricing/
│   ├── doctype/
│   ├── module_onboarding/
│   └── workspace/
└── autods/  # Shared doctypes
    └── doctype/
```

### 4. Database Considerations
- Use proper indexing on serial numbers for performance
- Index vehicle make/model/variant for quick filtering
- Index parts supersession relationships
- Consider partitioning for large transaction tables

### 5. API Endpoints
- Vehicle search by make/model/variant
- Parts search with compatibility filter
- Supersession lookup API
- Vehicle cost calculation API
- Parts availability check
- Pricing rule calculation API
- Insurance claim submission API
- Quotation generation API
- Promotional code validation API

### 6. Reports
- Vehicle Sales Report (by make/model/variant)
- Parts Sales Report (with supersession tracking)
- Repair Order Summary
- Parts Inventory Report (with compatibility)
- Vehicle Cost Analysis Report
- Parts Supersession Report
- Sales Quotation Report (by status, customer, item type)
- Pricing Rule Effectiveness Report
- Insurance Claims Report (by company, status, amount)
- Insurance Policy Expiry Report
- Promotional Pricing Usage Report
- Customer Pricing Agreement Report
- Price Comparison Report (across price lists)
- Quotation Conversion Rate Report

---

## Security & Permissions

### Roles
- **General Repair Manager**: Full access to General Repair module
- **Body Repair Manager**: Full access to Body Repair module
- **Vehicle Sales Manager**: Full access to Vehicle Sales module
- **Spareparts Manager**: Full access to Spareparts module
- **Sales and Pricing Manager**: Full access to Sales and Pricing module
- **Service Advisor**: Create and manage repair orders
- **Technician**: View assigned work, update status
- **Sales Executive**: Create quotations and sales orders
- **Insurance Coordinator**: Manage insurance policies and claims

### Permission Rules
- Technicians can only view/edit their assigned orders
- Service Advisors can create orders but may need approval for high-value orders
- Managers have full access to their respective modules
- System Manager has access to all modules

---

## Future Enhancements

1. **Warranty Management**: Track vehicle warranties and warranty claims
2. **Service History**: Complete service history per vehicle
3. **Parts Forecasting**: Predict parts demand based on service patterns
4. **Mobile App**: For technicians and service advisors
5. **Customer Portal**: For customers to view service history and book services
6. **Integration with OEM Systems**: For parts ordering and warranty claims
7. **Advanced Reporting**: Analytics and business intelligence
8. **Multi-location Support**: For dealerships with multiple locations

---

## Migration Considerations

### From Existing AutoDS
1. Map existing Repair module to General Repair
2. Create Body Repair module from scratch
3. Enhance Vehicle Sales with new features
4. Add Spareparts module with supersession
5. Create Sales and Pricing module with pricing and insurance management
6. Migrate existing data with proper mapping
7. Update all references and links

### Data Migration Steps
1. Export existing data
2. Map to new structure
3. Import with validation
4. Verify data integrity
5. Update user permissions
6. Train users on new structure

---

## Conclusion

This design provides a comprehensive framework for rebuilding the AutoDS application with five distinct modules. Each module is designed to be independent yet integrated, following ERPNext best practices and leveraging ERPNext's built-in functionality while adding automotive-specific features.

The design emphasizes:
- Clear module boundaries
- Proper integration with ERPNext core
- Serial number-based costing for vehicles
- Parts supersession management
- Comprehensive workflow support
- Scalability and maintainability

