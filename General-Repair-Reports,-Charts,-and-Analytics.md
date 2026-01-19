## Overview
This document outlines the comprehensive reporting and analytics solution for the General Repair module. The reports will provide insights into operations, financials, performance, and trends.

---

## 1. REPORTS (Query Reports)

### 1.1 General Repair Order Summary Report
**Purpose**: Overview of all General Repair Orders with key metrics
**Type**: Query Report (Python Script)
**Key Columns**:
- Order Number
- Customer
- Vehicle Unit / Plate No
- Repair Date
- Repair Type
- Status (DocStatus)
- Total Service Items Amount
- Total Parts Amount
- Total Sundry Items Amount
- Grand Total
- Created By
- Modified Date

**Filters**:
- Date Range (Repair Date)
- Customer
- Repair Type
- Status (Draft/Submitted/Cancelled)
- Vehicle Unit
- Plate No

**Grouping Options**:
- By Customer
- By Repair Type
- By Date (Daily/Weekly/Monthly)
- By Status

**Associated Charts**:
1. **Orders Trend Chart** (Line Chart)
   - X-axis: Repair Date (grouped by day/week/month)
   - Y-axis: Count of Orders
   - Purpose: Show order volume trends over time

2. **Revenue Trend Chart** (Line Chart)
   - X-axis: Repair Date (grouped by day/week/month)
   - Y-axis: Sum of Grand Total
   - Purpose: Show revenue trends over time

3. **Orders by Status Chart** (Pie Chart)
   - Group By: Status (Draft/Submitted/Cancelled)
   - Metric: Count of Orders
   - Purpose: Visualize status distribution

4. **Revenue by Repair Type Chart** (Bar Chart)
   - X-axis: Repair Type
   - Y-axis: Sum of Grand Total
   - Purpose: Compare revenue across repair types

5. **Top Customers Chart** (Bar Chart - Horizontal)
   - X-axis: Sum of Grand Total
   - Y-axis: Customer (Top 10)
   - Purpose: Identify top revenue-generating customers

---

### 1.2 General Repair Order Detailed Report
**Purpose**: Detailed breakdown of each order including all line items
**Type**: Query Report (Python Script)
**Key Columns**:
- Order Number
- Customer
- Vehicle Unit
- Plate No
- Vehicle ID No
- Odometer
- Repair Date
- Repair Type
- Service Items (with details: Item, Category, Technician, Hours, Rate, Amount, Bill Type)
- Parts (with details: Item, Item Type, Qty, Rate, Amount, Bill Type, Warehouse)
- Sundry Items (with details: Item, Qty, Rate, Amount, Bill Type)
- Job Cards (with status)
- Gate Pass
- Total Amounts by Bill Type (Customer/Insurance/Warranty)
- Grand Total

**Filters**:
- Order Number
- Customer
- Date Range
- Repair Type
- Bill Type

**Associated Charts**:
1. **Revenue by Bill Type Chart** (Pie/Donut Chart)
   - Group By: Bill Type (Customer/Insurance/Warranty)
   - Metric: Sum of Amount
   - Purpose: Visualize revenue distribution by billing type

2. **Service Items vs Parts vs Sundry Chart** (Stacked Bar Chart)
   - X-axis: Order Number or Date
   - Y-axis: Amount (stacked by Service Items, Parts, Sundry Items)
   - Purpose: Compare revenue components per order

---

### 1.3 General Repair Revenue Analysis Report
**Purpose**: Financial analysis of revenue by various dimensions
**Type**: Query Report (Python Script)
**Key Columns**:
- Period (Date)
- Customer
- Repair Type
- Bill Type (Customer/Insurance/Warranty)
- Service Items Revenue
- Parts Revenue
- Sundry Items Revenue
- Total Revenue
- Order Count

**Grouping**:
- By Date (Daily/Weekly/Monthly/Yearly)
- By Customer
- By Repair Type
- By Bill Type

**Calculations**:
- Revenue Growth (Period over Period)
- Average Order Value
- Revenue Distribution by Bill Type

