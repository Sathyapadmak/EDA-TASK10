## 🏠 King County House Sales — Exploratory Data Analysis (EDA)


## 📌 Project Overview
This project performs an Exploratory Data Analysis (EDA) on the **King County House Sales dataset** (`kc_house_data.csv`). The goal is to clean the data, engineer meaningful temporal and valuation features, and uncover key patterns influencing residential property prices.

---

## 📂 Dataset Summary
* **Source:** `kc_house_data.csv`
* **Total Records:** 21,613 properties
* **Original Features:** 21 columns
* **Missing Values:** 0 null entries across all original columns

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
To prepare the dataset for deeper analysis, the following transformations were applied in `EDA-Task 10.ipynb`:

1. **📅 Date Parsing & Temporal Extraction:**
   * Converted raw string timestamps into standard `datetime` format.
   * Extracted `Sale_Year`, `Sale_Month`, and `Sale_Quarter` (`Q1`–`Q4`).
2. **🏗️ Property Age Metrics:**
   * **`House_Age`**: Calculated as `Sale_Year - yr_built` (invalid negative ages replaced with `NaN`).
   * **`Renovation_Age`**: Calculated as `Sale_Year - yr_renovated` for renovated properties (`yr_renovated > 0`).
3. **💰 Valuation Ratios:**
   * **`Price_Per_Sqft_Living`**: `price / sqft_living`
   * **`Price_Per_Sqft_Lot`**: `price / sqft_lot`

---

## 📊 Visualizations & Key Insights

### 1. Distribution of House Prices
A histogram with Kernel Density Estimation (KDE) illustrating the skewness and spread of property prices across the dataset.

<img width="857" height="465" alt="EDA100" src="https://github.com/user-attachments/assets/4e9af626-ddb4-45ff-920b-1c1565de0a93" />


---

### 2. Average House Price by Number of Bedrooms
A bar plot comparing average property valuations across different bedroom counts.

<img width="842" height="461" alt="EDA101" src="https://github.com/user-attachments/assets/19796893-7f8a-4432-a724-ab9098c93138" />


---

### 3. Feature Correlation Heatmap
A correlation matrix highlighting linear relationships between numerical features such as `sqft_living`, `grade`, `bathrooms`, and `price`.

<img width="924" height="669" alt="EDA102" src="https://github.com/user-attachments/assets/5a8751fb-59d3-47de-8f09-d4fb7dd21715" />


---

## 🚀 How to Run the Notebook
1. Clone this repository or open `EDA-Task 10.ipynb` in **Google Colab** / **Jupyter Notebook**.
2. Ensure the dataset `/content/kc_house_data.csv` is uploaded to your working directory.
3. Install the required dependencies if running locally:
   ```bash
   pip install pandas numpy matplotlib seaborn
