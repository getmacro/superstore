# Standard Operating Procedure: Combining Multiple Regional Orders Files

## Purpose
This procedure combines 7 source files from 4 regions into a unified orders dataset. Use this process monthly or as needed when new data files are received with the same structure.

## Source Files Expected
1. **Orders_East.xlsx** - Excel worksheet from East region
2. **Orders_Central.csv** - CSV file from Central region  
3. **Orders_West.csv** - CSV file from West region
4. **orders_south_YYYY.csv** - Multiple CSV files from South region (one per year)

## Import Process by File

### Orders_East.xlsx (Excel File)
**Import Instructions:**
- Load the worksheet named "Orders_East"
- No encoding specification needed for Excel files

**Potential Transformations:**
- **Sales Column:** Check for and remove "USD" prefix from values before converting to numeric
- **Missing Country Column:** Add "United States" as default value if country column is missing
- **NULL Rows:** Filter out completely empty rows where all columns are NULL
- **Column Names to Note:** May use "Discount" (singular) instead of "Discounts"
- **Region:** Verify region column contains "East"

### Orders_Central.csv 
**Import Instructions:**
- **MUST use latin-1 encoding** - UTF-8 will cause unicode errors

**Potential Transformations:**
- **Date Reconstruction:** Check if dates are in separate Year/Month/Day columns that need combining:
  - Order Year + Order Month + Order Day → order_date
  - Ship Year + Ship Month + Ship Day → ship_date
  - Ensure proper date formatting (YYYY-MM-DD)
- **Discount Column:** Look for "Discounts" (plural) column that may contain text "None" for missing values - convert "None" to NULL
  - Note: "None" typically appears only in the Discounts column, not in other columns
- **Product Column:** Check if column is named "Product" instead of "Product Name" - rename for consistency
- **Missing Region:** Add "Central" if region column is missing

### Orders_West.csv
**Import Instructions:**
- **MUST use latin-1 encoding** - UTF-8 will cause unicode errors

**Potential Transformations:**
- **Duplicate Columns:** Check for duplicate columns with different prefixes (e.g., "Row ID" and "Right_Row ID") - use only one set
- **Duplicate Rows:** Apply deduplication to remove duplicate records if present
- **NULL Rows:** Filter out any rows where Order ID is NULL

### South Region Files (orders_south_YYYY.csv)
**Import Instructions:**
- **MUST use latin-1 encoding for ALL files** - UTF-8 will cause unicode errors
- Process each year's file separately

**Potential Transformations (apply to each file):**
- **Date Parsing:** Check if dates are stored as text in format "M/D/YYYY H:MM" - parse to proper date format if needed
- **Ship Date:** Same format as order date - parse to proper date format if needed
- **Region:** Verify region column contains "South"

## Data Standardization Requirements

### Required Column Mapping
Ensure all datasets use these standardized column names:

**Standard Column Names and Their Sources:**

- **row_id:** Maps from "Row ID" in all files
- **order_id:** Maps from "Order ID" in all files
- **order_date:** 
  - East: "Order Date" 
  - Central: Construct from Year/Month/Day columns
  - West: "Order Date"
  - South: Parse from string format
- **ship_date:** 
  - East: "Ship Date"
  - Central: Construct from Year/Month/Day columns
  - West: "Ship Date"
  - South: Parse from string format
- **ship_mode:** Maps from "Ship Mode" in all files
- **customer_id:** Maps from "Customer ID" in all files
- **customer_name:** Maps from "Customer Name" in all files
- **segment:** Maps from "Segment" in all files
- **country:** 
  - East: Add "United States" (column missing)
  - Central/West/South: "Country" column exists
- **city:** Maps from "City" in all files
- **state:** Maps from "State" in all files
- **postal_code:** Maps from "Postal Code" in all files
- **region:** 
  - East/West/South: "Region" column exists
  - Central: Add "Central" (column missing)
- **product_id:** Maps from "Product ID" in all files
- **category:** Maps from "Category" in all files
- **sub_category:** Maps from "Sub-Category" in all files
- **product_name:** 
  - East/West/South: "Product Name"
  - Central: "Product" (different name)
- **sales:** 
  - East: Remove "USD" prefix from "Sales"
  - Central/West/South: "Sales" column
- **quantity:** Maps from "Quantity" in all files
- **discount:** 
  - East/West/South: "Discount" (singular)
  - Central: "Discounts" (plural) with "None" text to handle
