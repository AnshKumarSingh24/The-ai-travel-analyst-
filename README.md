# AI Travel Analyst: Flight Price Exploration & Analytics Pipeline ✈️📊

An end-to-end Exploratory Data Analysis (EDA) pipeline engineered to extract actionable pricing insights from commercial flight datasets. This project processes unstructured text fields, performs domain-specific feature engineering, and generates publication-ready visual dashboards alongside an interactive web explorer.

---

## 🌟 Key Features & Technical Highlights

* **Data Cleaning & Regex Parsing:**
  * **Airline Categorization:** Standardized non-uniform case entries and trailing spaces (e.g., `INDIGO`, `indigo`) into consistent titles using `.str.strip().str.title()`.
  * **Layover Conversion:** Transformed mixed text layover values (`'non-stop'`, `'1 stop'`) into discrete numerical integers (`0, 1, 2`).
  * **Duration Extraction:** Applied Regular Expressions (`re`) with patterns like `r'(\d+)h'` and `r'(\d+)m'` to parse complex duration strings (e.g., `'3h 15m'`) into continuous numerical values in total minutes.
* **Feature Engineering:**
  * **`Price_per_km`:** Formulated a cost-efficiency metric dividing fare price by total distance to calculate accurate unit cost (`₹/km`).
  * **`Lead_Time_Group`:** Binned booking lead times into structured ranges (0–3 days up to 90+ days) to analyze advance purchase pricing curves.
* **Consolidated Visualizations:**
  * Auto-generated $2 \times 3$ summary dashboard using `Matplotlib` and `Seaborn`.
  * Standalone interactive `Plotly Express` HTML chart for dynamic multi-variable data exploration.

---

## 🛠️ Tech Stack & Dependencies

* **Language:** Python 3.x
* **Data Manipulation:** `pandas`, `numpy`, `re`
* **Static Visualizations:** `matplotlib`, `seaborn`
* **Interactive Visualization:** `plotly`
* **Environment:** Google Colab / Jupyter Notebook

---

## 📊 Analytical Dashboard Overview

The visual pipeline exports a consolidated 6-panel executive summary dashboard (`FINAL_FLIGHT_ANALYSIS_DASHBOARD.png`):

1. **Median Fare by Airline:** Ranks market positioning and relative premium fares across top carriers.
2. **Booking Time vs. Price:** Displays fare density against departure proximity, color-coded by travel class.
3. **Fare Variance by Stop Count:** Highlights cost adjustments associated with direct vs. multi-stop flights.
4. **Cost Efficiency (₹/km):** Measures real unit travel cost across Economy, Premium Economy, and Business classes.
5. **Pricing Curve by Lead Time:** Tracks price spikes occurring within last-minute booking windows (0–7 days).
6. **Top 10 Routes by Fare:** Ranks high-density commercial routes by median ticket prices.

---

## 📂 Repository Structure

```text
ai-travel-analyst/
├── flight_pricing_dataset.xlsx          # Raw input dataset
├── ai_travel_analyst.ipynb             # Google Colab notebook containing full code execution
├── flight_analysis_outputs/            # Output folder for generated charts & dashboards
│   ├── FINAL_FLIGHT_ANALYSIS_DASHBOARD.png # High-resolution 2x3 executive dashboard
│   └── interactive_flight_explorer.html   # Interactive Plotly web application
└── README.md                            # Repository documentation