**Filters**:
- Date Range
- Customer
- Repair Type
- Bill Type

**Associated Charts**:
1. **Revenue Trend Chart** (Line Chart)
   - X-axis: Period (Date - Daily/Weekly/Monthly)
   - Y-axis: Sum of Total Revenue
   - Purpose: Track revenue trends over time

2. **Revenue by Bill Type Chart** (Pie/Donut Chart)
   - Group By: Bill Type
   - Metric: Sum of Total Revenue
   - Purpose: Show revenue distribution by billing type

3. **Revenue by Repair Type Chart** (Bar Chart)
   - X-axis: Repair Type
   - Y-axis: Sum of Total Revenue
   - Purpose: Compare revenue across repair types

4. **Revenue Components Chart** (Stacked Area Chart)
   - X-axis: Period (Date)
   - Y-axis: Amount (stacked: Service Items, Parts, Sundry Items)
   - Purpose: Show revenue breakdown over time

5. **Revenue Growth Chart** (Line Chart with Percentage)
   - X-axis: Period
   - Y-axis: Revenue Growth % (Period over Period)
   - Purpose: Track revenue growth rate

---

### 1.4 General Repair Parts Consumption Report
**Purpose**: Track parts usage and inventory consumption
**Type**: Query Report (Python Script)
**Key Columns**:
- Order Number
- Repair Date
- Item Code
- Item Name
- Item Type (Mechanical Part/Body Part/Paint Material/Other)
- Quantity
- UOM
- Rate
- Amount
- Warehouse
- Bill Type
- Customer

**Grouping**:
- By Item
- By Item Type
- By Warehouse
- By Date

**Calculations**:
- Total Quantity Consumed
- Total Value
- Average Rate
- Consumption Trends

**Filters**:
- Date Range
- Item
- Item Type
- Warehouse
- Customer

**Associated Charts**:
1. **Parts Consumption Trend Chart** (Line Chart)
   - X-axis: Repair Date (grouped by day/week/month)
   - Y-axis: Sum of Quantity
   - Purpose: Track parts consumption trends over time

2. **Parts Consumption by Type Chart** (Pie/Donut Chart)
   - Group By: Item Type (Mechanical Part/Body Part/Paint Material/Other)
   - Metric: Sum of Quantity or Sum of Amount
   - Purpose: Visualize parts consumption by category

3. **Top Parts Consumed Chart** (Bar Chart)
   - X-axis: Sum of Quantity
   - Y-axis: Item Name (Top 10)
   - Purpose: Identify most frequently used parts

4. **Parts Value Trend Chart** (Line Chart)
   - X-axis: Repair Date (grouped by day/week/month)
   - Y-axis: Sum of Amount
   - Purpose: Track parts value consumption over time

5. **Parts by Warehouse Chart** (Bar Chart)
   - X-axis: Warehouse
   - Y-axis: Sum of Quantity
   - Purpose: Compare parts consumption across warehouses

---

### 1.5 General Repair Service Items Analysis Report
**Purpose**: Analyze service items performance and technician productivity
**Type**: Query Report (Python Script)
**Key Columns**:
- Order Number
- Repair Date
- Service Item
- Service Category
- Technician
- Hours
- Rate
- Amount
- Bill Type
- Customer

**Grouping**:
- By Service Item
- By Service Category
- By Technician
- By Date

**Calculations**:
- Total Hours by Technician
- Total Revenue by Service Item
- Average Hours per Service Item
- Technician Productivity (Revenue per Hour)

**Filters**:
- Date Range
- Service Item
- Service Category
- Technician
- Customer

---

### 1.6 General Repair Job Card Performance Report
**Purpose**: Track job card completion and technician performance
**Type**: Query Report (Python Script)
**Key Columns**:
- Job Card Number
- General Repair Order
- Customer
- Vehicle Unit
- Plate No
- Technician
- Work Area
- Service Category
- Repair Type
- Status
- Expected Completion Date
- Actual Completion Date
- Total Hours
- Start Time
- End Time
- On-Time Completion (Yes/No)
- Delay Hours

