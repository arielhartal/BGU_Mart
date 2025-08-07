# BGU Mart - Supermarket Chain Management System

A comprehensive database management system for supermarket chains built with Python and SQLite.

## 📋 Overview

BGU Mart is a software solution designed to manage supermarket chains, supporting:
- Employee management
- Product inventory tracking
- Supplier relationships
- Sales and delivery activities
- Financial reporting and tax logging

## 🏗️ Database Structure

The system uses SQLite with five main tables:

### Tables Schema

```sql
-- Branches: Store location information
CREATE TABLE branches (
    id                  INTEGER     PRIMARY KEY,
    location            TEXT        NOT NULL,
    number_of_employees INTEGER
);

-- Employees: Staff information
CREATE TABLE employees (
    id       INT         PRIMARY KEY,
    name     TEXT        NOT NULL,
    salary   REAL        NOT NULL,
    branche  INT REFERENCES branches(id)
);

-- Suppliers: Vendor information
CREATE TABLE suppliers (
    id                   INTEGER    PRIMARY KEY,
    name                 TEXT       NOT NULL,
    contact_information  TEXT
);

-- Products: Inventory items
CREATE TABLE products (
    id          INTEGER PRIMARY KEY,
    description TEXT    NOT NULL,
    price       REAL NOT NULL,
    quantity    INTEGER NOT NULL
);

-- Activities: Sales and deliveries log
CREATE TABLE activities (
    product_id      INTEGER REFERENCES products(id),
    quantity        INTEGER NOT NULL,
    activator_id    INTEGER NOT NULL,
    date            TEXT    NOT NULL
);
```

## 🛠️ Core Modules

### 1. initiate.py
**Purpose**: Database initialization and configuration loading

```bash
python initiate.py config.txt
```

**Features**:
- Creates fresh database (removes existing if present)
- Parses configuration file
- Populates initial data (branches, employees, suppliers, products)

**Configuration File Format**:
- `B,id,location,employee_count` - Branch
- `E,id,name,salary,branch_id` - Employee  
- `S,id,name,contact_info` - Supplier
- `P,id,description,price,quantity` - Product

### 2. action.py
**Purpose**: Process sales and delivery transactions

```bash
python action.py action.txt
```

**Features**:
- Processes sales (negative quantities) and deliveries (positive quantities)
- Validates inventory before sales
- Updates product quantities
- Logs all activities with timestamps

**Action File Format**:
- `product_id, quantity, activator_id, date`
- Positive quantity = Supplier delivery
- Negative quantity = Employee sale

### 3. printdb.py
**Purpose**: Generate comprehensive database reports

```bash
python printdb.py
```

**Output Includes**:
1. **Database Tables**: All records sorted by primary key
2. **Employee Report**: Name, salary, location, total sales income
3. **Activity Report**: Chronological activity log with supplier/seller details

## 📁 Project Structure

```
BGU_Mart/
├── README.md              # Project documentation
├── initiate.py           # Database initialization
├── action.py             # Transaction processing
├── printdb.py            # Reporting system
├── persistence.py        # Database utilities
├── dbtools.py           # Database helper functions
├── config.txt           # Sample configuration
├── action.txt           # Sample transactions
└── examples/            # Example files and outputs
```

## 🚀 Quick Start

### Prerequisites
- Python 3.9 or higher
- SQLite3 (included with Python)

### Installation

1. **Clone the repository**:
```bash
git clone https://github.com/arielhartal/BGU_Mart.git
cd BGU_Mart
```

2. **Initialize the database**:
```bash
python initiate.py config.txt
```

3. **Process transactions**:
```bash
python action.py action.txt
```

4. **Generate reports**:
```bash
python printdb.py
```

## 📊 Example Usage

### Sample Configuration (config.txt)
```
B,1,New York,50
B,2,Los Angeles,60
E,101,John Smith,50000,1
E,102,Jane Doe,60000,1
S,1,Acme Inc.,(123) 456-7890
P,1,Apple,0.5,10
P,2,Banana,0.25,20
```

### Sample Actions (action.txt)
```
1, 100, 1, 20230101     # Supplier 1 delivers 100 apples
2, -5, 101, 20230102    # Employee 101 sells 5 bananas
```

### Sample Output
```
Activities
(1, 100, 1, '20230101')
(2, -5, 101, '20230102')

Employees report
Jane Doe 60000.0 New York 0
John Smith 50000.0 New York 1.25

Activities report
('20230101', 'Apple', 100, None, 'Acme Inc.')
('20230102', 'Banana', -5, 'John Smith', None)
```

## 🔧 Technical Details

### Data Validation
- **Sales Validation**: Ensures sufficient inventory before processing sales
- **Failed Actions**: Silently ignored (no partial processing)
- **Data Integrity**: Foreign key constraints maintained

### Reporting Features
- **Sorted Output**: Tables sorted by primary key, activities by date
- **Sales Calculations**: Automatic revenue calculation per employee
- **Join Operations**: Complex SQL joins for comprehensive reporting

## 👥 Development Team

**Responsible TA**: Doron Cohen

**Course**: Software Project Laboratory (SPL)  
**Institution**: Ben-Gurion University of the Negev

## 📝 Assignment Requirements

This project fulfills Assignment 4 requirements:
- ✅ SQLite database implementation
- ✅ Three core Python modules
- ✅ Configuration file parsing
- ✅ Transaction processing
- ✅ Comprehensive reporting
- ✅ Command-line interface

## 🤝 Contributing

This is an academic assignment. For educational purposes only.

## 📄 License

Educational project - All rights reserved.

---

**Note**: This system is designed for educational purposes as part of the SPL course curriculum.
