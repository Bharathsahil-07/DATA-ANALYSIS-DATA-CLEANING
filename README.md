# Data Analysis & Data Cleaning: Customer Dataset

**Author:** S Bharath Sahil Reddy
**Batch:** AIML NOV 26
**Notebook:** `Anexezass02.ipynb` (Google Colab)
**Dataset:** `customer_info.csv`

## Overview

This project explores and cleans a retail customer dataset using **Python, Pandas and NumPy**. The notebook covers basic exploration, missing-value handling, duplicate detection, format checking, outlier detection with the IQR method, numerical analysis with NumPy, and a before/after comparison of the dataset.

## Dataset

| Property | Value |
|---|---|
| Rows | 16,978 |
| Columns | 25 |
| Domain | Customer demographics, lifetime spending by category, store visits and loyalty information |

Main column groups:

- **Customer details:** `customer_id`, `customer_name`, `customer_gender`, `customer_birthdate`, `loyalty_card_number`
- **Household:** `kids_home`, `teens_home`
- **Behaviour:** `number_complaints`, `distinct_stores_visited`, `typical_hour`, `percentage_of_products_bought_promotion`, `year_first_transaction`, `lifetime_total_distinct_products`
- **Spending:** `lifetime_spend_groceries`, `_electronics`, `_vegetables`, `_nonalcohol_drinks`, `_alcohol_drinks`, `_meat`, `_fish`, `_hygiene`, `_videogames`, `_petfood`
- **Location:** `latitude`, `longitude`

## Tools and Libraries

- Python 3
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Project Structure

```
.
├── Anexezass02.ipynb     # Main notebook with all tasks
├── customer_info.csv     # Dataset (add it if your data can be shared publicly)
└── README.md
```

## How to Run

1. Open `Anexezass02.ipynb` in [Google Colab](https://colab.research.google.com/).
2. Upload `customer_info.csv` to the Colab session (the notebook reads it from `/content/customer_info.csv`).
3. Run all cells in order (**Runtime, Run all**).

## Tasks Performed

### Task 1: Dataset Exploration
Loaded the data with Pandas and displayed the first and last five rows, the shape, column names, data types and summary statistics (`describe()`).

### Task 2: Missing Values
- 10 columns contained missing values, **4,078 missing values** in total.
- The highest was `loyalty_card_number` with **3,143 missing (18.51%)**. Other columns had between 0.3% and 1.0% missing.
- Each column was handled automatically by rule: columns over 50% missing would be dropped; numeric columns were filled with the **median** if skewed (|skew| > 1) or the **mean** if roughly symmetric; text columns were filled with the **mode**.
- After cleaning, remaining missing values: **0**.

### Task 3: Duplicate Records
- Checked for fully duplicated rows with `duplicated()`.
- **0 duplicates** were found, so no rows were removed.

### Task 4: Data Format Check
- Inspected data types, extra spaces, capitalization and category values in text columns.
- No extra spaces or capitalization problems were found. Gender has only two consistent values (`male`, `female`).
- Format observations: `customer_birthdate` is stored as text, and count columns (`kids_home`, `teens_home`, `number_complaints`, `distinct_stores_visited`) and `loyalty_card_number` are stored as decimals. `percentage_of_products_bought_promotion` also contains values outside the 0 to 1 range.

### Task 5: Outlier Detection (IQR Method)
- Q1, Q3, IQR and the lower/upper bounds were calculated, and outliers were identified, displayed and visualised with boxplots and histograms.
- A scan across numeric columns flagged `lifetime_spend_groceries` with **178 high outliers** (1.05% of records; upper bound 83,608.88).
- Decision: legitimate high-spending customers were **retained** instead of being removed.

### Task 6: Numerical Analysis with NumPy
Converted a numeric column to a NumPy array and calculated the mean, median, minimum, maximum, standard deviation, variance, range and sum.

### Task 7: Before vs After Comparison

| Metric | Before | After |
|---|---|---|
| Rows | 16,978 | 16,978 |
| Columns | 25 | 25 |
| Duplicate records removed | | 0 |
| Missing values | 4,078 | 0 |

The dataset keeps all its rows. Cleaning mainly filled in missing values, so the data is now complete.

## Key Findings

- The dataset is large and mostly clean: no duplicate rows and few missing values apart from `loyalty_card_number`.
- Spending columns are **right-skewed**; for example, the mean grocery spend (26,921) is well above the median (20,784).
- A small group of high-spending customers accounts for the outliers, and they were kept because the values are realistic.

## Notes and Limitations

- Task 4 correction cells use template column names (for example `Income`, `Signup_Date`) that do not exist in this dataset, so the format corrections have not been applied yet and the before/after type comparison is empty.
- The detailed Task 5 and Task 6 steps in the notebook were run on `customer_id`, which is an identifier, not a measurement. The outlier scan table covers the real measurement columns.
- `loyalty_card_number` is an ID, so filling its missing values with a mean is not meaningful. A label such as `"Unknown"` would be more appropriate.

## Author

**S Bharath Sahil Reddy**, AIML Batch Nov 26
