# Dirty Cafe Sales Data Cleaning Project

An end-to-end data cleaning and auditing pipeline built with **Python (`pandas`, `numpy`, `openpyxl`)** to transform messy raw cafe transaction records into a client-ready, reconciled multi-sheet Excel workbook.

---

## Project Overview

Raw operational sales exports often contain inconsistent tokens, missing values, and unverified calculations that prevent reliable reporting. This project cleans **10,000 raw transaction records** from `dirty_cafe_sales.csv`, separates unrecoverable records into a quarantine sheet for full transparency, and outputs a formatted Excel workbook ready for accounting and business intelligence use.

### Key Results
- **Raw Records Ingested:** `10,000` rows × `8` columns
- **Final Clean Records:** `8,593` rows (**85.93%** retention rate)
- **Quarantined Records:** `1,407` rows saved separately with documented reasons
- **Data Integrity:** `0` missing values, `0` exact duplicates, and `0` arithmetic mismatches (`quantity * price_per_unit == total_spent`)

---

## Before vs. After Preview

| Before (Raw CSV) | After (`Clean_Master_Data`) |
| :---: | :---: |
| ![Raw Data Preview](assets/before.png) | ![Clean Data Preview](assets/after.png) |

### Cleaning Audit Log (`Cleaning_Audit_Log`)
![Audit Log](assets/audit.png)

## Data Cleaning Rules & Decisions

1. **Read-Only Data Assessment:** Inspected data types, duplicates, unique values, missing counts, and invalid tokens (`UNKNOWN`, `ERROR`) on a separate copy (`df_raw`) before modifying any data.
2. **Column Standardization:** Converted all headers to lowercase `snake_case` format.
3. **Categorical Normalization:** Replaced invalid placeholder strings (`UNKNOWN`, `ERROR`, `' nan'`) with `NaN` and imputed missing categorical entries (`item`, `payment_method`, `location`) with `'Not Available'`.
4. **Numerical Type Casting & Imputation:**
   - Converted `quantity`, `price_per_unit`, and `total_spent` to numeric types (`errors='coerce'`).
   - Mapped known unit prices from valid `item` categories (`groupby('item').transform('first')`).
   - Reconstructed missing numerical cells using arithmetic relationships (`total_spent = quantity * price_per_unit`, etc.).
5. **Datetime Parsing:** Parsed `transaction_date` strictly with `YYYY-MM-DD` format (`errors='coerce'`).
6. **Quarantine Strategy (Zero Silent Drops):** Instead of discarding unrecoverable rows, they were moved into `df_quarantine` with a `quarantine_reason` column:
   - `989` rows where `item` is `'Not Available'` or `>= 2` numerical columns are missing.
   - `418` rows with invalid or missing `transaction_date`.
7. **Final Type & Sanity Checks:** Cast `quantity` to `int64`, verified `len(df) + len(df_quarantine) == len(df_raw)`, and confirmed zero mathematical mismatches across all clean rows.

---

## Output Workbook Structure (`Cafe_Sales_Cleaned_2023.xlsx`)

Generated using `openpyxl` with styled headers, frozen panes, active AutoFilter dropdowns, and auto-fitted column widths:

| Sheet Name | Rows | Description |
| :--- | :---: | :--- |
| **`Clean_Master_Data`** | 8,593 | Validated, clean transaction records ready for reporting and analysis. |
| **`Quarantine_Rows`** | 1,407 | Unrecoverable rows preserved with a `quarantine_reason` column for auditability. |
| **`Cleaning_Audit_Log`** | 19 metrics | Full reconciliation summary comparing raw vs. final dataset health. |

---

## How to Run

1. **Install dependencies:**
   ```bash
   pip install pandas numpy openpyxl
   ```
2. **Place the raw dataset** (`dirty_cafe_sales.csv`) in the project root directory.
3. **Run the notebook** (`notebook.ipynb`) sequentially from top to bottom.
4. **Output file** `Cafe_Sales_Cleaned_2023.xlsx` will be generated in the same directory.

---

## Tech Stack
- **Python 3.10+**
- **Pandas & NumPy** (data assessment, cleaning, imputation, reconciliation)
- **OpenPyXL** (multi-sheet Excel export & styling)
- **Jupyter Notebook** (documented step-by-step workflow)