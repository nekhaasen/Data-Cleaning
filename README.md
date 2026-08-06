# Data-Cleaning# Messy Sales Dataset 🧹

A synthetic sales dataset deliberately designed to be **messy** — built for practicing data cleaning and preprocessing with Python (pandas).

## Overview

This dataset simulates 1,030 sales transactions across 20 columns, generated with realistic types of "dirty data" you'd encounter in real-world business datasets: inconsistent formatting, missing values, duplicate records, mixed data types, and encoding issues.

It's a good sandbox for practicing:
- Handling missing values
- Standardizing text (casing, whitespace, encoding issues)
- Parsing inconsistent date formats
- Cleaning and validating numeric fields
- Formatting phone numbers / emails
- Removing duplicates
- Reconciling inconsistent categorical labels (e.g. country/payment method naming)

## File

| File | Description |
|---|---|
| `messy_sales_data.csv` | 1,030 rows × 20 columns of synthetic sales data |

## Columns

| Column | Description | Known issues |
|---|---|---|
| `OrderID` | Unique order identifier | Inconsistent casing |
| `Customer Name` | Customer full name | Mixed case, extra whitespace, "Last, First" format, encoding artifacts (e.g. `Müller` → `MA1/4LIER`) |
| `Email` | Customer email | Missing values, malformed (`AT` instead of `@`), inconsistent casing |
| `Phone Number` | Customer phone number | Multiple formats, placeholder text (`"N/A"`, `"unknown"`) |
| `Product` | Product name | — |
| `Category` | Product category | Inconsistent casing |
| `Quantity` | Units ordered | Negative values, text values (`"five"`), missing |
| `Unit Price` | Price per unit | Currency symbols (`$`), unit suffixes (`USD`), negative values, missing |
| `Discount` | Discount applied | Mixed formats (decimal vs. percentage string), missing |
| `Total Price` | Calculated total | Missing, some invalid due to upstream errors |
| `Order Date` | Date order was placed | Multiple date formats mixed in one column |
| `Ship Date` | Date order was shipped | Multiple date formats mixed in one column |
| `Region` | Sales region | Inconsistent casing, missing |
| `Country` | Customer country | Inconsistent naming (`USA` / `United States` / `U.S.A.`) |
| `Payment Method` | Payment type used | Inconsistent naming/casing, missing |
| `Sales Rep` | Assigned sales representative | Missing |
| `Customer Age` | Customer age | Outliers (negative, 999), missing |
| `Gender` | Customer gender | Inconsistent labels (`M`/`Male`/`male`), missing |
| `Rating` | Customer rating | Out-of-range values (0, 6), missing |
| `Notes` | Free-text notes | Missing, extra whitespace |

**Other quirks:** ~3% duplicate rows, a few fully blank rows.

## Getting started

```python
import pandas as pd

df = pd.read_csv("messy_sales_data.csv")
df.info()
df.head()
```

## Suggested cleaning tasks

- [ ] Standardize `Customer Name` casing and fix encoding artifacts
- [ ] Validate and reformat `Email`
- [ ] Normalize `Phone Number` to a consistent format
- [ ] Parse `Order Date` / `Ship Date` into proper datetime objects
- [ ] Clean `Unit Price`, `Discount`, and recompute `Total Price`
- [ ] Standardize `Country`, `Payment Method`, and `Gender` categories
- [ ] Flag/remove invalid `Customer Age` and `Rating` values
- [ ] Drop duplicate and fully empty rows

## Notes

This is **synthetic data** — names, emails, and phone numbers are randomly generated and do not correspond to real people.

## License

Free to use for learning and practice purposes.
