## Table of Contents

1. [Introduction](#introduction)
2. [Getting Started](#getting-started)
3. [General Repair Module](#general-repair-module)
4. [Body Repair Module](#body-repair-module)
5. [Vehicle Sales Module](#vehicle-sales-module)
6. [Spareparts Module](#spareparts-module)
7. [Sales and Pricing Module](#sales-and-pricing-module)
8. [Common Workflows](#common-workflows)
9. [Tips and Best Practices](#tips-and-best-practices)
10. [Troubleshooting](#troubleshooting)

---

## Introduction

### What is AutoDS?

AutoDS (Automotive Dealership System) is a comprehensive ERPNext-based application designed specifically for managing automotive dealership operations. It helps you manage vehicle sales, repairs, spare parts inventory, and pricing strategies all in one integrated system.

### Key Benefits

- **Unified Management**: Manage all dealership operations from a single platform
- **Efficient Workflows**: Streamlined processes for repairs, sales, and inventory
- **Accurate Tracking**: Serial number-based vehicle costing and parts supersession tracking
- **Flexible Pricing**: Advanced pricing strategies and rules
- **Insurance Integration**: Manage insurance claims and policies
- **Comprehensive Reporting**: Track performance across all operations

### System Modules

AutoDS is organized into five main modules:

1. **General Repair** - Basic repairs and maintenance services (PMS, routine servicing)
2. **Body Repair** - Body repairs, paint work, and related services
3. **Vehicle Sales** - Vehicle sales, configuration, editions, models, and accessories
4. **Spareparts** - Inventory management with parts supersession functionality
5. **Sales and Pricing** - Pricing management, sales quotations, and insurance management

---

## Getting Started

### Prerequisites

Before using AutoDS, ensure you have:

- ERPNext installed and configured
- User account with appropriate permissions
- Basic understanding of ERPNext navigation

### Initial Setup

1. **Access AutoDS Modules**
   - Log in to your ERPNext instance
   - Navigate to the AutoDS modules from the main menu
   - Each module appears as a separate section in the sidebar

2. **Configure Settings**
   - Start by configuring module-specific settings:
     - General Repair Settings
     - Body Repair Settings
     - Vehicle Sales Settings
     - Spareparts Settings
     - Sales and Pricing Settings

3. **Set Up Master Data**
   - Create master data records before processing transactions:
     - Vehicle Makes, Models, Variants, and Editions
     - Service Categories and Repair Concerns
     - Technician Groups
     - Parts and Items
     - Insurance Companies

### User Roles and Permissions

Common roles in AutoDS:

- **Service Advisor**: Creates and manages repair orders
- **Technician**: Views job cards and updates work status
- **Sales Executive**: Creates quotations and sales orders
- **Parts Manager**: Manages spare parts inventory
- **Service Manager**: Oversees all service operations
- **Administrator**: Full system access

Contact your system administrator to assign appropriate roles.

---

## General Repair Module

### Overview

The General Repair module handles basic vehicle repairs and maintenance services including Preventive Maintenance Service (PMS), routine servicing, and general mechanical repairs.

### Key Features

- Service order management
- Diagnostic and inspection workflows
- Technician assignment and management
- Service categories and pricing
- Integration with spareparts for parts consumption
- Customer billing (Customer/Insurance/Warranty)

### Creating a General Repair Order

1. **Navigate to General Repair Order**
   - Go to **General Repair** module
   - Click on **General Repair Order**
   - Click **New**

2. **Enter Basic Information**
   - **Customer**: Select the customer
   - **Vehicle Unit**: Select the vehicle
   - **Repair Date**: Enter the service date
   - **Plate No**: Vehicle plate number
   - **Vehicle ID No**: Vehicle identification number
   - **Odometer**: Current odometer reading
   - **Repair Type**: Select the type of repair

3. **Add Diagnostics**
   - Go to the **Diagnostics** tab
   - Click **Add Row**
   - Select **Diagnostic Item**
   - Enter findings and recommendations
   - Assign a technician if needed

4. **Perform Pre-Repair Inspection**
   - Go to the **Pre-Repair Inspection** tab
   - Review inspection items
   - Mark condition (Good, Fair, Poor, N/A)
   - Add notes and images as needed

5. **Add Service Items**
   - Go to the **Service Items** tab
   - Click **Add Row**
   - Select **Service Item** and **Service Category**
   - Enter **Hours** and **Rate**
   - Select **Bill Type** (Customer/Insurance/Warranty)
   - Amount is calculated automatically

6. **Add Parts**
   - Go to the **Parts** tab
   - Click **Add Row**
   - Select **Item**
   - Enter **Quantity** and **Rate**
   - Select **Warehouse** and **Bill Type**
   - For paint materials, enter **Color Code** and **Paint Type**

7. **Add Sundry Items** (if applicable)
   - Go to the **Sundry Items** tab
   - Add miscellaneous charges
   - Enter quantity, rate, and bill type

8. **Review Totals**
   - System automatically calculates:
     - Total Service Items Amount
     - Total Parts Amount
     - Total Sundry Items Amount
     - Grand Total

9. **Save and Submit**
   - Click **Save** to save as draft
   - Click **Submit** to finalize the order
   - Once submitted, parts consumption is recorded via Stock Entry

### Creating Job Cards

Job Cards help track individual work assignments:

1. From a General Repair Order, click **Create Job Card**
2. The system creates a Job Card linked to the repair order
3. Assign technicians and work areas
4. Update work details and status as work progresses

### Creating Gate Passes

Gate Passes track vehicle entry and exit:

1. From a General Repair Order, click **Create Gate Pass**
2. Select **Gate Pass Type** (Entry, Exit, or Both)
3. The system creates a Gate Pass document
4. Use this to track vehicle movements

### Billing

After completing the repair:

1. **Customer Billing**
   - Create Sales Invoice from the repair order
   - System includes all service items, parts, and sundry items
   - Select items based on Bill Type

2. **Insurance Billing**
   - For insurance claims, create separate invoices
   - Link to insurance company and policy
   - Include claim documents

3. **Warranty Billing**
   - For warranty work, create Purchase Invoice
   - Link to warranty provider

### Master Data Setup

#### Service Category

1. Go to **Service Category**
2. Enter:
   - **Code**: Unique identifier
   - **Description**: Service category name
   - **Service Type**: Type of service
   - **Default Labor Rate**: Standard rate
   - **Default Duration**: Expected hours

#### Repair Concern

1. Go to **Repair Concern**
2. Enter:
   - **Code**: Unique identifier
   - **Description**: Concern description
   - **Diagnostic**: Link to diagnostic procedure
   - **Is General Repair**: Check if applicable

#### Technician Group

1. Go to **Technician Group**
2. Enter:
   - **Group Name**: Name of the group
   - **Technicians**: Add technicians to the group
   - **Default Labor Rate**: Standard rate for the group

---

## Body Repair Module

### Overview

The Body Repair module manages body repair operations including paint work, panel replacement, dent repair, and related body shop services.

### Key Features

- Body repair order management
- Paint work tracking
- Photo documentation (before/after/during)
- Body parts and paint materials consumption
- Insurance claim integration

### Creating a Body Repair Order

1. **Navigate to Body Repair Order**
   - Go to **Body Repair** module
   - Click on **Body Repair Order**
   - Click **New**

2. **Enter Basic Information**
   - **Customer**: Select the customer
   - **Vehicle Unit**: Select the vehicle
   - **Repair Date**: Enter the service date
   - **Body Repair Type**: Select type of body repair
   - **Expected Completion Date**: When work will be finished

3. **Add Body Work Items**
   - Go to the **Body Work** tab
   - Add body work types (Panel Replacement, Dent Repair, etc.)
   - Enter labor hours and rates

4. **Add Paint Work Items**
   - Go to the **Paint Work** tab
   - Add paint work types (Full Paint, Spot Paint, etc.)
   - Enter labor hours and rates

5. **Add Parts**
   - Go to the **Parts** tab
   - Add body parts, paint materials, and other parts
   - For paint materials, specify:
     - **Color Code**
     - **Paint Type** (Base, Clear, Primer, etc.)

6. **Add Service Items**
   - Go to the **Service Items** tab
   - Add additional labor charges

7. **Add Sundry Items** (if applicable)
   - Go to the **Sundry Items** tab
   - Add miscellaneous charges

8. **Document with Photos**
   - Go to the **Photos** tab
   - Add photos with:
     - **Photo Type** (Before, After, During)
     - **Description**
     - **Image** attachment
     - **Taken Date** and **Taken By**

9. **Save and Submit**
   - Review totals
   - Save and submit the order

### Master Data Setup

#### Body Repair Type

1. Go to **Body Repair Type**
2. Enter code, description, and default settings

#### Body Work Type

1. Go to **Body Work Type**
2. Enter:
   - **Code**: Unique identifier
   - **Description**: Type of body work
   - **Default Labor Rate**: Standard rate
   - **Default Duration**: Expected hours

#### Paint Work Type

1. Go to **Paint Work Type**
2. Enter:
   - **Code**: Unique identifier
   - **Description**: Type of paint work
   - **Default Labor Rate**: Standard rate
   - **Default Duration**: Expected hours

---

## Vehicle Sales Module

### Overview

The Vehicle Sales module manages vehicle sales operations including vehicle configuration, editions, models, accessories, and serial number-based costing.

### Key Features

- Vehicle master data (Make, Model, Variant, Edition)
- Vehicle configuration and pricing
- Accessory management
- Sales quotation and order management
- Serial number-based costing
- Vehicle delivery management
- Trade-in vehicle handling

### Setting Up Vehicle Master Data

#### Vehicle Make

1. Go to **Vehicle Make**
2. Enter:
   - **Make Code**: Unique code (e.g., "TOY")
   - **Make Name**: Manufacturer name (e.g., "Toyota")
   - **Description**: Additional details
   - **Country of Origin**: Manufacturing country

#### Vehicle Model

1. Go to **Vehicle Model**
2. Enter:
   - **Model Code**: Unique code
   - **Model Name**: Model name (e.g., "Camry")
   - **Vehicle Make**: Link to Vehicle Make
   - **Description**: Additional details

#### Vehicle Variant

1. Go to **Vehicle Variant**
2. Enter:
   - **Variant Code**: Unique code
   - **Variant Name**: Variant name
   - **Vehicle Model**: Link to Vehicle Model
   - **Engine Capacity**: Engine size
   - **Transmission Type**: Link to Transmission Type
   - **Drive Type**: Link to Drive Type
   - **Fuel Type**: Link to Fuel Type
   - **Body Type**: Link to Body Type

#### Vehicle Edition

1. Go to **Vehicle Edition**
2. Enter:
   - **Edition Code**: Unique code
   - **Edition Name**: Edition name (e.g., "LE", "XLE")
   - **Vehicle Variant**: Link to Vehicle Variant
   - **Base Price**: Starting price
   - **Edition Premium**: Additional cost for this edition
   - **Features**: Add edition-specific features

### Creating Vehicle Items

Vehicle Items represent individual vehicles in inventory:

1. Go to **Vehicle Item**
2. Enter:
   - **Vehicle Make**: Select make
   - **Vehicle Model**: Select model
   - **Vehicle Variant**: Select variant
   - **Vehicle Edition**: Select edition
   - **Serial Number**: Unique VIN/chassis number
   - **Color**: Vehicle color
   - **Year**: Model year
   - **Purchase Price**: Cost price
   - **Selling Price**: List price
3. Save the record
4. System creates corresponding Item and Serial Number records

### Managing Vehicle Accessories

1. Go to **Vehicle Accessory**
2. Enter:
   - **Accessory Code**: Unique code
   - **Accessory Name**: Accessory name
   - **Item**: Link to Item master
   - **Category**: Interior, Exterior, Performance, Safety, etc.
   - **Compatible Models**: Add compatible vehicle models
   - **Default Price**: Standard price
   - **Installation Cost**: Cost to install
3. Save the record

### Creating Vehicle Quotations

1. **Navigate to Vehicle Quotation**
   - Go to **Vehicle Sales** module
   - Click on **Vehicle Quotation**
   - Click **New**

2. **Enter Customer Information**
   - **Customer**: Select customer
   - **Quotation Date**: Today's date
   - **Valid Until**: Quotation expiry date

3. **Select Vehicle**
   - **Vehicle Item**: Select from available vehicles
   - System displays:
     - Base Price
     - Edition Premium
     - Vehicle details

4. **Add Accessories** (optional)
   - Go to **Accessories** tab
   - Click **Add Row**
   - Select **Accessory**
   - System fills Item, Rate, and Installation Cost
   - Adjust quantities as needed

5. **Add Trade-in** (optional)
   - **Trade-in Vehicle**: Select customer's trade-in vehicle
   - **Trade-in Value**: Enter appraised value
   - System deducts from total

6. **Apply Discounts** (if applicable)
   - Enter **Discount Amount**
   - System recalculates total

7. **Review Totals**
   - System calculates:
     - Base Price
     - Edition Premium
     - Accessories Total
     - Trade-in Value
     - Discount Amount
     - **Total Amount**

8. **Save and Submit**
   - Save as draft or submit
   - Submit to send to customer

### Converting Quotation to Sales Order

1. Open the submitted Vehicle Quotation
2. Click **Create Sales Order**
3. System creates Vehicle Sales Order with all details
4. Review and submit the Sales Order

### Vehicle Delivery

1. **Navigate to Vehicle Delivery**
   - Go to **Vehicle Sales** module
   - Click on **Vehicle Delivery**
   - Click **New**

2. **Link to Sales Order**
   - **Sales Order**: Select the Vehicle Sales Order
   - System auto-fills customer and vehicle details

3. **Complete Delivery Checklist**
   - Go to **Delivery Checklist** tab
   - Review all checklist items
   - Mark items as completed
   - Add notes if needed

4. **Enter Delivery Details**
   - **Delivery Date**: Actual delivery date
   - **Delivery Warehouse**: Location
   - **Delivery Person**: Who delivered the vehicle

5. **Save and Submit**
   - Complete the delivery process
   - System updates vehicle status

---

## Spareparts Module

### Overview

The Spareparts module manages inventory with advanced features including parts supersession and vehicle compatibility tracking.

### Key Features

- Parts inventory management
- Parts supersession (replacement parts)
- Vehicle compatibility tracking
- Parts pricing management
- Integration with repair orders

### Parts Supersession

Parts Supersession tracks when one part replaces another:

1. **Navigate to Parts Supersession**
   - Go to **Spareparts** module
   - Click on **Parts Supersession**
   - Click **New**

2. **Enter Supersession Details**
   - **Original Part**: The part being replaced
   - **Superseding Part**: The replacement part
   - **Supersession Type**: One-way or Two-way
   - **Effective Date**: When supersession takes effect
   - **Reason**: Why the part was superseded

3. **Save the Record**
   - System maintains historical data
   - New orders for original part will suggest superseded part

### Parts Compatibility

Track which parts are compatible with which vehicles:

1. **Navigate to Parts Compatibility**
   - Go to **Spareparts** module
   - Click on **Parts Compatibility**
   - Click **New**

2. **Enter Compatibility Details**
   - **Item**: The part
   - **Vehicle Make**: Compatible make (optional)
   - **Vehicle Model**: Compatible model (optional)
   - **Vehicle Variant**: Compatible variant (optional)
   - **Notes**: Additional compatibility information

3. **Save the Record**
   - System uses this when selecting parts in repair orders
   - Filters parts based on vehicle make/model

### Using Parts in Repair Orders

When adding parts to a General Repair Order or Body Repair Order:

1. System automatically filters parts based on:
   - Vehicle compatibility
   - Parts supersession (suggests superseded parts)
   - Warehouse availability

2. If you select a superseded part:
   - System shows warning
   - Suggests the superseding part
   - Allows override if needed

3. System tracks:
   - Parts consumption
   - Inventory levels
   - Cost of parts used

---

## Sales and Pricing Module

### Overview

The Sales and Pricing module manages pricing strategies, sales quotations, insurance operations, and pricing rules across all dealership operations.

### Key Features

- Comprehensive pricing management
- Sales quotation management (vehicles, parts, services)
- Insurance company and policy management
- Insurance claim processing
- Pricing rules and strategies
- Customer-specific pricing
- Promotional pricing and discounts

### Setting Up Insurance Companies

1. **Navigate to Insurance Company**
   - Go to **Sales and Pricing** module
   - Click on **Insurance Company**
   - Click **New**

2. **Enter Company Details**
   - **Company Name**: Insurance company name
   - **Contact Information**: Address, phone, email
   - **Insurance Types Offered**: Add types (Comprehensive, Third Party, etc.)
   - **Commission Rate**: Standard commission percentage

3. **Save the Record**

### Creating Pricing Strategies

1. **Navigate to Pricing Strategy**
   - Go to **Sales and Pricing** module
   - Click on **Pricing Strategy**
   - Click **New**

2. **Enter Strategy Details**
   - **Strategy Code**: Unique identifier
   - **Strategy Name**: Descriptive name
   - **Strategy Type**: Standard, Promotional, Volume, Customer-Specific, Seasonal
   - **Valid From/To**: Date range
   - **Priority**: Higher priority strategies apply first
   - **Applicable To**: Vehicles, Parts, Services, or All

3. **Add Pricing Rules**
   - Go to **Pricing Rules** tab
   - Add rules with:
     - Rule Type (Discount, Markup, Fixed Price, Percentage)
     - Applicable To (Item, Item Group, Brand, Customer, etc.)
     - Conditions and values

4. **Save and Activate**
   - Set Status to **Active** when ready

### Creating Sales Quotations

1. **Navigate to Sales Quotation**
   - Go to **Sales and Pricing** module
   - Click on **Sales Quotation**
   - Click **New**

2. **Enter Basic Information**
   - **Customer**: Select customer
   - **Quotation Date**: Today's date
   - **Valid Until**: Expiry date
   - **Quotation Type**: Vehicle, Parts, Service, or Combined
   - **Price List**: Select applicable price list

3. **Add Items**
   - Go to **Items** tab
   - Click **Add Row**
   - Select **Item Type** (Vehicle, Part, Service, Accessory)
   - Select **Item**
   - Enter **Quantity** and **Rate**
   - System applies pricing rules automatically

4. **Review Applied Pricing Rules**
   - Go to **Applied Pricing Rules** tab
   - View which rules were applied
   - Review discounts and adjustments

5. **Add Discounts** (if applicable)
   - Go to **Discounts** tab
   - Add additional discounts
   - Enter discount type and amount

6. **Add Insurance Details** (if applicable)
   - Go to **Insurance Details** tab
   - Select **Insurance Company**
   - Enter policy details

7. **Review Totals**
   - System calculates:
     - Subtotal
     - Total Discount
     - Total Tax
     - Grand Total

8. **Save and Submit**
   - Save as draft or submit to customer

### Managing Insurance Claims

1. **Navigate to Insurance Claim**
   - Go to **Sales and Pricing** module
   - Click on **Insurance Claim**
   - Click **New**

2. **Enter Claim Details**
   - **Insurance Company**: Select company
   - **Policy Number**: Policy reference
   - **Customer**: Claimant
   - **Vehicle**: Affected vehicle
   - **Claim Date**: Date of incident
   - **Claim Amount**: Total claim value

3. **Add Claim Documents**
   - Go to **Documents** tab
   - Attach photos, estimates, police reports, etc.

4. **Link to Repair Order**
   - Link to General Repair Order or Body Repair Order
   - System tracks claim status

5. **Save and Submit**
   - Submit for processing
   - Track approval status

---

## Common Workflows

### Complete Repair Workflow

1. **Customer Arrives**
   - Create Gate Pass (Entry)
   - Create General Repair Order or Body Repair Order

2. **Initial Assessment**
   - Perform diagnostics
   - Complete pre-repair inspection
   - Document findings

3. **Work Authorization**
   - Get customer approval
   - Submit repair order
   - Create Job Cards for technicians

4. **Work Execution**
   - Technicians update Job Cards
   - Add service items and parts as work progresses
   - Document with photos (for body repairs)

5. **Quality Check**
   - Perform post-repair inspection
   - Verify work completion

6. **Billing**
   - Create Sales Invoice
   - Separate invoices for customer, insurance, or warranty
   - Process payment

7. **Vehicle Delivery**
   - Create Gate Pass (Exit)
   - Hand over vehicle to customer
   - Update odometer reading

### Complete Sales Workflow

1. **Customer Inquiry**
   - Create Vehicle Quotation
   - Configure vehicle with accessories
   - Apply pricing rules and discounts

2. **Quotation Approval**
   - Submit quotation to customer
   - Track quotation status

3. **Order Confirmation**
   - Convert quotation to Sales Order
   - Process payment/deposit

4. **Vehicle Preparation**
   - Prepare vehicle for delivery
   - Install accessories if ordered

5. **Delivery**
   - Create Vehicle Delivery
   - Complete delivery checklist
   - Hand over vehicle and documents

6. **Post-Delivery**
   - Create Sales Invoice
   - Update vehicle status
   - Schedule follow-up

### Parts Ordering Workflow

1. **Identify Need**
   - From repair order, identify required parts
   - Check inventory availability

2. **Handle Supersession**
   - If part is superseded, system suggests replacement
   - Confirm or override as needed

3. **Check Compatibility**
   - System filters parts by vehicle compatibility
   - Verify selected parts are correct

4. **Order Parts** (if not in stock)
   - Create Purchase Order
   - Receive parts via Purchase Receipt

5. **Consume Parts**
   - Add parts to repair order
   - System creates Stock Entry on submission
   - Inventory is updated automatically

---

## Tips and Best Practices

### General Tips

1. **Master Data First**
   - Set up all master data before processing transactions
   - Maintain consistent naming conventions
   - Keep master data updated

2. **Use Naming Series**
   - Configure naming series for all document types
   - Makes documents easier to identify and track

3. **Regular Backups**
   - Ensure regular system backups
   - Test backup restoration procedures

4. **User Training**
   - Train users on their specific modules
   - Document custom workflows
   - Keep training materials updated

### General Repair Tips

1. **Complete Inspections**
   - Always perform pre-repair inspections
   - Document findings thoroughly
   - Use photos when helpful

2. **Accurate Time Tracking**
   - Record actual hours worked
   - Helps with pricing and scheduling

3. **Parts Management**
   - Check parts availability before starting work
   - Order parts in advance when possible
   - Track parts consumption accurately

### Vehicle Sales Tips

1. **Vehicle Configuration**
   - Maintain accurate vehicle master data
   - Keep pricing updated
   - Document all vehicle features

2. **Quotation Management**
   - Set appropriate validity periods
   - Follow up on pending quotations
   - Track conversion rates

3. **Accessory Sales**
   - Promote compatible accessories
   - Bundle accessories for better value
   - Track installation costs

### Spareparts Tips

1. **Supersession Management**
   - Keep supersession records updated
   - Review supersession history regularly
   - Train staff on supersession handling

2. **Compatibility Tracking**
   - Maintain accurate compatibility records
   - Update when new models are added
   - Use compatibility for better part selection

3. **Inventory Management**
   - Set appropriate reorder levels
   - Monitor fast-moving parts
   - Regular stock audits

### Pricing Tips

1. **Pricing Strategies**
   - Test different pricing strategies
   - Monitor strategy effectiveness
   - Adjust based on market conditions

2. **Customer Pricing**
   - Maintain customer-specific agreements
   - Review and update regularly
   - Track profitability by customer

3. **Promotional Pricing**
   - Plan promotions in advance
   - Set clear start and end dates
   - Monitor promotional performance

---

## Troubleshooting

### Common Issues

#### Issue: Cannot create repair order

**Possible Causes:**
- Missing master data (Customer, Vehicle, Repair Type)
- Insufficient permissions
- Required fields not filled

**Solutions:**
- Verify all master data is set up
- Check user permissions
- Review required fields

#### Issue: Parts not showing in repair order

**Possible Causes:**
- Parts not compatible with vehicle
- Parts not in selected warehouse
- Parts marked as inactive

**Solutions:**
- Check parts compatibility settings
- Verify warehouse selection
- Check item status

#### Issue: Pricing rules not applying

**Possible Causes:**
- Pricing strategy not active
- Date range expired
- Conditions not met
- Lower priority strategy overriding

**Solutions:**
- Check strategy status and dates
- Verify conditions are met
- Review strategy priority

#### Issue: Cannot submit repair order

**Possible Causes:**
- Missing required child table entries
- Invalid dates
- Negative quantities or amounts
- Validation errors

**Solutions:**
- Review all tabs for required entries
- Check date fields
- Verify all amounts are positive
- Read validation messages

#### Issue: Stock Entry not created

**Possible Causes:**
- Repair order not submitted
- No parts in order
- Warehouse not specified
- Stock Entry creation disabled in settings

**Solutions:**
- Ensure order is submitted
- Verify parts are added
- Check warehouse settings
- Review General Repair Settings

### Getting Help

1. **System Administrator**
   - Contact your system administrator for:
     - Permission issues
     - Configuration changes
     - Master data setup

2. **Documentation**
   - Refer to this guide
   - Check ERPNext documentation
   - Review module-specific help

3. **Support**
   - Contact Agilasoft Technologies Inc. for:
     - Technical support
     - Feature requests
     - Bug reports

---

## Appendix

### Glossary

- **Bill Type**: How an item is billed (Customer, Insurance, or Warranty)
- **Body Repair**: Repairs to vehicle body, paint, and panels
- **Diagnostic**: Procedure to identify vehicle problems
- **Edition**: Specific trim level of a vehicle variant
- **General Repair**: Basic mechanical repairs and maintenance
- **Job Card**: Work assignment for technicians
- **Make**: Vehicle manufacturer (e.g., Toyota, Honda)
- **Model**: Specific vehicle model (e.g., Camry, Accord)
- **PMS**: Preventive Maintenance Service
- **Parts Supersession**: When one part replaces another
- **Quotation**: Sales proposal to customer
- **Serial Number**: Unique vehicle identifier (VIN/chassis number)
- **Service Category**: Classification of services
- **Variant**: Specific configuration of a model (engine, transmission, etc.)
- **Vehicle Item**: Individual vehicle in inventory

### Keyboard Shortcuts

- **Ctrl + S**: Save document
- **Ctrl + Enter**: Submit document
- **Ctrl + B**: Bold text (in text fields)
- **Ctrl + I**: Italic text (in text fields)
- **F2**: Edit document
- **F9**: Refresh

### Document Statuses

- **Draft**: Document is being prepared
- **Submitted**: Document is finalized
- **Cancelled**: Document is cancelled
- **Completed**: Work is finished (for orders)

---

## Revision History

| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 1.0 | 2025-01-XX | Initial release | AutoDS Team |

---

**AutoDS User's Guide**  
Copyright © 2025 Agilasoft Technologies Inc.  
All rights reserved.

For support, contact: info@agilasoft.com