**Grouping**:
- By Technician
- By Work Area
- By Service Category
- By Status
- By Date

**Calculations**:
- Average Completion Time
- On-Time Completion Rate
- Technician Efficiency
- Work Area Utilization

**Filters**:
- Date Range
- Technician
- Work Area
- Status
- Service Category

**Associated Charts**:
1. **Job Card Status Distribution Chart** (Pie/Donut Chart)
   - Group By: Status
   - Metric: Count of Job Cards
   - Purpose: Visualize job card status distribution

2. **Technician Performance Chart** (Bar Chart)
   - X-axis: Technician
   - Y-axis: Count of Completed Job Cards or Average Completion Time
   - Purpose: Compare technician performance

3. **On-Time Completion Rate Chart** (Bar Chart)
   - X-axis: Technician or Work Area
   - Y-axis: On-Time Completion Rate (%)
   - Purpose: Track on-time completion performance

4. **Average Completion Time Chart** (Bar Chart)
   - X-axis: Technician or Service Category
   - Y-axis: Average Completion Time (Hours)
   - Purpose: Compare completion times

5. **Work Area Utilization Chart** (Bar Chart)
   - X-axis: Work Area
   - Y-axis: Count of Job Cards
   - Purpose: Track work area usage

6. **Completion Time Trend Chart** (Line Chart)
   - X-axis: Date
   - Y-axis: Average Completion Time
   - Purpose: Track completion time trends over time

---

### 1.7 General Repair Bill Type Analysis Report
**Purpose**: Analyze revenue distribution by billing type (Customer/Insurance/Warranty)
**Type**: Query Report (Python Script)
**Key Columns**:
- Period (Date)
- Bill Type
- Customer/Insurance Company
- Service Items Amount
- Parts Amount
- Sundry Items Amount
- Total Amount
- Order Count
- Percentage of Total Revenue

**Grouping**:
- By Bill Type
- By Customer/Insurance Company
- By Date

**Calculations**:
- Revenue Share by Bill Type
- Top Insurance Companies
- Warranty Claims Analysis

**Filters**:
- Date Range
- Bill Type
- Customer/Insurance Company

**Associated Charts**:
1. **Revenue by Bill Type Chart** (Pie/Donut Chart)
   - Group By: Bill Type
   - Metric: Sum of Total Amount
   - Purpose: Visualize revenue distribution by billing type

2. **Bill Type Trend Chart** (Stacked Area Chart)
   - X-axis: Period (Date)
   - Y-axis: Amount (stacked by Bill Type)
   - Purpose: Track bill type trends over time

3. **Top Insurance Companies Chart** (Bar Chart)
   - X-axis: Sum of Total Amount
   - Y-axis: Insurance Company (Top 10)
   - Purpose: Identify top insurance companies by revenue

4. **Warranty Claims Trend Chart** (Line Chart)
   - X-axis: Period (Date)
   - Y-axis: Sum of Total Amount (Bill Type = Warranty)
   - Purpose: Track warranty claims over time

5. **Bill Type Percentage Trend Chart** (Stacked Bar Chart - 100%)
   - X-axis: Period (Date)
   - Y-axis: Percentage (stacked by Bill Type)
   - Purpose: Show bill type distribution over time

---

### 1.8 General Repair Customer Analysis Report
**Purpose**: Customer-wise analysis of repair orders and revenue
**Type**: Query Report (Python Script)
**Key Columns**:
- Customer
- Vehicle Unit
- Plate No
- Total Orders
- Total Revenue
- Average Order Value
- Last Repair Date
- First Repair Date
- Service Items Revenue
- Parts Revenue
- Sundry Items Revenue
- Preferred Repair Type

**Grouping**:
- By Customer
- By Vehicle Unit

**Calculations**:
- Customer Lifetime Value
- Repeat Customer Rate
- Average Orders per Customer

**Filters**:
- Customer
- Date Range
- Vehicle Unit

