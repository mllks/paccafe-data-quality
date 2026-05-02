# Data Profiling and Data Quality — PacCafe

## Overview

This project focuses on profiling and validating a cafe sales dataset stored in a database container.

The main goals are:
- Perform data profiling across all tables in the database
- Generate structured profiling and quality reports
- Validate date and numeric fields
- Detect missing values and invalid negative numbers
- Provide recommendations for dataset cleaning and quality improvement

## Project Structure

- `paccafe.ipynb` — main notebook for data profiling and quality checks
- `requirements.txt` — Python dependencies for notebook execution
- `docker-compose.yaml` — container definition for running the database environment
- `profilling_report.json` / `quality_report.json` — example output reports
- `source_data/init.sql` — database initialization script used by Docker
- `README.md` — project documentation

## Dataset

The dataset covers cafe operations and includes tables for:
- `employees`
- `orders`
- `products`
- `order_details`
- `customers`
- `inventory_tracking`

It contains sales detail, employee records, customer loyalty points, inventory changes, and product catalog information.

## Tasks Implemented

### Data Profiling

Functions and processes included:
- List all tables available in the connected database
- Extract each table into a structured `pandas.DataFrame` dictionary
- Report row and column counts per table
- Inspect column data types for every table
- Check unique values for key columns:
  - `employees.role`
  - `orders.payment_method`
  - `products.category`
  - `inventory_tracking.reason`
- Build and save a profiling report in JSON format

### Data Quality Checks

Validation functions and checks included:
- Count missing values for every column
- Validate date fields against expected formats:
  - `employees.hire_date` — `yyyy-mm-dd`
  - `inventory_tracking.change_date` — `yyyy-mm-dd`
  - `orders.order_date` — `yyyy-mm-dd hh:mm:ss`
- Validate numeric columns for valid numeric values:
  - `products.unit_price`, `products.cost_price`
  - `orders.total_amount`
  - `order_details.unit_price`, `order_details.quantity`, `order_details.subtotal`
  - `inventory_tracking.quantity_change`
  - `customers.loyalty_points`
- Check negative-value constraints on the same numeric columns where negatives are not allowed
- Build and save a quality report in JSON format

## Output Reports

The project produces two JSON reports:
- `profiling_report.json` — contains table shapes, data types, and sampled unique values
- `quality_report.json` — contains missing value counts, date validity, numeric validity, and negative value checks


## Data Cleaning & Quality Improvements

Based on data profiling and quality, here are the main issues and recommended actions:

**1. Missing Values**
- customers.phone → NULL values, decide to fill or keep as optional
- customers.loyalty_points → NULL values, consider default = 0
- orders.customer_id → 250 NULL records, needs investigation

**2. Data Type Issues**
- products.unit_price → stored as text, clean ($) and convert to numeric (54 invalid values)
- products.cost_price → stored as text, clean ($) and convert to numeric (54 invalid values)

**3. Invalid Values**
- employees.role → contains invalid values (today, me, etc.), replace with valid roles
- inventory.reason → contains 'ERROR', replace with valid categories (Restock, Damaged, Expired)

**4. Negative Values**
- customers.loyalty_points → negative values found, should be ≥ 0, fix or investigate

**5. Date Consistency**
- all date columns → ensure no future or invalid historical dates
employees.hire_date → must be before related transactions

**6. General Improvements**
- atabase → add constraints (NOT NULL, CHECK)
- application/pipeline → validate data before insert
- pipeline → add automated data quality checks
- documentation → create data dictionary for all fields
---

## How to Use
**1. Requirements**

- OS :
    - Linux
    - WSL (Windows Subsystem For Linux)
    - MacOS
- Tools :
    - Dbeaver
    - Docker
    - Code Editor
- Programming Language :
    - Python
    - SQL
- Python Libray :
    - Pandas
    - datetime
    - json
    - sqlalchemy
    - psycopg2-binary
    - jupyter

**2. Preparation**

1. In project directory, **create and use virtual environment**. 
2. In virtual environment, install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. **Create env file** in project root directory :
    ```
    # Source
    SRC_POSTGRES_DB=...
    SRC_POSTGRES_HOST=...
    SRC_POSTGRES_USER=...
    SRC_POSTGRES_PASSWORD=...
    SRC_POSTGRES_PORT=...
    ```

4. Run the database container:
   ```bash
   docker compose up -d
   ```

5. Open the notebook(s) and run profiling and quality checks: `paccafe.ipynb`
6. Review generated JSON reports for final findings.

## Notes

This project is intended as a practical exercise in data profiling, validation, and report generation for a cafe sales dataset. It is designed to mimic real data engineering tasks for dataset understanding and data quality assurance.