- **profit:** Maps from "Profit" in all files

### Data Type Requirements
- **Dates:** Convert to date type (not timestamp or string)
- **Sales/Profit:** Numeric/decimal type
- **Quantity:** Integer type
- **Discount:** Numeric/decimal type (NULL for "None" values)
- **IDs and Names:** Text/string type

### NULL Value Handling Philosophy
- **NULL**: Represents missing/unknown data (e.g., discount information not captured)
- **0.0**: Represents a known zero value (e.g., no discount was applied)
- **"None" text**: Central's way of representing missing data - convert to NULL, not 0
- **Empty rows**: Completely blank rows in Excel/CSV files - filter these out entirely

## Combination Process

1. **Transform Each Dataset:**
   - Apply all required transformations listed above
   - Ensure column names match the standard naming

2. **Combine All Datasets:**
   - Use UNION ALL to combine all transformed datasets
   - Order by order_date and order_id for consistency

3. **Create Final View:**
   - Name the view "orders" in the main schema
   - This provides easy access for downstream analysis

## Quality Validation Checklist

After processing, verify:

### Data Processing Results
- East region data processed (check for empty records removal if needed)
- Central region data processed (verify "None" → NULL conversion if applicable)
- West region data processed (check for duplicates and NULL records removal if needed)
- South region files all processed successfully

### No Import Errors
- No unicode/encoding errors
- No data type conversion errors
- No missing column errors

### Data Integrity
- All regions present (East, Central, West, South)
- Date range is reasonable and expected
- No completely NULL rows (where all columns are NULL)
- Sales values are numeric (no "USD" prefix remaining)
- Discount values are numeric or NULL (no "None" text remaining)
- NULL discounts only from Central's "None" values (other regions use 0.0)

### Column Consistency
- All datasets have same column names
- All columns have appropriate data types
- Country column populated for all rows
- Region column populated for all rows

## Common Error Messages and Solutions

**"Invalid unicode (byte sequence mismatch)"**
- Likely Cause: Wrong encoding on CSV file
- Solution: Use latin-1 encoding instead of UTF-8

**"Column 'Discounts' not found"**
- Likely Cause: Column name mismatch
- Solution: Check if file uses "Discount" (singular)

**"Cannot convert 'USD71.37' to numeric"**
- Likely Cause: USD prefix in East file
- Solution: Remove "USD" prefix before conversion

**"Cannot convert 'None' to double"**
- Likely Cause: Text "None" in Central discounts
- Solution: Replace "None" with NULL

**"Column 'Country' not found"**
- Likely Cause: Missing column in East
- Solution: Add default value "United States"

**"Invalid date format"**
- Likely Cause: String dates in South files
- Solution: Parse dates using M/D/YYYY H:MM format

## Notes for Future Runs

- File names may include different years or dates but structure should remain consistent
- If new regions are added, check for similar data quality issues
- Document any new issues encountered for process improvement

## Common Data Patterns to Check For

### East Region
- **Encoding:** N/A (Excel file)
- **Discount Representation:** Typically uses 0.0 for no discount
- **Common Issues:** USD prefix on sales values, missing Country column

### Central Region
- **Encoding:** Requires latin-1
- **Empty Rows:** Usually clean data
- **Discount Representation:** May use "None" text for missing values (convert to NULL), others numeric
- **Common Issues:** Dates in separate columns, missing Region column

### West Region
- **Encoding:** Requires latin-1
- **Discount Representation:** Typically uses 0.0 for no discount
- **Common Issues:** Duplicate columns and duplicate rows

### South Region
- **Encoding:** Requires latin-1 for all files
- **Empty Rows:** Usually clean data
- **Discount Representation:** Typically uses 0.0 for no discount
- **Common Issues:** Date strings need parsing from "M/D/YYYY H:MM" format

## Final Export Process

After successful completion of all data combination and validation steps:

### Export to CSV
1. **Export Command:** Export the final `orders` view to CSV format
2. **Output File:** `orders_complete.csv`
3. **Location:** Same directory as source files
4. **Headers:** Include column headers in export

### Export Validation
- Verify file creation successful
- Read first few lines to confirm proper formatting and column headers
- File ready for downstream analysis, reporting, or external system integration

### Final Deliverable
- **File Name:** orders_complete.csv
- **Regional Coverage:** All 4 regions (East, Central, West, South)
- **Data Quality:** All SOP transformations applied, quality checks passed