**Associated Charts**:
1. **Top Customers by Revenue Chart** (Bar Chart - Horizontal)
   - X-axis: Sum of Total Revenue
   - Y-axis: Customer (Top 10)
   - Purpose: Identify top revenue-generating customers

2. **Customer Order Frequency Chart** (Bar Chart)
   - X-axis: Customer
   - Y-axis: Total Orders
   - Purpose: Identify repeat customers

3. **Average Order Value by Customer Chart** (Bar Chart)
   - X-axis: Customer
   - Y-axis: Average Order Value
   - Purpose: Compare average order values across customers

4. **Customer Lifetime Value Chart** (Bar Chart)
   - X-axis: Customer
   - Y-axis: Total Revenue (Lifetime)
   - Purpose: Show customer lifetime value

5. **Customer Revenue Trend Chart** (Line Chart - Multi-series)
   - X-axis: Date
   - Y-axis: Sum of Total Revenue
   - Series: Top 5 Customers
   - Purpose: Track revenue trends for top customers

---

### 1.9 General Repair Repair Type Analysis Report
**Purpose**: Analyze performance by repair type
**Type**: Query Report (Python Script)
**Key Columns**:
- Repair Type
- Order Count
- Total Revenue
- Average Order Value
- Average Completion Time
- Service Items Revenue
- Parts Revenue
- Sundry Items Revenue
- Most Common Service Items
- Most Common Parts

**Grouping**:
- By Repair Type

**Calculations**:
- Revenue Share by Repair Type
- Growth Rate by Repair Type

**Filters**:
- Date Range
- Repair Type

---

### 1.10 General Repair Inventory Valuation Report
**Purpose**: Track inventory value consumed in repairs
**Type**: Query Report (Python Script)
**Key Columns**:
- Item Code
- Item Name
- Item Type
- Warehouse
- Quantity Consumed
- Average Rate
- Total Value
- Number of Orders
- Last Used Date

**Grouping**:
- By Item
- By Item Type
- By Warehouse

**Calculations**:
- Total Inventory Value Consumed
- Top Consumed Items
- Inventory Turnover

**Filters**:
- Date Range
- Item
- Item Type
- Warehouse

**Associated Charts**:
1. **Top Consumed Items Chart** (Bar Chart)
   - X-axis: Sum of Quantity Consumed
   - Y-axis: Item Name (Top 10)
   - Purpose: Identify most consumed items

2. **Inventory Value by Item Type Chart** (Pie/Donut Chart)
   - Group By: Item Type
   - Metric: Sum of Total Value
   - Purpose: Visualize inventory value by category

3. **Inventory Consumption Trend Chart** (Line Chart)
   - X-axis: Date (Last Used Date)
   - Y-axis: Sum of Total Value
   - Purpose: Track inventory consumption trends

4. **Inventory by Warehouse Chart** (Bar Chart)
   - X-axis: Warehouse
   - Y-axis: Sum of Total Value
   - Purpose: Compare inventory consumption across warehouses

5. **Item Consumption Frequency Chart** (Bar Chart)
   - X-axis: Item Name
   - Y-axis: Number of Orders
   - Purpose: Identify items used most frequently

---

## 2. DASHBOARD CHARTS

### 2.1 General Repair Orders Trend Chart
**Type**: Line/Bar Chart
**Data Source**: General Repair Order
**Metrics**: Count of Orders
**Group By**: Date (Daily/Weekly/Monthly)
**Time Period**: Last 30 Days / Last 3 Months / Last Year
**Purpose**: Track order volume trends over time

---

### 2.2 General Repair Revenue Trend Chart
**Type**: Line Chart
**Data Source**: General Repair Order (Grand Total)
**Metrics**: Sum of Grand Total
**Group By**: Date (Daily/Weekly/Monthly)
**Time Period**: Last 30 Days / Last 3 Months / Last Year
**Purpose**: Track revenue trends over time

---

