# 🏠 King County House Sales — Data Cleaning, Feature Engineering & Outlier Analysis


## 📌 Project Overview
This project performs data cleaning, feature engineering, and outlier analysis on the **King County House Sales dataset** (`kc_house_data.csv`). The goal is to prepare a reliable, analysis-ready dataset, create meaningful age and valuation features, detect outliers using statistical methods, and explore the key factors influencing residential property prices.

---

## 📂 Dataset Summary
* **Source:** `kc_house_data.csv`
* **Total Records:** 21,613 properties
* **Original Features:** 21 columns
* **Output:** `cleaned_house_sales.csv` (cleaned dataset with the new engineered features)

### 🔑 Key Columns
| Feature | Description |
| :--- | :--- |
| `price` | Sale price of the home ($) |
| `bedrooms` / `bathrooms` | Number of bedrooms and bathrooms |
| `sqft_living` / `sqft_lot` | Square footage of living space and total lot |
| `yr_built` / `yr_renovated` | Year constructed and year of last renovation |
| `grade` / `condition` | Overall construction grade and property condition |
| `waterfront` / `view` | Waterfront indicator and view rating |

---

## 🛠️ Data Cleaning & Feature Engineering
To prepare the dataset for deeper analysis, the following steps were applied in `Task10.ipynb`:

1. **🧹 Missing Value Handling:**
   * Checked every column for nulls using `df.isnull().sum()`.
   * Any missing numeric values are filled with the column **median**.
2. **🚫 Invalid Zero Values:**
   * `bedrooms` and `bathrooms` with a value of `0` are treated as invalid.
   * They are replaced with `NaN` and then filled with the column median.
3. **📅 Date Parsing & Temporal Extraction:**
   * Converted the raw string timestamps in `date` into standard `datetime` format.
   * Extracted `sale_year` and `sale_month`.
4. **🏗️ Property Age Metrics:**
   * **`house_age`**: Calculated as `sale_year - yr_built`.
   * **`renovation_age`**: Calculated as `sale_year - yr_renovated` for renovated properties (`yr_renovated > 0`), otherwise `NaN`.
   * **`is_renovated`**: Binary flag (`1` = renovated, `0` = not renovated).
5. **💰 Valuation Ratios:**
   * **`price_per_sqft_living`**: `price / sqft_living`
   * **`price_per_sqft_lot`**: `price / sqft_lot`
   * Zero-sized areas are replaced with `NaN` first to avoid division errors.
6. **♻️ Duplicate Removal:**
   * Counted duplicate rows and removed them using `drop_duplicates()`.
7. **💾 Export:**
   * The final cleaned dataset is saved as `cleaned_house_sales.csv`.

---

## 🔎 Outlier Detection
Outliers were identified in `price`, `sqft_living`, `sqft_lot`, `price_per_sqft_living`, and `price_per_sqft_lot` using two methods:

| Method | Rule |
| :--- | :--- |
| **IQR Method** | A value is an outlier if it is below `Q1 − 1.5 × IQR` or above `Q3 + 1.5 × IQR` |
| **Z-Score Method** | A value is an outlier if its absolute Z-score is greater than `3` |

For each column, the notebook prints the lower bound, upper bound, and the number of outliers found.

---

## 📊 Visualizations & Key Insights

### 1. Box Plots for Outlier Detection
Box plots of `price`, `sqft_living`, `sqft_lot`, and `price_per_sqft_living` to visually spot extreme values.

<img width="1001" height="617" alt="Screenshot 2026-12-07 190957" src="https://github.com/user-attachments/assets/f03b4988-1523-4060-9317-cb27567e263b" />


---

### 2. Living Area vs House Price
A regression scatter plot (`sns.regplot`) showing how house price increases with living area, along with a fitted trend line.

<img width="1211" height="695" alt="Screenshot 2026-12-07 192842" src="https://github.com/user-attachments/assets/18e2c288-7776-4601-bb2e-182c90c58724" />


---

### 3. House Price Across Property Grades
A box plot comparing the price distribution for each construction grade, showing how higher grades relate to higher prices.

<img width="1363" height="702" alt="Screenshot 2026-12-07 192910" src="https://github.com/user-attachments/assets/c28b684f-8c6a-47a4-bb77-68ce81c81192" />


---

### 4. Waterfront vs Non-Waterfront Prices
A box plot comparing the prices of waterfront (`1`) and non-waterfront (`0`) properties.

<img width="1066" height="697" alt="Screenshot 2026-12-07 192945" src="https://github.com/user-attachments/assets/b7c837f7-735a-4f2e-8a51-ebb31fbd3239" />


---

## 🚀 How to Run the Notebook
1. Clone this repository or open `Task10.ipynb` in **Google Colab** / **Jupyter Notebook**.
2. Ensure the dataset `/content/kc_house_data.csv` is uploaded to your working directory.
3. Install the required dependencies if running locally:
   ```bash
   pip install pandas numpy matplotlib seaborn scipy
   ```
4. Run all cells in order. The cleaned file `cleaned_house_sales.csv` will be generated at the end.
