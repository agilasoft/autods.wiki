# AutoDS - Automotive Dealership Management System Design

## Overview

AutoDS is an ERPNext-based application for managing automotive dealership operations. The system is organized into four main modules:

1. **General Repair** - Basic repairs and maintenance services (PMS, routine servicing)
2. **Body Repair** - Body repairs, paint work, and related services
3. **Vehicle Sales** - Vehicle sales, configuration, editions, models, accessories, and serial number-based costing
4. **Spareparts** - Inventory management with parts supersession functionality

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
- Total Labor Cost
- Total Parts Cost
- Total Service Cost
- Grand Total

**Child Tables**:
- Diagnostics (Table: GR Order Diagnostics)
- Pre-Repair Inspection (Table: GR Order Pre-Repair Inspection)
- Service Items (Table: GR Order Service Items) - Labor/Service charges
- Spareparts (Table: GR Order Spareparts) - Parts consumption
- Customer Bill Items (Table: GR Customer Bill Items)
- Insurance Bill Items (Table: GR Insurance Bill Items)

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

#### 8. GR Order Spareparts
**Purpose**: Parts consumed in repair

**Key Fields**:
- Item (Link: Item)
- Item Name
- Qty
- UOM
- Rate
- Amount
- Bill Type (Select: Customer/Insurance/Warranty)
- Bill To (Link: Customer)
- Warehouse
- Serial No / Batch No (if applicable)

#### 9. General Repair Settings
**Purpose**: Module-level settings

**Key Fields**:
- Default Service Warehouse
- Default Service Cost Center
- Default Service Income Account
- Default Service Expense Account
- Naming Series for General Repair Order
- Auto-create Delivery Note
- Auto-create Sales Invoice

#### 10. Diagnostic Item
**Purpose**: Standard diagnostic procedures

**Key Fields**:
- Code
- Description
- Default Duration
- Default Rate

#### 11. Inspection Item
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
- Total Labor Cost
- Total Parts Cost
- Total Paint Cost
- Total Service Cost
- Grand Total

**Child Tables**:
- Diagnostics (Table: BR Order Diagnostics)
- Pre-Repair Inspection (Table: BR Order Pre-Repair Inspection)
- Body Work Items (Table: BR Order Body Work Items) - Body work labor
- Paint Work Items (Table: BR Order Paint Work Items) - Paint labor
- Body Parts (Table: BR Order Body Parts) - Body parts consumption
- Paint Materials (Table: BR Order Paint Materials) - Paint materials
- Customer Bill Items (Table: BR Customer Bill Items)
- Insurance Bill Items (Table: BR Insurance Bill Items)
- Photos (Table: BR Order Photos) - Before/After photos

#### 2. Body Repair Type
**Purpose**: Types of body repairs

**Key Fields**:
- Code
- Description
- Default Labor Rate
- Default Duration

#### 3. BR Order Body Work Items
**Purpose**: Body work labor charges

**Key Fields**:
- Body Work Item (Link: Item)
- Body Work Type (Link: Body Work Type)
- Technician
- Hours
- Rate
- Amount
- Bill Type (Select: Customer/Insurance/Warranty)
- Bill To (Link: Customer)

#### 4. BR Order Paint Work Items
**Purpose**: Paint work labor charges

**Key Fields**:
- Paint Work Item (Link: Item)
- Paint Work Type (Link: Paint Work Type)
- Painter
- Hours
- Rate
- Amount
- Bill Type (Select: Customer/Insurance/Warranty)
- Bill To (Link: Customer)

#### 5. BR Order Body Parts
**Purpose**: Body parts consumed

**Key Fields**:
- Item (Link: Item)
- Item Name
- Qty
- UOM
- Rate
- Amount
- Bill Type (Select: Customer/Insurance/Warranty)
- Bill To (Link: Customer)
- Warehouse
- Serial No / Batch No (if applicable)

#### 6. BR Order Paint Materials
**Purpose**: Paint materials consumed

**Key Fields**:
- Item (Link: Item)
- Item Name
- Qty
- UOM
- Rate
- Amount
- Color Code
- Paint Type (Select: Base, Clear, Primer, etc.)
- Bill Type (Select: Customer/Insurance/Warranty)
- Bill To (Link: Customer)
- Warehouse
- Serial No / Batch No (if applicable)

#### 7. BR Order Photos
**Purpose**: Before/after photos

**Key Fields**:
- Photo Type (Select: Before, After, During)
- Description
- Image (Attach)
- Taken Date
- Taken By

#### 8. Body Work Type
**Purpose**: Types of body work (e.g., Panel Replacement, Dent Repair)

**Key Fields**:
- Code
- Description
- Default Labor Rate
- Default Duration

#### 9. Paint Work Type
**Purpose**: Types of paint work (e.g., Full Paint, Spot Paint, Clear Coat)

**Key Fields**:
- Code
- Description
- Default Labor Rate
- Default Duration

#### 10. Body Repair Settings
**Purpose**: Module-level settings

**Key Fields**:
- Default Body Shop Warehouse
- Default Paint Shop Warehouse
- Default Body Shop Cost Center
- Default Paint Shop Cost Center
- Default Body Shop Income Account
- Default Paint Shop Expense Account
- Naming Series for Body Repair Order
- Auto-create Delivery Note
- Auto-create Sales Invoice

### Integration Points
- **Stock Entry**: For parts and paint materials consumption
- **Sales Invoice**: For customer billing
- **Delivery Note**: For parts delivery
- **Purchase Invoice**: For insurance claims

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

### 6. Reports
- Vehicle Sales Report (by make/model/variant)
- Parts Sales Report (with supersession tracking)
- Repair Order Summary
- Parts Inventory Report (with compatibility)
- Vehicle Cost Analysis Report
- Parts Supersession Report

---

## Security & Permissions

### Roles
- **General Repair Manager**: Full access to General Repair module
- **Body Repair Manager**: Full access to Body Repair module
- **Vehicle Sales Manager**: Full access to Vehicle Sales module
- **Spareparts Manager**: Full access to Spareparts module
- **Service Advisor**: Create and manage repair orders
- **Technician**: View assigned work, update status
- **Sales Executive**: Create quotations and sales orders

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
5. Migrate existing data with proper mapping
6. Update all references and links

### Data Migration Steps
1. Export existing data
2. Map to new structure
3. Import with validation
4. Verify data integrity
5. Update user permissions
6. Train users on new structure

---

## Conclusion

This design provides a comprehensive framework for rebuilding the AutoDS application with four distinct modules. Each module is designed to be independent yet integrated, following ERPNext best practices and leveraging ERPNext's built-in functionality while adding automotive-specific features.

The design emphasizes:
- Clear module boundaries
- Proper integration with ERPNext core
- Serial number-based costing for vehicles
- Parts supersession management
- Comprehensive workflow support
- Scalability and maintainability