### 2.3 General Repair Revenue by Bill Type Chart
**Type**: Pie/Donut Chart
**Data Source**: Service Items, Parts, Sundry Items
**Metrics**: Sum of Amount by Bill Type
**Group By**: Bill Type (Customer/Insurance/Warranty)
**Time Period**: Current Month / Last Month / Last 3 Months
**Purpose**: Visualize revenue distribution by billing type

---

### 2.4 General Repair Revenue by Repair Type Chart
**Type**: Bar Chart
**Data Source**: General Repair Order
**Metrics**: Sum of Grand Total
**Group By**: Repair Type
**Time Period**: Current Month / Last Month / Last 3 Months
**Purpose**: Compare revenue across different repair types

---

### 2.5 General Repair Orders by Status Chart
**Type**: Pie/Donut Chart
**Data Source**: General Repair Order
**Metrics**: Count by DocStatus
**Group By**: Status (Draft/Submitted/Cancelled)
**Time Period**: Current
**Purpose**: Overview of order status distribution

---

### 2.6 General Repair Top Customers Chart
**Type**: Bar Chart (Horizontal)
**Data Source**: General Repair Order
**Metrics**: Sum of Grand Total
**Group By**: Customer
**Limit**: Top 10
**Time Period**: Current Month / Last Month / Last 3 Months
**Purpose**: Identify top revenue-generating customers

---

### 2.7 General Repair Top Service Items Chart
**Type**: Bar Chart
**Data Source**: GR Order Service Items
**Metrics**: Sum of Amount
**Group By**: Service Item
**Limit**: Top 10
**Time Period**: Current Month / Last Month / Last 3 Months
**Purpose**: Identify most profitable service items

---

### 2.8 General Repair Top Parts Consumed Chart
**Type**: Bar Chart
**Data Source**: GR Order Parts
**Metrics**: Sum of Quantity
**Group By**: Item
**Limit**: Top 10
**Time Period**: Current Month / Last Month / Last 3 Months
**Purpose**: Track most frequently used parts

---

### 2.9 General Repair Technician Performance Chart
**Type**: Bar Chart
**Data Source**: Job Card / Service Items
**Metrics**: Sum of Revenue (from Service Items) or Count of Job Cards
**Group By**: Technician
**Time Period**: Current Month / Last Month / Last 3 Months
**Purpose**: Compare technician productivity

---

### 2.10 General Repair Work Area Utilization Chart
**Type**: Bar Chart
**Data Source**: Job Card
**Metrics**: Count of Job Cards
**Group By**: Work Area
**Time Period**: Current Month / Last Month / Last 3 Months
**Purpose**: Track work area usage and capacity

---

### 2.11 General Repair Job Card Status Distribution Chart
**Type**: Pie/Donut Chart
**Data Source**: Job Card
**Metrics**: Count by Status
**Group By**: Status (Open/Work In Progress/On Hold/Completed/Cancelled)
**Time Period**: Current
**Purpose**: Overview of job card status distribution

---

### 2.12 General Repair Revenue vs Orders Chart
**Type**: Combination Chart (Line + Bar)
**Data Source**: General Repair Order
**Metrics**: 
- Bar: Count of Orders
- Line: Sum of Grand Total
**Group By**: Date (Weekly/Monthly)
**Time Period**: Last 3 Months / Last 6 Months
**Purpose**: Compare order volume with revenue trends

---

### 2.13 General Repair Parts Consumption by Type Chart
**Type**: Pie/Donut Chart
**Data Source**: GR Order Parts
**Metrics**: Sum of Quantity or Sum of Amount
**Group By**: Item Type (Mechanical Part/Body Part/Paint Material/Other)
**Time Period**: Current Month / Last Month / Last 3 Months
**Purpose**: Visualize parts consumption by category

---

### 2.14 General Repair Service Category Performance Chart
**Type**: Bar Chart
**Data Source**: GR Order Service Items
**Metrics**: Sum of Amount
**Group By**: Service Category
**Time Period**: Current Month / Last Month / Last 3 Months
**Purpose**: Compare revenue across service categories

---

