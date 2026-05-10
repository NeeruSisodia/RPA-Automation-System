# Invoice Automation System (RPA Project)

## Overview
This project is an end-to-end invoice automation system built using Robot Framework and UiPath. It automates invoice data processing, validation, and storage into a MySQL database.

The system reads invoice data from CSV files, validates business rules (reference number, IBAN, and amount checks), and stores processed results into structured database tables.

---

## Key Features

### 1. Invoice Data Processing
- Reads invoice header and row data from CSV files
- Groups invoice rows by invoice number
- Cleans and structures raw input data

### 2. Data Validation
- Validates reference number correctness
- Validates IBAN format
- Checks invoice amount consistency between header and rows
- Applies business rules for invoice status classification

### 3. Database Integration
- Stores invoice headers into `invoiceheader` table
- Stores invoice rows into `invoicerow` table
- Maintains invoice status in `invoicestatus` table
- Uses MySQL for structured data storage

### 4. Automation Logic
- Robot Framework handles data extraction, processing, and validation
- Python validation module (`validate.py`) supports custom checks
- UiPath handles workflow-based automation tasks (RPA layer)

---

## Technologies Used
- Robot Framework
- UiPath Studio
- Python (validation logic)
- MySQL Database
- CSV File Processing
- Git & GitHub

---

## Project Workflow

1. Read invoice data from CSV files  
2. Group data by invoice number  
3. Validate invoice fields:
   - Reference number
   - IBAN
   - Amount calculations  
4. Assign invoice status:
   - Approved
   - Reference Error
   - IBAN Error
   - Amount Mismatch  
5. Insert validated data into MySQL database  
6. Store invoice header and row details separately  

---

## Project Structure
RPA-Automation-System/
│
├── RobotFramework/
│ ├── invoice_automation.robot
│ ├── validate.py
│ └── csv_files/
│
├── UiPath/
│ ├── Main.xaml
│ ├── project.json
│ └── Screenshots/
│
├── Database/
│ └── schema.sql
│
└── README.md


---

## What I Learned
- Designing end-to-end automation workflows
- Working with Robot Framework for data processing
- Implementing business validation rules
- Integrating Python with automation frameworks
- Managing MySQL database operations
- Building structured RPA solutions

---

## Security Note
Database credentials and sensitive information have been excluded from the repository for security reasons.

---

## Author
Neeru Neeru  
Computer Applications Graduate (Finland)

GitHub: https://github.com/NeeruSisodia  
LinkedIn: https://www.linkedin.com/in/neeru-neeru-821857320/  
Email: naneeru405@gmail.com