### 2.15 General Repair Orders Heatmap (Existing Enhancement)
**Type**: Heatmap
**Data Source**: General Repair Order
**Metrics**: Count of Orders
**Group By**: Date (Calendar View)
**Time Period**: Current Year
**Purpose**: Visualize order distribution across calendar
**Note**: Already exists, may need enhancement

---

## 3. NUMBER CARDS (KPI Cards)

### 3.1 Total General Repair Orders
**Metric**: Count of General Repair Orders
**Filter**: Current Month / Last Month / All Time
**Comparison**: Previous Period

---

### 3.2 Total Revenue
**Metric**: Sum of Grand Total from General Repair Orders
**Filter**: Current Month / Last Month / All Time
**Comparison**: Previous Period

---

### 3.3 Average Order Value
**Metric**: Average of Grand Total
**Filter**: Current Month / Last Month / All Time
**Comparison**: Previous Period

---

### 3.4 Open Job Cards
**Metric**: Count of Job Cards with Status = "Open" or "Work In Progress"
**Filter**: Current
**Comparison**: Previous Period

---

### 3.5 Completed Job Cards
**Metric**: Count of Job Cards with Status = "Completed"
**Filter**: Current Month / Last Month
**Comparison**: Previous Period

---

### 3.6 Active Technicians
**Metric**: Count of Distinct Technicians with Job Cards in Current Month
**Filter**: Current Month
**Comparison**: Previous Period

---

### 3.7 Customer Orders
**Metric**: Count of Orders with Bill Type = "Customer"
**Filter**: Current Month / Last Month
**Comparison**: Previous Period

---

### 3.8 Insurance Orders
**Metric**: Count of Orders with Bill Type = "Insurance"
**Filter**: Current Month / Last Month
**Comparison**: Previous Period

---

### 3.9 Warranty Orders
**Metric**: Count of Orders with Bill Type = "Warranty"
**Filter**: Current Month / Last Month
**Comparison**: Previous Period

---

### 3.10 Parts Value Consumed
**Metric**: Sum of Amount from GR Order Parts
**Filter**: Current Month / Last Month
**Comparison**: Previous Period

---

## 4. ANALYTICS DASHBOARD

### 4.1 General Repair Analytics Dashboard
**Purpose**: Comprehensive dashboard combining all charts and KPIs
**Components**:
- Section 1: Key Performance Indicators (Number Cards)
  - Total Orders, Total Revenue, Average Order Value, Open Job Cards
- Section 2: Revenue Analytics
  - Revenue Trend Chart
  - Revenue by Bill Type Chart
  - Revenue by Repair Type Chart
  - Top Customers Chart
- Section 3: Operational Analytics
  - Orders Trend Chart
  - Job Card Status Distribution
  - Technician Performance Chart
  - Work Area Utilization Chart
- Section 4: Parts & Service Analytics
  - Top Service Items Chart
  - Top Parts Consumed Chart
  - Parts Consumption by Type Chart
  - Service Category Performance Chart
- Section 5: Calendar View
  - Orders Heatmap

**Filters** (Global):
- Date Range
- Customer
- Repair Type
- Technician
- Work Area

---

## 5. IMPLEMENTATION DETAILS

### 5.1 Report Structure
- All reports will be Query Reports using Python Script
- Reports will be stored in: `autods/general_repair/report/`
- Each report will have:
  - JSON configuration file
  - Python script file
  - Optional: JS file for customizations
  - Associated charts (stored in `autods/general_repair/report_chart/`)
  - Charts will be linked to reports using `use_report_chart: 1` and `report_name` field

### 5.2 Chart Structure
- **Report Charts**: Charts linked to reports
  - Will be stored in: `autods/general_repair/report_chart/`
  - Each chart will have a JSON configuration file
  - Will use `use_report_chart: 1` and reference the report name
  - Charts will automatically use report filters and data
  
- **Dashboard Charts**: Standalone charts for dashboards
  - Will be stored in: `autods/general_repair/dashboard_chart/`
  - Each chart will have a JSON configuration file
  - Can be based on DocType or Report

### 5.3 Number Cards Structure
- Number cards will be stored in: `autods/general_repair/number_card/`
- Each number card will have a JSON configuration file

### 5.4 Dashboard Structure
- Dashboard will be a Workspace
- Will be stored in: `autods/general_repair/workspace/`
- Will reference all charts and number cards

### 5.5 Permissions
- All reports, charts, and dashboards will have permissions for:
  - General Repair Manager
  - System Manager
  - Service Manager (if applicable)

---

## 6. TECHNICAL SPECIFICATIONS

### 6.1 Report Query Structure
```python
# Example structure for Python Script Reports
def execute(filters=None):
    columns = get_columns()
    data = get_data(filters)
    return columns, data

def get_columns():
    return [
        {"fieldname": "order_number", "label": "Order Number", "fieldtype": "Link", "options": "General Repair Order"},
        # ... more columns
    ]

def get_data(filters):
    conditions = get_conditions(filters)
    query = f"""
        SELECT 
            gro.name as order_number,
            gro.customer,
            # ... more fields
        FROM `tabGeneral Repair Order` gro
        WHERE {conditions}
    """
    return frappe.db.sql(query, as_dict=1)
```

### 6.2 Chart Configuration
- Chart Type: Line, Bar, Pie, Donut, Heatmap, Combination
- Data Source: DocType or Report
- Filters: Date Range, Customer, Repair Type, etc.
- Group By: Date, Customer, Repair Type, etc.
- Time Period: Configurable (Last 30 Days, Last 3 Months, etc.)

### 6.3 Number Card Configuration
- Metric Type: Count, Sum, Average
- DocType: General Repair Order, Job Card, etc.
- Field: Grand Total, Status, etc.
- Filters: Date Range, Status, etc.

---

## 7. SUMMARY

### Reports: 10 Query Reports
1. General Repair Order Summary Report
2. General Repair Order Detailed Report
3. General Repair Revenue Analysis Report
4. General Repair Parts Consumption Report
5. General Repair Service Items Analysis Report
6. General Repair Job Card Performance Report
7. General Repair Bill Type Analysis Report
8. General Repair Customer Analysis Report
9. General Repair Repair Type Analysis Report
10. General Repair Inventory Valuation Report

### Charts: 15 Dashboard Charts
1. General Repair Orders Trend Chart
2. General Repair Revenue Trend Chart
3. General Repair Revenue by Bill Type Chart
4. General Repair Revenue by Repair Type Chart
5. General Repair Orders by Status Chart
6. General Repair Top Customers Chart
7. General Repair Top Service Items Chart
8. General Repair Top Parts Consumed Chart
9. General Repair Technician Performance Chart
10. General Repair Work Area Utilization Chart
11. General Repair Job Card Status Distribution Chart
12. General Repair Revenue vs Orders Chart
13. General Repair Parts Consumption by Type Chart
14. General Repair Service Category Performance Chart
15. General Repair Orders Heatmap (Enhancement)

### Number Cards: 10 KPI Cards
1. Total General Repair Orders
2. Total Revenue
3. Average Order Value
4. Open Job Cards
5. Completed Job Cards
6. Active Technicians
7. Customer Orders
8. Insurance Orders
9. Warranty Orders
10. Parts Value Consumed

### Dashboards: 1 Comprehensive Analytics Dashboard
1. General Repair Analytics Dashboard

---

## 8. NEXT STEPS

After confirmation, implementation will proceed in the following order:
1. Create report directory structure
2. Implement Query Reports (10 reports)
3. Create Report Charts (48 charts - linked to reports)
4. Create Dashboard Charts (15 standalone charts)
5. Create Number Cards (10 cards)
6. Create/Update Analytics Dashboard
7. Set up permissions
8. Test all reports, charts, and dashboards
9. Update workspace to include new reports and dashboard

---

**Total Components to Create:**
- 10 Query Reports
- 48 Report Charts (associated with reports)
- 15 Dashboard Charts (standalone)
- 10 Number Cards
- 1 Analytics Dashboard
- **Total: 84 components**
